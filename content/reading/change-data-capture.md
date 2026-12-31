---
title: "Change data capture: turning your database log into a stream"
date: 2026-12-31
summary: How change data capture works and how to run it safely. Covers why dual writes fail, trigger/query/log-based CDC, Postgres logical decoding (slots, pgoutput, REPLICA IDENTITY, WAL retention and max_slot_wal_keep_size, idle_replication_slot_timeout, failover slots), MySQL row-based binlog and GTIDs, event shape and ordering, initial snapshots and Netflix's DBLog watermark algorithm, Debezium incremental snapshots and signals, schema changes, delivery guarantees and idempotent consumers, the outbox pattern, use cases, and an operations checklist.
tags: databases, messaging, distributed systems
daily: true
---

Sooner or later, data in your main database has to go somewhere else: a search index, a cache, a warehouse, another team's service. The obvious approach, writing to the database and then to the other system from application code, quietly loses or reorders data whenever a process crashes between the two writes. **Change data capture (CDC)** takes a different route. The database already records every committed change, in order, in its transaction log: the write-ahead log in Postgres, the binlog in MySQL. CDC reads that log and turns it into a stream of change events that anyone can consume. This one idea powers search indexing at Netflix, LinkedIn's original data pipeline, most modern "sync to the warehouse" tools, and the transactional outbox pattern. This reading covers why CDC exists, how log-based capture works in Postgres and MySQL, the tricky problem of copying existing rows while changes keep flowing (with Netflix's DBLog watermark algorithm), schema changes, delivery guarantees, and what tends to go wrong in operation.

## 1. The problem: keeping two systems in sync

Suppose orders live in Postgres and you want them searchable in Elasticsearch. Three common approaches:

**Dual writes.** Application code writes to Postgres, then to Elasticsearch. If the process crashes after the first write, the index misses the order. If the second write fails and you retry later, two concurrent updates to the same order can reach the index in the opposite order from the database, leaving the index permanently wrong. Wrapping both in a distributed transaction (two-phase commit) is rarely available across such different systems and is fragile where it is.

**Periodic polling.** A job runs `SELECT * FROM orders WHERE updated_at > :last_run`. It's simple, but it misses deletes (the row is gone), misses intermediate states, depends on every writer maintaining `updated_at` correctly, can miss rows committed late with an earlier timestamp, and adds query load. Latency is the polling interval.

**Log-based CDC.** Read the database's own transaction log. The log contains every committed insert, update and delete, in commit order, including deletes and changes made by any writer: application code, migrations, manual fixes. Capture adds little load on the database and needs no changes to application code.

Netflix's DBLog paper (Andreakis and Papapanagiotou, 2020) frames the motivation the same way: applications use several heterogeneous datastores, and dual writes and distributed transactions have limits in feasibility, robustness and maintenance. Martin Kleppmann's writing and *Designing Data-Intensive Applications* make the broader argument: treat the database log as the source of truth and derive every other system from it.

## 2. Three ways to capture changes

- **Query-based:** poll with timestamps or version columns, as above. Easy, no special permissions, but misses deletes and intermediate states.
- **Trigger-based:** database triggers write each change to an audit table that a reader drains. Captures deletes and works on almost any database, but adds write latency to every transaction and puts more load on the primary.
- **Log-based:** read the replication log. Complete, ordered, low overhead, but needs database-specific plumbing and permissions, and it ties your pipeline's health to the database's log retention.

Log-based CDC has won for most purposes. Debezium (open source, built on Kafka Connect), cloud services like AWS DMS and Google Datastream, and many vendors' connectors all read the log. The rest of this reading focuses on it.

<!--diagram:cdc-watermarks-1231-->

## 3. Postgres: logical decoding and replication slots

Postgres's WAL records physical changes to pages, which is useless to an outside consumer. **Logical decoding** (since 9.4) translates WAL into logical row changes: "insert into `orders` this row," "update this row from X to Y."

The pieces:

- **`wal_level = logical`** makes Postgres write enough information into WAL for decoding.
- A **replication slot** represents one consumer's position in the log. The consumer confirms how far it has processed (its confirmed flush LSN), and Postgres keeps every WAL segment the slot might still need.
- An **output plugin** formats decoded changes. `pgoutput` is the built-in plugin used by Postgres's own logical replication and by Debezium; `wal2json` and `test_decoding` are alternatives.
- A **publication** chooses which tables are streamed.
- **`REPLICA IDENTITY`** controls what an update or delete event contains about the old row. The default includes only the primary key; `FULL` includes the entire old row, at the cost of more WAL. Tables without a primary key need special handling.
- Changes are emitted **at commit, in commit order**, grouped by transaction. Uncommitted or rolled-back work never appears, although large in-progress transactions can be streamed in newer versions.

**The big operational risk: slots retain WAL.** A slot guarantees that WAL won't be removed until its consumer confirms it. If the consumer stops (a crashed connector, a paused pipeline, a forgotten test slot), WAL piles up on the primary until the disk fills, and a full disk takes down the database, not just the pipeline. Postgres 13 added **`max_slot_wal_keep_size`**: if a slot's `restart_lsn` falls behind the current position by more than this size, WAL can be removed anyway and the consumer may no longer be able to continue. The default is `-1`, unlimited, so you must set it deliberately. Postgres 18 adds **`idle_replication_slot_timeout`**, which invalidates slots that have been inactive longer than the timeout (default `0`, disabled; checked at checkpoints). Both trade "the pipeline breaks and needs a re-snapshot" for "the database stays up," which is almost always the right trade. Monitor slot lag in `pg_replication_slots` and alert well before the limit.

**Failover.** Historically, logical slots existed only on the primary. After a failover, the new primary had no slot, and the CDC pipeline had to re-snapshot or risk missing changes. Postgres 17 added the ability to synchronise logical slots to physical standbys (failover slots), and managed services have their own variants. Check how your platform handles this before you rely on CDC for anything critical.

**Other gotchas:** logical decoding doesn't capture DDL (schema changes) or sequence values, and `TRUNCATE` handling depends on the version and plugin. Long-running transactions delay everything behind them, because changes are emitted at commit.

## 4. MySQL: the binlog

MySQL's **binary log** exists for replication, and CDC tools act like a replica.

- **`binlog_format = ROW`** logs the actual row images rather than SQL statements. Statement-based logging can't be decoded reliably (think `UPDATE ... WHERE created_at < NOW()`), so CDC requires row format.
- **`binlog_row_image = FULL`** includes complete before and after images; `MINIMAL` saves space but gives consumers less.
- **GTIDs** (global transaction identifiers) give each transaction a server-independent ID, so a connector can resume from the right place after the source fails over to a replica. Without them, positions are file name plus offset, which are specific to one server.
- **Retention** is time-based (`binlog_expire_logs_seconds`) rather than consumer-based. That's the opposite trade-off to Postgres slots: MySQL never fills its disk for a stalled consumer, but if the connector falls behind the retention window, it loses its place and has to re-snapshot. Managed services like RDS often default to short retention, so check it.

Unlike Postgres, the binlog includes DDL statements, so connectors can track schema history, which Debezium stores in a separate schema history topic.

Other databases have their own mechanisms: SQL Server CDC tables, Oracle LogMiner or XStream, MongoDB change streams over the oplog, DynamoDB Streams, Cassandra CDC commit logs. The principles are the same; the operational details differ.

## 5. What a change event looks like

A typical event (Debezium's envelope is the de facto convention) contains:

- **`op`**: create, update, delete, or read (a row from a snapshot).
- **`before`** and **`after`** row images. `before` may contain only the key, depending on replica identity or row image settings.
- **`source`** metadata: database, table, transaction ID, log position (LSN or binlog file and position, or GTID), commit timestamp.
- **Key**: the primary key, used as the Kafka message key.

**Ordering.** The database log is totally ordered, but Kafka only orders messages within a partition. Keying by primary key sends every change to a row to the same partition, so **per-row order is preserved**. Order across rows and tables is not, and neither are transaction boundaries, unless you use extra metadata (Debezium can emit transaction markers) and consumers reassemble them. For most consumers, such as a search index or a cache, per-row order is exactly what matters.

**Deletes and compaction.** A delete produces a delete event followed by a **tombstone** (a message with the key and a null value), so a compacted Kafka topic can eventually drop the key entirely. A compacted CDC topic then holds the latest state of every row, which is handy for bootstrapping new consumers.

**Avoid time travel.** The essential correctness property is that a consumer never sees an older version of a row after a newer one. Requirement (d) in the DBLog paper is exactly this: preserve the order of history.

## 6. The snapshot problem

The log tells you about changes, but it doesn't contain the whole history. WAL and binlogs are retained for hours or days, not years. A new consumer needs the **current state of every row**, then the changes after that. This is the hardest part of CDC to get right.

**The naive approach:** pause, dump the table, note the log position, resume streaming from there. To get a consistent dump at a known log position, older tools locked tables or held a long-running transaction. On a big table that means hours of locks, or hours of holding back vacuum in Postgres, and no change events flow during the dump. The DBLog paper's comparison notes that Debezium's original snapshots took table locks, which on MySQL RDS could block writes for the whole selection, and that LinkedIn's Databus (which used a separate bootstrap service) and Maxwell could deliver older row versions after newer ones.

**DBLog's watermark algorithm.** Netflix designed DBLog (in production since 2018) to meet six requirements: snapshot at any time, pause and resume, never stall log processing, preserve history order, take no locks, and use no vendor-specific features. The trick is to interleave **chunks** of the table with the live log stream:

1. Pause processing of log events (briefly).
2. Write a **low watermark**: update a row in a dedicated watermark table, which produces an event in the log.
3. `SELECT` the next chunk of rows ordered by primary key (say 1,000 rows after the last key processed) and hold it in memory.
4. Write a **high watermark** the same way.
5. Resume processing log events. While between the two watermarks, every log event for a key in the chunk means that row changed around the time of the select, and the log's version is at least as new. **Remove that key from the chunk.**
6. When the high watermark event arrives, emit the remaining chunk rows, then carry on with the log.

The output is a single stream where snapshot rows and log events are interleaved without ever going back in time, no locks are taken, the log never stalls for more than a moment, and progress is saved after each chunk (Netflix stored it in ZooKeeper), so snapshots can pause, resume and be triggered for one table or a set of keys at any time. The paper reports DBLog supporting MySQL, PostgreSQL and Aurora, deployed in about 30 production services at Netflix for search indexing, database activity logging and schema migrations.

**Debezium incremental snapshots** adopted the same approach. You trigger one by inserting an `execute-snapshot` row into a **signaling table** (columns `id`, `type`, `data`), naming the tables to snapshot. The connector snapshots in chunks with watermarks while streaming continues, and an interrupted snapshot resumes where it stopped. This also solves the operational problem of adding a new table to an existing pipeline, or repairing one consumer, without restarting everything.

## 7. Schema changes

CDC exposes your database schema to every consumer, which makes schema evolution a cross-team problem.

- **Use a schema registry** (Avro, Protobuf or JSON Schema) so events carry a schema ID and compatibility rules are enforced when schemas change.
- **Follow expand and contract** (see the online schema migrations reading): add nullable columns, backfill, switch readers, and only then drop old columns. A renamed column looks to consumers like one column disappearing and another appearing.
- **Postgres doesn't emit DDL.** Connectors infer the new schema when they see a row in the new shape. MySQL connectors parse DDL from the binlog and keep schema history, which must be preserved; losing it can make a connector unable to decode old events.
- **Don't expose raw tables carelessly.** Once other teams consume your table's change stream, its column names become a public API. Hyrum's Law applies. This is the main argument for the outbox pattern (section 9).

## 8. Delivery guarantees

Most CDC pipelines deliver **at least once**. The connector stores its log position (in Kafka Connect, as offsets) periodically. After a crash it resumes from the last stored position and re-emits some events. Snapshots can also re-emit rows that consumers already have.

So consumers must be **idempotent**:

- **Upsert by primary key** into the target (search index, cache, warehouse staging table). Applying the same event twice gives the same result.
- **Use the source position as a version.** Store the LSN or a per-row version with each target document and ignore events older than what you have. Elasticsearch's external versioning and conditional writes in most stores support this.
- **Treat deletes as tombstone upserts** so redelivered deletes are harmless.

Exactly-once processing is possible inside Kafka with transactional producers (Kafka Connect supports exactly-once source connectors since KIP-618), but the effect on external systems still depends on idempotent sinks. The exactly-once reading covers the general pattern.

## 9. The outbox pattern

Raw table CDC streams your internal schema. Often what other services want is a **domain event**: "OrderPlaced", with a deliberate, versioned payload.

The **transactional outbox** combines both. In the same database transaction that updates the `orders` table, the service inserts a row into an `outbox` table describing the event (aggregate type, aggregate ID, event type, payload). CDC reads only the outbox table and publishes each row to a topic chosen by aggregate type, keyed by aggregate ID. Debezium ships an outbox event router for this.

You get atomicity (the event exists if and only if the business change committed), ordering per aggregate, no dual writes, and a clean public contract decoupled from your table layout. The outbox table can be cleaned up aggressively, because once the insert is in the log the row itself isn't needed; some setups delete it in the same transaction, and Postgres can even emit messages straight into WAL with `pg_logical_emit_message` without a table.

## 10. What CDC is used for

- **Search and cache maintenance:** keep Elasticsearch, OpenSearch or a cache in sync, with invalidation driven by actual commits instead of application code paths that someone forgets to update.
- **Analytics:** stream changes into a warehouse or lakehouse (Iceberg, Delta, Hudi tables support upserts) instead of nightly full dumps.
- **Microservice integration:** publish domain events via the outbox.
- **Migrations:** move data between databases or shards with a snapshot plus streaming changes, then cut over (as in the Stripe DocDB and Figma readings; DBLog lists schema migrations as a use case too).
- **Audit and history:** record every change for compliance or debugging.
- **Derived views:** materialize joins and aggregates in a stream processor or streaming database.

LinkedIn's Databus (described at SoCC 2012) was one of the first large-scale systems built this way, and Kafka itself grew out of LinkedIn's wish to treat logs as a central integration point, as Jay Kreps described in "The Log" (2013).

## 11. Operating CDC

The failure modes are predictable, so plan for them:

1. **Slot or retention trouble.** In Postgres, set `max_slot_wal_keep_size`, consider `idle_replication_slot_timeout` on version 18, alert on slot lag, and delete unused slots. In MySQL, set binlog retention comfortably longer than your worst outage.
2. **Re-snapshots will happen.** After slot invalidation, a failover without slot sync, or a bug, you'll need to snapshot again. Make that a routine, tested operation with incremental snapshots, not an emergency.
3. **Failover.** Know what happens to your connector when the database fails over: GTIDs in MySQL, failover slots in Postgres 17 or your provider's equivalent.
4. **Large transactions and bulk updates.** A migration that updates 50 million rows produces 50 million events. Batch big changes, warn downstream teams, or exclude tables during backfills.
5. **Heartbeats.** On a quiet database, a connector that only reads busy tables may not advance its slot while WAL from other activity piles up. Debezium's heartbeat setting writes a periodic event so the position keeps moving.
6. **End-to-end lag.** Track lag from commit timestamp to consumer processing, not just connector lag.
7. **Reconciliation.** Periodically compare row counts or checksums between source and target. CDC bugs are silent.
8. **Permissions and PII.** CDC reads every column, including sensitive ones. Filter or mask columns at the connector and restrict topic access.

## Key takeaways

- Dual writes and polling lose deletes, reorder updates and drift. Log-based CDC reads committed changes in commit order from the database's own log.
- Postgres uses logical decoding with replication slots, `pgoutput` and publications; slots retain WAL, so set `max_slot_wal_keep_size` (default unlimited) and monitor lag. Postgres 18 adds `idle_replication_slot_timeout`; Postgres 17 adds failover slots.
- MySQL CDC needs row-based binlogs, ideally full row images and GTIDs; retention is time-based, so a slow connector loses its place rather than filling the disk.
- Key events by primary key to keep per-row order in Kafka; never let a consumer see an older row version after a newer one.
- Snapshots are the hard part. DBLog's watermark algorithm interleaves chunks with the live log, dropping chunk rows that changed between watermarks: no locks, no stalled log, pause and resume. Debezium's incremental snapshots use the same idea.
- Delivery is at least once, so make consumers idempotent with upserts and source-position versions.
- Use the outbox pattern to publish deliberate domain events instead of leaking table schemas.
- Plan for re-snapshots, failovers, bulk updates, heartbeats, lag monitoring and reconciliation.

## Discussion questions

1. Where does your system do dual writes today (database plus cache, search, queue or another service)? What happens if the process dies between the two writes?
2. If you run Postgres with logical replication or CDC, is `max_slot_wal_keep_size` set? What would happen to the primary if the connector stopped for a weekend?
3. Walk through DBLog's algorithm for a row that is updated twice, once just before the low watermark and once between the watermarks. Which version does the consumer end up with, and why is it correct?
4. Should other teams consume your raw table changes or outbox events? What would you have to promise about each?
5. How would you detect that your search index has silently drifted from the database, and how would you repair one table without rebuilding everything?

## Sources

- Andreas Andreakis and Ioannis Papapanagiotou, "DBLog: A Watermark Based Change-Data-Capture Framework," arXiv:2010.12597, 2020 (requirements, algorithm, comparison table, production use). https://arxiv.org/abs/2010.12597
- PostgreSQL documentation: logical decoding, replication slots, and replication settings (`max_slot_wal_keep_size`, `idle_replication_slot_timeout`). https://www.postgresql.org/docs/18/runtime-config-replication.html
- EDB blog, "PostgreSQL 13: Don't let slots kill your primary."
- Debezium documentation: sending signals to a connector and incremental snapshots; the Postgres and MySQL connector guides; the outbox event router. https://debezium.io/documentation/reference/2.0/configuration/signalling.html
- MySQL Reference Manual: binary logging formats, `binlog_row_image`, GTIDs.
- Das et al., "All Aboard the Databus! LinkedIn's Scalable Consistent Change Data Capture Platform," SoCC 2012.
- Jay Kreps, "The Log: What every software engineer should know about real-time data's unifying abstraction," 2013.
- Martin Kleppmann, *Designing Data-Intensive Applications*, chapter 11; Chris Richardson, microservices.io transactional outbox pattern.
- Kafka KIP-618 (exactly-once source connectors).
- Earlier readings on this site: WAL and crash recovery, exactly-once delivery, Kafka internals, online schema migrations, Stripe DocDB, Figma Postgres sharding, stream processing, event sourcing and CQRS.

*Verification note: DBLog's authors, requirements, watermark steps, ZooKeeper progress, supported databases, roughly 30 production services and comparison table; Postgres's `max_slot_wal_keep_size` default and behaviour and `idle_replication_slot_timeout` default and checkpoint timing; and Debezium's signaling table columns and incremental snapshot behaviour were checked against the cited pages today. The Postgres versions that introduced logical decoding (9.4), `max_slot_wal_keep_size` (13) and failover slots (17), MySQL binlog details, Debezium envelope fields, heartbeats and outbox router, KIP-618, `pg_logical_emit_message`, and the Databus paper details are from memory rather than re-checked today. The operations checklist is my synthesis.*
