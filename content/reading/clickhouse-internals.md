---
title: "ClickHouse internals: why it scans billions of rows a second"
date: 2026-12-17
summary: How ClickHouse stores and queries data, and how teams like Cloudflare and Uber use it. Covers why analytics needs a different engine, MergeTree parts, column files, granules, the sparse primary index and marks, choosing the ORDER BY key, compression codecs and LowCardinality, data-skipping indexes and projections, insert batching and the too-many-parts problem, partitions and TTL, mutations, lightweight deletes and ReplacingMergeTree, vectorised execution and PREWHERE, materialized views as insert triggers with aggregate states, sharding and replication with ClickHouse Keeper, Cloudflare's HTTP analytics and Uber's log platform, joins and other limits, and when to choose it.
tags: analytics, databases
daily: true
---

Ask a row-oriented database like Postgres "how many requests per country returned a 5xx in the last hour?" over a billion-row table and it will read every column of every matching row, one row at a time. Ask ClickHouse and it reads two columns, skips most of the table without opening it, decompresses data in blocks, and runs the aggregation over thousands of values per CPU instruction batch. The difference is routinely one to three orders of magnitude. ClickHouse started inside Yandex as the engine for its web analytics product, was open-sourced in 2016, and is now used for product analytics, observability, logs, security events and billing pipelines at many large companies. This reading explains how its storage engine, MergeTree, actually works, which design choices make it fast, where those choices make it awkward (updates, deletes, joins, small inserts), and how Cloudflare and Uber built real systems on it.

## 1. Why analytics needs a different engine

Transactional (OLTP) workloads read and write a few rows at a time by key: fetch this user, update that order. Row stores are built for that: a row's columns live together, so reading or updating one row touches one place, and B-tree indexes find rows quickly.

Analytical (OLAP) workloads look different:

- Queries **scan** millions to billions of rows but touch **few columns** (a timestamp, a status code, a country).
- Data is mostly **appended** (events, logs, metrics) and rarely updated.
- Results are **aggregates** (counts, sums, percentiles, distinct counts), not individual rows.
- Latency targets are interactive: sub-second to a few seconds for dashboards.

A **column store** fits this shape. Each column is stored separately, so a query reads only the columns it uses. Values of one column are similar, so they compress far better than rows, which means less I/O. And operating on a column at a time lets the CPU process values in tight loops with SIMD instructions instead of interpreting one row at a time. The Parquet and lakehouse reading covers the same ideas for files on object storage; ClickHouse applies them in a database that also handles continuous ingestion and serves queries with low latency.

## 2. MergeTree: parts, columns and the ORDER BY key

ClickHouse has many table engines, but almost everything real uses the **MergeTree** family. A MergeTree table is declared with a sort key:

```sql
CREATE TABLE http_requests
(
    timestamp   DateTime,
    zone_id     UInt32,
    country     LowCardinality(String),
    status      UInt16,
    bytes       UInt64,
    url         String
)
ENGINE = MergeTree
PARTITION BY toYYYYMM(timestamp)
ORDER BY (zone_id, timestamp);
```

The storage model:

<!--diagram:mergetree-1217-->

- **Every INSERT writes a new part.** A part is an immutable directory containing the inserted rows **sorted by the ORDER BY key**, stored column by column.
- **Background merges** combine smaller parts into larger ones, re-sorting as they go, much like compaction in an LSM tree (the LSM reading covers that analogy). Parts are never modified in place. A merge writes a new part and the old ones are deleted.
- **Each column is a separate compressed file** inside the part. Reading `status` never touches `url`.

### Granules and the sparse primary index

Inside a part, rows are divided into **granules** of 8,192 rows by default (`index_granularity`). A granule is the smallest unit ClickHouse reads.

The **primary index** (`primary.idx`) stores the ORDER BY key values of only the **first row of each granule**. It's **sparse**: a part with a billion rows has about 122,000 index entries, small enough to keep in memory for every part of a large table. This is the opposite of a B-tree, which has one entry per row and can find any single row directly. ClickHouse's index can't find a row; it can only say "the rows you want must be in these granules", which is exactly what a range scan needs.

**Mark files** map each granule to its position in each column's compressed file (an offset to the compressed block plus an offset inside the decompressed block), so ClickHouse can seek directly to the granules it needs.

