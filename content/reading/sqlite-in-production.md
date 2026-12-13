---
title: "SQLite in production: one file, one writer, and how far that goes"
date: 2026-12-13
summary: When and how to run SQLite as the main database for a server application. Covers how SQLite works (a library, one file, B-tree pages, the VFS), rollback journal versus WAL, the single-writer model and SQLITE_BUSY, BEGIN IMMEDIATE and connection patterns, checkpoint starvation, production PRAGMAs and their durability trade-offs, STRICT tables and other defaults to fix, why N+1 queries stop hurting, Expensify's 4M QPS benchmark and Rails 8's SQLite-first defaults, safe backups, Litestream v0.5 and its VFS, replication options (LiteFS, rqlite, dqlite, libSQL, D1), database-per-tenant designs, schema changes, and when to pick Postgres instead.
tags: databases, infrastructure
daily: true
---

For most of its life SQLite was filed under "embedded": the database inside your phone, your browser and your desktop apps, not something you'd put behind a web application. That has changed. Servers now have dozens of cores, hundreds of gigabytes of RAM and NVMe drives that do hundreds of thousands of I/O operations per second, and a single machine can handle the traffic of most products. Tools such as Litestream solved the "what if the machine dies" problem by streaming changes to object storage. Rails 8 shipped in November 2024 with SQLite as a production-ready default, including for its job queue, cache and WebSocket pub/sub. And SQLite's own guidance says any site with fewer than 100,000 hits a day should work fine, calling that figure conservative. This reading explains how SQLite actually behaves under a server workload, which settings matter, how to keep data safe, and where the model stops working so you know when to reach for Postgres instead.

## 1. What SQLite is, mechanically

SQLite is a **library**, not a server. Your application links it in and calls functions; there's no separate process, no socket, no authentication, no connection limit to configure. A query is a function call that reads pages from a file.

The whole database (every table, every index, the schema) lives in **one ordinary file**. Internally that file is a sequence of fixed-size **pages** (4,096 bytes by default). Each table is a B-tree keyed by its integer `rowid` (or by the primary key, for `WITHOUT ROWID` tables), and each index is a separate B-tree. A layer called the **pager** reads and writes pages and handles transactions and caching, and underneath it the **VFS** (virtual file system) abstracts the operating system: opening files, reading, writing, syncing and locking. The VFS is a plug-in point, which matters later, since tools like Litestream's read-replica VFS replace it to read pages from somewhere other than a local disk.

SQLite's limits are generous. The maximum database size is about 281 TB (2^48 bytes), though SQLite's own documentation suggests considering a client/server database once you approach a terabyte, partly because filesystems and backups get awkward at that size.

Because SQLite is so widely deployed, it is also among the most heavily tested pieces of software in existence, which is part of why people trust it with production data.

## 2. Journals: how SQLite stays crash-safe

SQLite has two ways of making transactions atomic and durable. The WAL and crash recovery reading covers the theory; here is what matters in practice.

**Rollback journal (the default).** Before changing a page in the database file, SQLite copies the original page into a separate `-journal` file and syncs it. Then it writes the new page in place. If the process crashes mid-transaction, the next open finds the journal and copies the original pages back. Readers and writers block each other: while a writer is committing, readers wait, and while readers are active, the writer can't commit.

**Write-ahead log (WAL mode).** New page versions are **appended** to a separate `-wal` file instead of overwriting the database. A commit is just an append plus a sync of the WAL. Readers look up each page in a small shared-memory index (the `-shm` file) to see whether a newer version exists in the WAL, and otherwise read the main file. Each reader sees a consistent snapshot as of when its transaction started. Periodically a **checkpoint** copies WAL pages back into the main database file so the WAL can be reset.

WAL mode is what makes SQLite viable for servers:

- **Readers don't block the writer and the writer doesn't block readers.** You can have many concurrent readers and one writer at the same time.
- **Commits are faster**, because they are sequential appends and need fewer syncs.

WAL mode has requirements. All processes must be on the same machine, because the shared-memory index doesn't work across a network filesystem. The database becomes three files (`app.db`, `app.db-wal`, `app.db-shm`), and you must never copy just the first one while the database is in use.

## 3. Concurrency: one writer at a time

This is the constraint everything else revolves around. **SQLite allows only one write transaction at a time per database.** Readers are unlimited, but writers take turns.

That sounds worse than it is. A typical write transaction (insert a row, update a counter) takes microseconds to a few milliseconds on an NVMe drive. A single writer that commits in half a millisecond can do around 2,000 separate transactions a second; batching several writes into one transaction raises that a lot further. Most web applications write far less than that. SQLite's own checklist puts it simply: if you have many concurrent writers that can't take turns, choose a client/server database. If they can take turns, SQLite is probably fine.

### SQLITE_BUSY and busy_timeout

When a connection wants to write while another holds the write lock, SQLite returns `SQLITE_BUSY` immediately by default. Almost every production setup should set a **busy timeout** (`PRAGMA busy_timeout = 5000;`), which makes SQLite wait and retry for up to that many milliseconds before giving up. Without it you'll see sporadic "database is locked" errors under modest load.

### The deferred-transaction trap

There's a subtler problem. By default `BEGIN` starts a **deferred** transaction: it takes no lock until the first statement, and it starts as a read transaction. If the transaction reads first and then tries to write, it must **upgrade** to a write lock. In WAL mode, if another connection committed a write since this transaction's snapshot was taken, the upgrade can't succeed, because this transaction's reads are now stale. SQLite returns `SQLITE_BUSY` **immediately**, and the busy timeout doesn't help, since waiting can't fix a stale snapshot. Applications see this as random "database is locked" errors under concurrent load, even with a busy timeout set.

The fix is to start any transaction that **might write** with `BEGIN IMMEDIATE`, which takes the write lock up front (waiting for it under the busy timeout) so the snapshot can't go stale. Rails 8 made IMMEDIATE the default for its SQLite adapter for exactly this reason.

### Connection patterns

Common designs for a server process:

- **One writer connection, a pool of reader connections.** Route all writes through a single connection (often behind a mutex or a queue) and serve reads from a pool. Writes never contend with each other, and readers run in parallel. Many Go and Rust services use this pattern.
- **Keep write transactions short.** Never hold a write transaction open across a network call, a slow computation or user think-time. Do the work first, then open the transaction, write, and commit.
- **Batch writes.** If you ingest events, collect them for a few milliseconds and insert them in one transaction. A commit costs about the same for one row or a thousand.

### Checkpoint starvation

In WAL mode, a checkpoint can only copy pages that no active reader still needs. If there is always at least one read transaction open (a long-running report, a leaked transaction, a constant stream of overlapping reads), the checkpoint can never finish, and the WAL file **grows without bound**. Reads also slow down as the WAL index grows. SQLite runs an automatic checkpoint when the WAL reaches 1,000 pages by default (`wal_autocheckpoint`), but it can't complete if it's starved. Monitor WAL file size, avoid long read transactions, and if needed run `PRAGMA wal_checkpoint(TRUNCATE)` during a quiet moment.

## 4. Settings that matter

SQLite's defaults favour backward compatibility over modern server use. A typical production setup runs these when each connection opens:

```sql
PRAGMA journal_mode = WAL;        -- persistent: stored in the file once set
PRAGMA synchronous = NORMAL;      -- see below
PRAGMA busy_timeout = 5000;       -- wait up to 5 s for locks
PRAGMA foreign_keys = ON;         -- off by default, per connection
PRAGMA cache_size = -64000;       -- negative = KiB, so about 64 MB per connection
PRAGMA temp_store = MEMORY;       -- temp tables and indexes in RAM
PRAGMA mmap_size = 268435456;     -- optional: memory-map up to 256 MB for reads
```