The ClickHouse documentation's worked example shows the effect: on a table of about 30 million rows spread over three parts and 3,609 granules, a query filtering on the leading key columns selected **3 of 3,609 granules** and read about 24,600 rows instead of 30 million.

### Choosing the ORDER BY key

Because the index is sparse and sorted, the ORDER BY key decides which queries are fast. Rules of thumb from ClickHouse's guidance and experience:

- **Put the columns you filter on most at the front.** A filter on the first key column can skip granules efficiently; a filter only on the third column usually can't, because rows matching it are scattered across all granules.
- **Order key columns from low to high cardinality** where it matches your filters. `(tenant_id, event_type, timestamp)` keeps each tenant's data together, and within it each event type together, which helps both skipping and compression.
- **Time usually goes after the main filter dimension**, not first, unless almost every query is "everything in this time range".
- **Sorting helps compression.** Neighbouring rows with the same key prefix have similar values in other columns too, so they compress better.

The primary key can be a prefix of the sort key if you want a shorter index than the full sort order. And since the key can't be changed without rewriting the table, it's the most important schema decision you make.

## 3. Compression and types

Analytical data compresses well, and ClickHouse gives you control over how.

- Columns are compressed in blocks, with **LZ4** by default (fast to decompress) or **ZSTD** (better ratio, more CPU).
- **Specialised codecs** transform data before general compression: `Delta` and `DoubleDelta` for monotonic values such as timestamps and counters, `Gorilla` for floating-point gauges (the same XOR technique as the time-series database reading), and `T64` for integers that use few bits.
- **`LowCardinality(String)`** dictionary-encodes strings with a modest number of distinct values (countries, status names, service names), storing small integers instead of repeated strings, which shrinks storage and speeds up filtering and grouping.
- **Choose the smallest type**: `UInt16` for status codes, `DateTime` rather than a string, `Enum` for fixed sets. Smaller types mean more values per cache line and per SIMD register.

Compression matters for speed, not just storage: if data is a tenth the size on disk, a scan reads a tenth the bytes. Cloudflare's 2018 estimate for one year of HTTP request logs at 6 million requests per second was about 18.5 PiB in ClickHouse with three replicas, versus about 274 PiB for the raw Cap'n Proto logs.

## 4. Skipping more data: skip indexes and projections

The primary index only helps queries that filter on the leading key columns. Two features extend it.

**Data-skipping indexes** store a small summary per block of granules for some other column or expression, so ClickHouse can skip blocks that can't match:

- `minmax`: min and max per block, good for columns correlated with the sort order (an `id` that grows with time).
- `set(N)`: the distinct values in the block, if there are at most N.
- `bloom_filter`, `tokenbf_v1`, `ngrambf_v1`: Bloom filters over values, tokens or n-grams, useful for "does this block contain this trace ID or this word?" (the probabilistic data structures reading explains Bloom filters).

They only help when matching values are **clustered**. A Bloom filter on a value that appears in every block skips nothing and costs time to check.

**Projections** store an additional copy of the data (or an aggregate of it) inside each part, sorted by a different key. The optimiser picks a projection automatically when it serves a query better. They're the ClickHouse answer to "I need fast queries by `user_id` and by `url`", at the cost of extra storage and insert work.

## 5. Inserts, parts and merges

The part-per-insert design gives ClickHouse very high ingest throughput, with one hard rule: **insert in batches**.

Every insert has a fixed cost and creates at least one part. Thousands of tiny inserts per second create thousands of tiny parts, merges fall behind, queries have to open many parts, and eventually ClickHouse rejects inserts with a "too many parts" error. ClickHouse's documentation recommends **at least 1,000 rows per insert, ideally 10,000 to 100,000**, and about **one insert query per second** per table.

If clients can't batch (many small producers), the options are:

- **Async inserts**: the server buffers small inserts and flushes them as one part when a size or time threshold is reached. Clients can choose whether to wait for the flush before getting an acknowledgement, trading latency for durability.
- **Buffer through a queue**: producers write to Kafka, and a consumer (ClickHouse's Kafka engine, or your own) writes large batches. Cloudflare and Uber both put Kafka in front of ClickHouse.

### Partitions and TTL

`PARTITION BY` splits a table into independent groups of parts, usually by month or day. Merges never cross partitions, and partitions can be dropped instantly, which makes retention cheap: `ALTER TABLE ... DROP PARTITION` deletes a month of data by removing directories. TTL rules automate this, deleting rows or moving old parts to cheaper storage (such as object storage) after a period.

Partitioning is **not** an indexing tool in ClickHouse. Too many partitions (for example by hour over years, or by customer) create too many small parts and slow everything down. Partition by time at a coarse grain and let the ORDER BY key do the filtering.

## 6. Updates and deletes

Immutable parts make changing data the awkward part of ClickHouse. There are several mechanisms, each with trade-offs.

- **Mutations** (`ALTER TABLE ... UPDATE` and `ALTER TABLE ... DELETE`) rewrite every part that contains affected rows, asynchronously in the background. They're fine for occasional corrections and GDPR deletions, and terrible as a frequent operation.
- **Lightweight deletes** (`DELETE FROM ... WHERE`) mark rows as deleted with a hidden mask column instead of rewriting parts. Queries skip masked rows immediately and the rows are physically removed during later merges.
- **ReplacingMergeTree** turns updates into inserts: you insert a new version of a row with the same sorting key, and during merges ClickHouse keeps only the latest version (by an optional version column). Until a merge happens, both versions exist, so queries must use `FINAL` (which deduplicates at query time, at some cost) or aggregate with `argMax` to read the latest version. This is the usual way to model slowly changing data such as user profiles.
- **CollapsingMergeTree** and **VersionedCollapsingMergeTree** cancel rows using a sign column (+1 for a row, -1 to cancel it), useful for changelog-style streams.

The theme is that ClickHouse is **eventually deduplicated**: correctness depends on understanding when merges happen, and query patterns must account for duplicates that haven't been merged yet.

## 7. Query execution

Reading less data is half the story. The other half is processing what's read quickly.

- **Vectorised execution.** Operators work on blocks of column values (thousands at a time) rather than single rows, which keeps the CPU's pipelines and caches busy and lets the compiler and hand-written code use SIMD instructions. The StarRocks-era engines share this design; ClickHouse was one of the first to push it hard in open source.
- **Parallelism.** A query is split across all cores, with parts and granule ranges assigned to threads, and across shards in a cluster.
- **PREWHERE.** ClickHouse first reads only the columns needed for the filter, evaluates it, and then reads the other columns only for granules with matching rows. It often does this automatically. For queries with a selective filter on a small column and wide output columns, it saves a lot of I/O.
- **Approximate functions.** `uniq` (an adaptive sketch), `uniqHLL12`, `quantileTDigest` and others return close answers using much less memory than exact counts, which matters at billions of rows (the probabilistic data structures reading explains HyperLogLog and t-digest).
- **Memory limits.** GROUP BY over high-cardinality keys can use a lot of memory; ClickHouse can spill to disk, but setting per-query memory limits protects the server.

## 8. Materialized views and pre-aggregation

In ClickHouse, a **materialized view is an insert trigger**. When a block of rows is inserted into the source table, the view's query runs on **that block** and the result is inserted into a target table. It doesn't re-scan the source table, so it's cheap, but it also means it only sees new inserts (not updates or deletes to the source).

Combined with aggregating engines, this gives incremental rollups:

- **SummingMergeTree** sums numeric columns for rows with the same key during merges.
- **AggregatingMergeTree** stores **intermediate aggregate states** (`uniqState`, `quantileState`, `sumState`) that merges combine, and queries finish with `-Merge` functions (`uniqMerge`). That makes even distinct counts and percentiles incrementally maintainable.

A typical pipeline: raw events land in a MergeTree table with a short TTL, and materialized views maintain per-minute and per-hour aggregates in AggregatingMergeTree tables kept for years. Dashboards query the aggregates.

### Case study: Cloudflare's HTTP analytics (2018)

Cloudflare's 2018 post describes replacing an analytics pipeline built in 2014, where Go consumers aggregated logs per minute into a single Postgres instance, cron jobs rolled them up, and a 12-node Citus cluster served the API. It had single points of failure, thousands of lines of glue code, frequent incidents, and an API that struggled beyond about 15 queries per second, so large customers were rate-limited.

The replacement fed raw request logs from Kafka (via 106 Go consumers that no longer aggregated) into a **36-node ClickHouse cluster** with replication factor 3, at an average of **6 million HTTP requests per second** (peaks of 8 million) and about **11 million inserted rows per second** across pipelines. Aggregates were built with materialized views using SummingMergeTree and AggregatingMergeTree (they contributed a `sumMap` function to sum map columns). One tuning detail is instructive: lowering index granularity on the small aggregate tables from 8,192 to 32 cut latency by about half and tripled throughput, because queries on aggregates read few rows and coarse granules forced them to read far more than needed. The API went from about 15 to 40 queries per second in production with rate limits removed, and the Postgres and Citus systems were decommissioned.

## 9. Sharding and replication

ClickHouse scales out with two independent mechanisms.

- **Replication**: `ReplicatedMergeTree` tables keep copies of a table on several servers. Replicas coordinate through **ClickHouse Keeper** (a Raft-based, ZooKeeper-compatible service; older clusters used ZooKeeper itself): they record which parts exist, fetch parts from each other, and agree on merges. Inserts can go to any replica, and inserted blocks are deduplicated by hash so a retried insert doesn't create duplicates.
- **Sharding**: data is split across shards, each with its own replicas, and a **Distributed** table acts as a view over all shards. Queries to it fan out to one replica per shard, run in parallel, and merge results. Inserts through it are routed by a sharding key.

Joins and aggregations across shards need care: the default `JOIN` sends the right-hand table to every shard, and `GLOBAL JOIN` or co-locating data by the same sharding key are the standard workarounds.

Managed **ClickHouse Cloud** uses a different design that separates storage and compute, keeping parts on object storage with a shared-storage MergeTree variant, so compute nodes can scale without re-sharding. That mirrors the move to object storage in streaming systems covered in an earlier reading.

## 10. Case study: Uber's log analytics

Uber's 2021 post "Fast and Reliable Schema-Agnostic Log Analytics Platform" describes replacing an Elasticsearch (ELK) logging stack with one built on ClickHouse. The problems with Elasticsearch were specific and common:

- **Schema conflicts**: Elasticsearch infers a type for each field and dropped logs when a service reused a field name with a different type.
- **Operational load**: 20+ Elasticsearch clusters and 50+ Logstash pipelines per region, with heavy queries and mapping explosions able to freeze clusters.
- **Cost**: indexing every field was expensive, yet only about 5% of indexed fields were ever queried.
- **Aggregation speed**: over 80% of queries were aggregations, and dashboards over an hour of logs (about 1.3 TB) were slow, with 6-hour queries often timing out.

Their ClickHouse schema went through three iterations. Raw JSON was too slow to parse at query time. One column per field and type was about 50 times faster but created too many column files. The final design flattened each log into key/value pairs **grouped by value type** and stored them in paired array columns (`string.names` / `string.values`, and so on), with dedicated columns for common metadata, the raw log kept in `_source`, and **frequently queried fields promoted to materialized columns** automatically. Type conflicts were resolved at query time instead of dropping data.

Results: a single ClickHouse node ingested about **300,000 logs per second**, roughly ten times a single Elasticsearch node; ingestion latency stayed under a minute; cross-region queries usually returned in seconds; compression was about 3x, up to 30x; and **hardware cost fell by more than half**. ClickHouse has since added native JSON and dynamic types that make this kind of schema easier, but the idea of promoting hot fields to real columns remains a good one.

## 11. Limits and sharp edges

ClickHouse is not a general-purpose database, and treating it like one causes pain.

- **Not OLTP.** No row-level locking, limited transactions, expensive updates. Keep the source of truth in an OLTP database and stream changes into ClickHouse (the CDC ideas from the exactly-once and schema migration readings apply).
- **Small inserts hurt.** Batch, use async inserts, or put a queue in front.
- **Joins need design.** ClickHouse's join support has improved a lot (multiple algorithms, better planning), but large joins still need thought: denormalise where you can, use dictionaries for dimension lookups, keep the smaller table on the right, and co-locate shards.
- **Point lookups are fine, not great.** Fetching one row by a non-key column scans granules; by the primary key it reads at least a granule of 8,192 rows.
- **Eventual deduplication.** ReplacingMergeTree and collapsing engines require `FINAL` or careful queries until merges catch up.
- **Key choice is permanent.** Changing ORDER BY means creating a new table and copying data.

## 12. When to choose it

ClickHouse fits when:

- Data is append-mostly events, logs, metrics, traces or clickstreams.
- Queries are aggregations over large ranges with interactive latency needs.
- You can batch ingestion (often via Kafka).
- You're willing to design the sort key, codecs and rollups around your query patterns.

Alternatives worth weighing: **StarRocks and Apache Doris** (stronger joins and an MPP planner with a MySQL-compatible interface; see the StarRocks reading), **Apache Druid and Pinot** (real-time OLAP with pre-built indexes, popular for user-facing analytics), **DuckDB** (in-process analytics on a single machine and on Parquet files), and **cloud warehouses** such as BigQuery, Snowflake and Redshift (fully managed, elastic, usually higher latency and cost per query for always-on dashboards). For logs and observability specifically, several newer platforms are themselves built on ClickHouse.

## Key takeaways

- Analytics scans many rows but few columns, so a column store that reads only needed columns, compresses well and processes values in vectorised batches wins by orders of magnitude.
- MergeTree writes each INSERT as an immutable part sorted by the ORDER BY key, stores each column in its own compressed file, and merges parts in the background.
- Parts are divided into 8,192-row granules. The sparse primary index holds one key per granule and mark files point into each column file, so queries skip whole granules; the docs' example reads 3 of 3,609 granules.
- The ORDER BY key is the key decision: put frequently filtered, lower-cardinality columns first. Use codecs, LowCardinality and small types; add skip indexes and projections for other access paths.
- Batch inserts (10,000 to 100,000 rows, about one insert per second per table) or use async inserts or Kafka, or you'll hit too many parts. Partition coarsely by time and use TTL for retention.
- Updates and deletes are mutations, lightweight deletes, or versioned inserts with ReplacingMergeTree and FINAL; deduplication is eventual.
- Materialized views are insert triggers; with AggregatingMergeTree and -State/-Merge functions they maintain rollups incrementally, as Cloudflare did at 6M requests per second on 36 nodes.
- ReplicatedMergeTree with ClickHouse Keeper replicates; Distributed tables shard. Uber cut logging hardware costs by more than half moving from Elasticsearch to ClickHouse with a type-grouped array schema.

## Discussion questions

1. Pick an events table you know. Which three queries matter most, and what ORDER BY key would serve them? Which query would still be slow?
2. A thousand services each send a few events per second directly to ClickHouse and the cluster starts rejecting inserts with "too many parts". What are your options, and which would you choose?
3. You need user profile attributes (which change occasionally) joined to billions of events. Would you use ReplacingMergeTree, a dictionary, denormalisation at ingest, or something else? What are the correctness risks of each?
4. Cloudflare got large gains from lowering index granularity on small aggregate tables. When would a smaller granularity hurt instead of help?
5. Your logging platform runs on Elasticsearch. Using Uber's experience, which of your pain points would ClickHouse fix, and which capabilities (full-text search features, for instance) might you lose?

## Sources

- ClickHouse documentation, "A practical introduction to primary indexes in ClickHouse" (granules, sparse index, worked example). https://clickhouse.com/docs/primary-indexes
- ClickHouse documentation, "Bulk inserts" and "Selecting an insert strategy" (batch sizes, insert rate, async inserts). https://clickhouse.com/docs/optimize/bulk-inserts
- ClickHouse documentation: MergeTree engine family, ReplacingMergeTree, AggregatingMergeTree, materialized views, data-skipping indexes, projections, compression codecs, LowCardinality, lightweight deletes, ClickHouse Keeper, Distributed tables.
- Alex Bocharov, "HTTP Analytics for 6M requests per second using ClickHouse", Cloudflare blog, 6 March 2018. https://blog.cloudflare.com/http-analytics-for-6m-requests-per-second-using-clickhouse/
- Chao Wang and Xiaobing Li, "Fast and Reliable Schema-Agnostic Log Analytics Platform", Uber Engineering, 19 February 2021. https://www.uber.com/blog/logging/
- Robert Schulze et al., "ClickHouse - Lightning Fast Analytics for Everyone", PVLDB 17(12), 2024.
- Daniel Abadi et al., "The Design and Implementation of Modern Column-Oriented Database Systems", Foundations and Trends in Databases, 2013.

*Verification note: the primary index and granule details and worked example, the insert batching guidance, and the Cloudflare and Uber figures were checked against the linked pages today. The 2016 open-sourcing date, codec, skip index, projection, mutation, lightweight delete, ReplacingMergeTree, materialized view, Keeper and Distributed-table behaviour, and the ClickHouse Cloud shared-storage design are from memory of the documentation and the 2024 VLDB paper, so check the docs for your version.*