A few deserve explanation.

**synchronous.** With `FULL`, SQLite syncs the WAL on every commit; with `NORMAL` in WAL mode, it syncs only at checkpoints. `NORMAL` is much faster. It is still safe against **application crashes**: a committed transaction is in the WAL in the OS page cache and survives a process crash. It is not fully durable against **power loss or a kernel crash**: the last few transactions before the failure can be rolled back, though the database is never corrupted. For many web apps that trade-off is acceptable, especially with off-machine replication (which itself is asynchronous). For financial ledgers, use `FULL`.

**foreign_keys.** Foreign key enforcement is **off** by default for historical reasons and must be turned on for every connection. Many teams discover this after their data already has orphaned rows.

**Types and STRICT tables.** SQLite uses **type affinity**: a column declared `INTEGER` will happily store the string `'hello'`. Since version 3.37 (2021), `CREATE TABLE ... STRICT` enforces declared types (`INTEGER`, `REAL`, `TEXT`, `BLOB`, `ANY`) and rejects mismatches. Use STRICT tables for new schemas.

**Query planner statistics.** Run `PRAGMA optimize;` periodically (for example when closing long-lived connections, or on a timer) so the planner has up-to-date statistics; the query optimizer and indexing readings explain why that matters.

**Space reclamation.** Deleting data doesn't shrink the file; freed pages go on a free list and are reused. `VACUUM` rebuilds the file (and needs exclusive access and free disk space roughly equal to the database). `auto_vacuum = INCREMENTAL` plus `PRAGMA incremental_vacuum` lets you reclaim space gradually.

## 5. Performance: what changes when the database is in-process

The biggest performance difference isn't raw throughput, it's **latency per query**. With Postgres or MySQL, every query is a network round trip plus protocol parsing, often a fraction of a millisecond within a data centre. With SQLite, a point lookup on a cached page is a function call that completes in microseconds.

That changes how you write code. SQLite's documentation has a page titled "Many Small Queries Are Efficient In SQLite", whose argument is that the **N+1 query pattern**, a performance disaster over a network, is fine when each query costs microseconds. You can write straightforward code that runs a query per item and not pay for it. You also skip connection poolers, network timeouts and a whole class of failure modes.

How far can one machine go? Expensify published "Scaling SQLite to 4M QPS on a single server" in January 2018. On a bare-metal machine with **192 physical cores** (384 with hyperthreading), **1 TB of RAM** and NVMe storage, they ran about **4 million queries per second** of simple reads against a 10-billion-row, 447 GB database, and also tested a 30-billion-row, 1.3 TB database larger than RAM. They made a handful of SQLite modifications (such as disabling POSIX advisory locks and the global malloc lock, and extending the maximum memory map size), but said most of the gain came from BIOS and kernel power settings. The same EC2 test topped out around 1.5 million QPS. That is a read benchmark, not a write one, and Expensify wraps SQLite in its own replication layer called **Bedrock**, but it shows that the engine itself is rarely the bottleneck for reads.

Rails 8 is the most visible bet on this model. Its release post ("No PaaS Required", 7 November 2024) describes an improved SQLite adapter with WAL and IMMEDIATE transactions by default, and the "Solid" trio of database-backed replacements for Redis: Solid Cache, which stores fragment caches on disk (Basecamp runs it with 10 TB of cache and a 60-day retention window, and reports P95 render times halved); Solid Queue, which runs 20 million jobs a day for HEY; and Solid Cable for WebSocket pub/sub. Those large deployments run on MySQL, but all three work on SQLite for smaller apps, so a whole application, including jobs and cache, can be one process and a few files.

## 6. Durability: the machine is the risk

With a single SQLite file, your database is as durable as the disk it sits on. A failed drive, a deleted VM or a bad deploy that runs `rm` is total loss unless you have copies elsewhere. So backups are not optional.

### Taking a correct copy

Never `cp` a live database file. You may copy a half-written page, miss the WAL, or copy the `-wal` and main file at inconsistent moments. Use one of:

- The **online backup API** (`.backup` in the shell, `sqlite3_backup_*` in code), which copies a consistent snapshot while the database is in use.
- **`VACUUM INTO 'backup.db'`**, which writes a compacted, consistent copy to a new file.
- **Filesystem or volume snapshots**, if they are atomic across all three files.

Then copy the result off the machine and test restores regularly.

### Continuous replication with Litestream

Periodic backups lose everything since the last one. **Litestream**, created by Ben Johnson and now maintained at Fly.io, streams changes continuously to object storage (S3, Google Cloud Storage, Azure Blob and others). It runs as a separate process next to an unmodified application, watches the WAL, and ships new pages before checkpoints remove them.

<!--diagram:sqlite-litestream-1213-->

Litestream v0.5.0, released in late 2025, reworked its storage format:

- Changes are shipped as **LTX files**: ordered ranges of pages, compressed page by page, with an index at the end so single pages can be fetched without downloading the whole file.
- Files are **compacted in levels**: level 0 files are uploaded about every second; level 1 compacts 30-second windows, level 2 compacts level 1 files over 5 minutes, and level 3 over an hour, alongside periodic snapshots. Fly says a point-in-time restore typically needs only "a dozen or so files".
- Old concepts like "generations" are gone in favour of a monotonically increasing transaction ID, and each database now has a single replica destination.

In December 2025 Fly followed with the **Litestream VFS**: a SQLite extension that lets you open a database **directly from its backups** in object storage. It builds a page index from the small LTX trailers, fetches pages on demand with HTTP range requests, caches hot pages (B-tree interior pages are read constantly) in an LRU, and can query the database **as of a past time** with a pragma such as `PRAGMA litestream_time = '5 minutes ago'`. That makes "what did this row look like before the bad UPDATE?" a query rather than a restore. It's read-only; the normal Litestream process still handles writes.

Two caveats. Replication is **asynchronous**: if the machine dies, you lose whatever hadn't shipped yet, typically around a second of writes. And Litestream is a **backup and restore** tool, not failover: after a failure, you restore on a new machine, which takes time proportional to the database size.

## 7. Replication and high availability options

If you need more than one machine (read replicas near users, or faster failover), several projects add replication to SQLite, each with different trade-offs. This space moves quickly, so check each project's current status.

- **LiteFS** (Fly.io) is a FUSE filesystem that intercepts SQLite writes on a primary node and replicates them to replicas, with a lease deciding which node is primary. Replicas serve reads; writes must go to the primary.
- **rqlite** wraps SQLite in a server that replicates SQL statements through **Raft** (see the Raft reading), giving a strongly consistent, fault-tolerant cluster with an HTTP API. You give up the in-process latency, because it's a networked database again.
- **dqlite** (Canonical) is a C library that adds Raft replication to SQLite and is used inside LXD.
- **Bedrock** (Expensify) replicates SQLite across nodes and data centres with its own consensus layer.
- **libSQL / Turso** is a fork of SQLite with server mode and **embedded replicas**, where an application keeps a local SQLite copy that syncs from a remote primary.
- **Cloudflare D1** is a managed SQLite-based database for Workers, and Cloudflare's **Durable Objects** can each have their own SQLite storage. That fits the per-entity model below.

The pattern to notice: as soon as you replicate writes synchronously across machines, you're paying network latency on writes again. Most SQLite-in-production setups accept a single primary for writes, local reads, and asynchronous copies for durability and read scaling.

## 8. Patterns where SQLite shines

**Single-server applications.** Internal tools, SaaS products with modest write rates, content sites, personal projects that grow up. One VM, one process, one file, Litestream to S3. Deployment and operations are drastically simpler than running a managed Postgres cluster.

**Database per tenant or per user.** Instead of one big database with a `tenant_id` column everywhere, give each tenant its own SQLite file. Tenant isolation is physical, a noisy tenant only contends with itself, per-tenant backup, export, deletion and migration are file operations, and each file stays small. The cost is that cross-tenant queries (analytics, admin dashboards) need a separate pipeline, and schema migrations have to run across thousands of files. Platforms such as Cloudflare Durable Objects and Turso lean into this model.

**Read-heavy sites at the edge.** Ship a read-only SQLite file to many locations (or use embedded replicas) and serve reads locally. Write to a central primary.

**Queues, caches and local state.** SQLite makes a good job queue or cache for a single-node app, and a good local store for agents, CLIs and services that need durable state without a database server.

**Application file format and data interchange.** The SQLite team recommends it as an application file format, and it's a far better format for shipping datasets than CSV: typed, indexed, queryable, and one file.

## 9. Schema changes

SQLite's `ALTER TABLE` supports only a few operations: renaming tables and columns, adding columns (with restrictions), and since 3.35 (2021) dropping columns in simple cases. For anything else, such as changing a column's type, adding a constraint, or changing a primary key, SQLite's documentation describes a generalised procedure:

1. Begin a transaction (with foreign key enforcement temporarily disabled).
2. Create a new table with the desired schema.
3. Copy data across with `INSERT INTO new SELECT ... FROM old`.
4. Drop the old table and rename the new one.
5. Recreate indexes, triggers and views, run `PRAGMA foreign_key_check`, and commit.

Because the whole thing runs in one transaction, it's atomic, but it holds the write lock for the duration of the copy, so large tables mean a long write pause. For big tables, the expand-contract and batched backfill ideas from the online schema migrations reading still apply: add new columns, backfill in small transactions, switch reads, then remove old columns later. In database-per-tenant designs, migration tooling must apply changes to every file and cope with some files being on an older version for a while.

## 10. When to choose something else

SQLite's own checklist is short and good:

1. **Is the data separated from the application by a network?** If many machines need to write to the same database directly, choose a client/server database. In particular, **don't put SQLite on a network filesystem** (NFS, SMB and similar): file locking on them is often unreliable, which can corrupt the database, and WAL mode doesn't work there at all.
2. **Many concurrent writers that can't take turns?** Choose client/server. Postgres's row-level locking and MVCC let many transactions write different rows simultaneously.
3. **Data too big for one file to be comfortable?** Into the terabytes, client/server databases spread data across files and volumes and have better tools for it.
4. **Otherwise, SQLite.**

Some practical additions:

- **You need automatic failover in seconds.** A single-node SQLite setup fails over by restoring, which takes minutes. If your availability target can't tolerate that, you need a replicated database (managed Postgres with a standby, or one of the replicated SQLite systems with their own trade-offs).
- **Many services share the database.** SQLite works best when one application owns the file. If several services need the same data, they need a server in front of it anyway.
- **You rely on Postgres features.** Rich types, extensions (PostGIS, pgvector), mature online DDL, fine-grained roles and logical replication to analytics systems.
- **Your team's operational tooling assumes a database server.** Monitoring, access control, migration tools and on-call runbooks all differ. That's a real cost, though often a smaller one than people expect.

The honest summary is that SQLite moves complexity out of operations and into a few design decisions: one writer, one machine, asynchronous copies. If those fit your product, the result is faster and simpler than the default stack. If they don't, no amount of tuning will make SQLite into a distributed database.

## Key takeaways

- SQLite is a library that reads and writes one file of B-tree pages. There's no server, no network hop and no connection management, so queries cost microseconds and N+1 patterns stop hurting.
- Use **WAL mode**: readers and the single writer don't block each other and commits are fast appends. Keep processes on one machine and never copy the main file alone.
- Only **one write transaction runs at a time**. Set `busy_timeout`, start write transactions with **BEGIN IMMEDIATE** to avoid upgrade failures, keep them short, batch writes, and consider a single writer connection plus a reader pool. Watch for checkpoint starvation and a growing WAL.
- Fix the defaults: `synchronous=NORMAL` (fast, safe against app crashes, may lose the last commits on power loss) or `FULL` for ledgers, `foreign_keys=ON`, STRICT tables, `PRAGMA optimize`.
- One machine is fast: Expensify measured about 4M simple reads per second on a 192-core server, and Rails 8 makes SQLite a production default, with database-backed cache, queue and pub/sub.
- Durability is your job: use the backup API or `VACUUM INTO`, and stream changes with **Litestream** (v0.5: LTX files compacted at 1 s, 30 s, 5 min and 1 h, plus a VFS that queries backups in place and at past times). Replication is asynchronous and failover is a restore.
- For more than one machine, LiteFS, rqlite, dqlite, Bedrock, libSQL and D1 trade some of SQLite's simplicity for replication. Choose Postgres when many machines or services must write, writes can't take turns, data is in the terabytes, or you need fast automatic failover.

## Discussion questions

1. Take one service you run today. What is its peak write rate, and how long does a typical write transaction take? Could those writes take turns behind one writer, and what would you batch?
2. Your SQLite-backed app starts throwing "database is locked" errors under load even though `busy_timeout` is set to 5 seconds. What are the two most likely causes, and how would you tell them apart?
3. Litestream's replication is asynchronous and failover means restoring onto a new machine. Write down the recovery point and recovery time you'd actually get for a 20 GB database, and decide whether your product can accept them.
4. You're building a B2B product with 5,000 customers. Compare one shared Postgres database with a SQLite file per customer, covering isolation, migrations, analytics, backups and noisy neighbours. Which would you pick and why?
5. Which of your systems currently use Redis only as a job queue or cache? What would you gain and lose by moving them into the main database, as Rails 8's Solid Queue and Solid Cache do?

## Sources

- SQLite, "Appropriate Uses For SQLite" (100K hits/day guidance, size limit, client/server checklist). https://www.sqlite.org/whentouse.html
- SQLite documentation: "Write-Ahead Logging", "File Locking and Concurrency", "PRAGMA Statements", "STRICT Tables", "ALTER TABLE" (generalised schema change procedure), "Many Small Queries Are Efficient In SQLite", "Online Backup API", "How SQLite Is Tested". https://www.sqlite.org/docs.html
- Fly.io blog, "Litestream v0.5.0 is Here", 2025. https://fly.io/blog/litestream-v050-is-here/
- Fly.io blog, "Litestream VFS", 11 December 2025. https://fly.io/blog/litestream-vfs/
- David Barrett, "Scaling SQLite to 4M QPS on a single server (EC2 vs Bare Metal)", Expensify blog, 8 January 2018. https://use.expensify.com/blog/scaling-sqlite-to-4m-qps-on-a-single-server
- Ruby on Rails, "Rails 8.0: No PaaS Required", 7 November 2024. https://rubyonrails.org/2024/11/7/rails-8-no-paas-required
- Ben Johnson, "Why I Built Litestream", 2021; Fly.io LiteFS documentation.
- rqlite, dqlite, Expensify Bedrock, libSQL/Turso and Cloudflare D1 / Durable Objects documentation.
- Simon Willison's weblog, notes on Litestream and SQLite in production.

*Verification note: SQLite's appropriate-uses guidance and checklist, the Litestream v0.5 format and compaction levels, the Litestream VFS behaviour, Expensify's hardware and benchmark figures, and the Rails 8 claims (WAL and IMMEDIATE defaults, Solid Cache at Basecamp, Solid Queue at HEY) were checked against the original pages today. SQLite internals, PRAGMA behaviour, the deferred-transaction upgrade issue, STRICT tables in 3.37 and DROP COLUMN in 3.35, and the descriptions of LiteFS, rqlite, dqlite, Bedrock, libSQL and D1 are from memory and project documentation. Replication projects change quickly, so check their current status before relying on them.*
