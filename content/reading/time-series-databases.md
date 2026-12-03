---
title: "Time-series databases: how metrics storage handles millions of points per second"
date: 2026-12-03
summary: What makes time-series workloads different and how databases are built for them. Covers the data model (series, labels, samples), write and query patterns, Facebook's Gorilla and its delta-of-delta and XOR compression, the Prometheus TSDB (head block, WAL, two-hour blocks, compaction, inverted index), the cardinality problem and series churn, downsampling and retention, long-term and distributed storage (Thanos, Cortex/Mimir, VictoriaMetrics), columnar and relational approaches (InfluxDB 3, ClickHouse, TimescaleDB), and a capacity-planning method.
tags: databases, observability
daily: true
---

A time series is a sequence of values indexed by time: CPU usage every 15 seconds, request latency per minute, the temperature from a sensor, the price of a stock. Individually these are tiny, just a timestamp and a number. But a medium-sized company's monitoring system may track millions of series, each producing a point every few seconds, which adds up to hundreds of thousands or millions of writes per second, almost all of them appends of "now". Queries look different too: nobody asks for one point; they ask for the average over the last hour, grouped by service, for a dashboard that refreshes every 30 seconds. General-purpose databases can store this data, but specialized time-series databases (TSDBs) do it with a fraction of the storage and far better query speed, by exploiting how regular the data is. This piece explains how, using Facebook's Gorilla paper and the Prometheus TSDB as the main examples, and then covers the problems that bite in production: cardinality, churn, retention and scaling beyond one machine.

## 1. What makes time-series data different

The **data model** used by most modern metrics systems (Prometheus, OpenTelemetry metrics, InfluxDB, VictoriaMetrics) looks like this:

```text
http_requests_total{service="checkout", method="POST", status="200", pod="checkout-7f9c"}
  → (1764730800, 18234), (1764730815, 18301), (1764730830, 18377), ...
```

- A **metric name** (`http_requests_total`).
- A set of **labels** (also called tags or dimensions): key-value pairs that identify *which* series this is.
- The metric name plus the full label set identifies a **series**.
- Each series is a sequence of **samples**: (timestamp, value) pairs, where the value is usually a 64-bit float.

The **workload** has distinctive features:

- **Writes are append-mostly and arrive roughly in time order.** Updates to old data are rare, and late or out-of-order points are the exception.
- **Write volume is high and steady.** A Prometheus server scraping 10,000 targets with 1,000 series each every 15 seconds ingests about 670,000 samples per second, all day.
- **Recent data is queried far more than old data.** Dashboards and alerts look at the last few minutes or hours.
- **Queries scan ranges and aggregate.** "Rate of requests per second over 5-minute windows, summed by service, for the last 6 hours" touches many series and many points but returns a small result.
- **Old data loses value.** Per-second detail from last year is rarely needed; hourly averages might be.
- **Deletes are by time.** Retention drops whole time ranges, not individual rows.

A relational table with an index on `(series_id, timestamp)` can handle this at small scale. At large scale it wastes space (a B-tree index entry and row header per 16 bytes of actual data), struggles with the write rate, and has to read far more bytes than necessary for range scans. TSDBs are built to avoid this.

## 2. Gorilla: compressing points to a couple of bytes

In 2015 Facebook published **"Gorilla: A Fast, Scalable, In-Memory Time Series Database"** at VLDB. Facebook's monitoring system had outgrown its HBase-based storage: queries were too slow for interactive debugging. Gorilla was an in-memory cache in front of it holding the most recent day or so of data, and it was later released as open source under the name **Beringei** (2017). Facebook described Beringei as storing up to 10 billion unique series and serving 18 million queries per minute, with a p95 read latency of about 65 microseconds.

Keeping that much data in memory required aggressive compression. A raw point is 16 bytes: a 64-bit timestamp and a 64-bit float. Gorilla's insight was that consecutive points in a series are highly predictable, so it stores the *difference* from the prediction, using as few bits as possible. Facebook reported compressing real-world data by more than 90%; the paper reports an average of about 1.37 bytes per point.

### Timestamps: delta of delta

Metrics are usually collected at fixed intervals, say every 60 seconds. So the **delta** between consecutive timestamps is almost always the same, and the **delta of delta** (the change in the interval) is almost always zero.

Gorilla stores each block's first timestamp in full, then the first delta, and after that only the delta of delta, using a variable-length code:

- A delta of delta of **0** is stored as a single `0` bit.
- Small values (in the paper, within about ±64) use a 2-bit prefix plus 7 bits.
- Larger ranges use longer prefixes and more bits, with a full 32-bit fallback.

For a series scraped on schedule, most timestamps cost **1 bit**.

### Values: XOR with the previous value

Floating-point values are harder, but consecutive values are often identical or close. Gorilla XORs each value with the previous one:

- If the value is **unchanged**, the XOR is zero, stored as a single `0` bit.
- If it changed, the XOR has a run of **leading zeros** and **trailing zeros** (because close floats share the sign, exponent and high-order mantissa bits), with a block of "meaningful" bits in the middle. Gorilla stores a control bit or two, and either reuses the previous window of meaningful bits or stores the new number of leading zeros (5 bits) and the length of the meaningful block (6 bits), followed by the meaningful bits themselves.

Counters that increase slowly, gauges that rarely change and integers stored as floats all compress very well. Truly random values compress poorly, but those are uncommon in monitoring.

<!--diagram:gorilla-encoding-1203-->

The cost is that the data can only be decoded **sequentially** within a block, because each point depends on the previous one. That's fine for time-series queries, which read ranges anyway. Gorilla's ideas (and close variants) are now used in Prometheus, InfluxDB, VictoriaMetrics, M3 and many others.

## 3. Inside the Prometheus TSDB

Prometheus is the most widely used open-source metrics system, and its storage engine, rewritten from scratch for Prometheus 2.0 in 2017 by Fabian Reinartz, is a good model of a modern single-node TSDB. The Prometheus team reported that 2.0 used 20-40% of the CPU and 33-50% of the disk space of version 1.8, and handled high series churn much better.

### The write path: head block and WAL

New samples go into the **head block**, which lives in memory. For each active series, the head keeps an open **chunk** of compressed samples (Gorilla-style encoding), up to about 120 samples per chunk. Full chunks are written to disk and memory-mapped, so the head doesn't have to hold all of them in RAM.

To survive crashes, every write is first appended to a **write-ahead log** (WAL) on disk, in **128 MB segment files**. After a restart, Prometheus replays the WAL to rebuild the head. WAL compression, enabled by default since version 2.20, roughly halves its size. (The WAL reading covered the general principles.)

### Blocks and compaction

Every **two hours**, the oldest part of the head is written out as an immutable **block**: a directory containing:

- `chunks/`: the compressed samples, in segment files of up to 512 MB,
- `index`: the series and their labels, plus an inverted index,
- `meta.json`: the block's time range and statistics,
- `tombstones`: records of deleted data (deletion is lazy; tombstones mark data to skip until compaction removes it).

In the background, **compaction** merges small blocks into larger ones covering longer time ranges, up to 10% of the retention period or 31 days, whichever is smaller. Larger blocks mean fewer files to open per query and a more compact index.

**Retention** is then trivial: when a whole block is older than the retention period (15 days by default), Prometheus deletes the directory. There's no per-row deletion and no vacuuming.

This design resembles an LSM tree (covered in an earlier reading): an in-memory buffer protected by a WAL, flushed to immutable sorted files, merged in the background. The difference is that the files are organized by **time** rather than by key, which matches how the data is queried and deleted.

### The inverted index

A query like `http_requests_total{service="checkout", status=~"5.."}` first has to find the matching series. Each block's index works like a search engine's:

- Each series gets a numeric ID.
- For each **label pair** (`service="checkout"`), the index keeps a sorted **postings list** of series IDs that have it.
- Finding series matching several labels means **intersecting** postings lists; regular expressions are matched against the label's values first, then their postings lists are combined.

The series then point to their chunks, which are read and decoded for the requested time range. Because postings lists are per block, a query over the last hour only touches the head and maybe one block.

### Sizing

The Prometheus documentation says it stores about **1-2 bytes per sample** on average and gives a simple capacity formula:

```text
needed_disk_space = retention_time_seconds × ingested_samples_per_second × bytes_per_sample
```

At 100,000 samples per second, 15 days of retention and 2 bytes per sample, that's about 260 GB. Real-world numbers vary with the data: an independent 2018 benchmark by Percona measured about 3 bytes per sample on its workload. The docs also make an important point: because compression works *within* a series, reducing the **number of series** saves more than reducing how often you scrape.

## 4. Cardinality: the problem that bites everyone

**Cardinality** is the number of distinct series. It's the main cost driver of a TSDB, more than the number of samples, because each active series needs memory in the head (labels, an open chunk, index entries) and space in every block's index.

The number of series for a metric is the product of its labels' distinct values:

```text
http_request_duration_seconds_bucket
  × 50 services × 10 endpoints × 5 methods × 6 status codes × 12 buckets × 20 pods
  = 3.6 million series
```

That's for one histogram metric. Add a label with unbounded values (a user ID, a request ID, a full URL with query parameters, an email address) and the count becomes effectively infinite, and the TSDB runs out of memory. This is called a **cardinality explosion**, and it's one of the most common causes of monitoring outages.

Practical rules:

- **Never use unbounded values as labels.** User IDs, request IDs, raw URLs and error messages belong in logs or traces (the observability reading covered how exemplars link metrics to traces).
- **Watch per-metric series counts.** Prometheus exposes its own head series count and has a TSDB status page showing the metrics and labels with the most series.
- **Drop or aggregate at ingestion** with relabeling rules, for example removing a `pod` label from metrics where per-pod detail isn't needed.
- **Set limits** on series per scrape target or per tenant, so one bad deploy can't take down the monitoring system.

### Series churn

A related problem is **churn**: series that appear briefly and disappear. In Kubernetes, each new pod name creates new series for every metric it exposes; a deployment that restarts 200 pods creates 200 new sets of series, and the old ones stop receiving data but stay in the index for their block's time range. Over a day of frequent deploys or autoscaling, the total number of series seen can be many times the number active at any moment. This was one of the main motivations for the Prometheus 2.0 rewrite: the old design kept one file per series, which fell apart with heavy churn. Even so, high churn increases memory, index size and query cost, so labels like pod name should be used deliberately.

## 5. Downsampling and retention

Not all data needs full resolution forever. Common patterns:

- **Tiered retention:** keep raw data for days or weeks, then 5-minute aggregates for months, then 1-hour aggregates for years.
- **Downsampling** keeps several aggregates per interval (min, max, sum, count, and sometimes last), so you can still compute averages and see peaks. Storing only the average hides spikes, which are often exactly what you're looking for.
- **Recording rules** (in Prometheus) or **continuous aggregates** (in TimescaleDB) precompute expensive queries, like per-service request rates, so dashboards read a small number of pre-aggregated series instead of thousands of raw ones.

Counters need care. A `rate()` over a downsampled counter is only correct if the downsampling preserves counter resets, which is why systems like Thanos store special aggregates for counters.

## 6. Beyond one machine

A single Prometheus server is deliberately simple: one node, local disk, no clustering. That raises three problems at scale: retention (local disks are finite), global queries (each server sees only its targets), and high availability (if the server dies, you lose data and alerts).

The common solutions:

- **Thanos** adds a sidecar next to each Prometheus that uploads completed two-hour blocks to **object storage** (S3, GCS). A query layer fans out to the sidecars for recent data and to a store gateway for historical blocks in object storage, deduplicating samples from HA pairs of Prometheus servers. A compactor downsamples old data in the bucket.
- **Cortex** and its successor **Grafana Mimir** take the other approach: Prometheus servers (or agents) **push** samples via `remote_write` to a horizontally scaled, multi-tenant cluster. Ingesters hold recent data in memory (with a WAL), replicate it across nodes, and write blocks to object storage, while queriers read from both. Series are spread across ingesters by consistent hashing.
- **VictoriaMetrics** and **M3** (from Uber) are separate TSDBs designed for high ingestion and compression that accept Prometheus remote writes and its query language.

Across all of these, the pattern is the same: **recent data hot and in memory, older data as immutable compressed blocks in cheap object storage**, with an index to find the right blocks. This is very similar to the lakehouse pattern from the Parquet and Iceberg reading, applied to metrics.

## 7. Other approaches: columnar and relational

Not every time-series store follows the Prometheus model.

- **InfluxDB** started with a custom engine (TSM, a time-structured merge tree). InfluxDB 3, built on the "IOx" project, moved to a **columnar** design using Apache Arrow, DataFusion and Parquet files in object storage, partly to handle high cardinality better: a columnar engine scans and filters columns rather than maintaining an index entry per series.
- **ClickHouse** and other columnar OLAP databases (covered in the StarRocks reading) are increasingly used for metrics, logs and events together. A `MergeTree` table sorted by `(metric, labels, timestamp)` with codecs like `Delta`, `DoubleDelta` and `Gorilla` (yes, named after the paper) compresses well and supports arbitrary SQL. They handle high-cardinality data better than index-per-series TSDBs, at the cost of being less specialized for PromQL-style queries.
- **TimescaleDB** is a Postgres extension. It partitions a table by time into **chunks** ("hypertables"), compresses older chunks into a columnar format, and adds continuous aggregates. Its main appeal is that it's Postgres: SQL, joins with relational data, existing tools and operational knowledge.

The trade-off is roughly: a purpose-built metrics TSDB gives the best compression and PromQL support for classic monitoring; a columnar database gives flexibility and better handling of high-cardinality, event-like data; a relational extension gives SQL and joins with business data.

## 8. A capacity-planning method

Before deploying or scaling a TSDB, estimate:

1. **Active series.** Count targets × series per target. Check with the TSDB's own metrics (`prometheus_tsdb_head_series` in Prometheus) once running.
2. **Churn.** How many new series per hour (deploys, autoscaling, short-lived jobs)? The total series per block can be much higher than the active count.
3. **Sample rate.** Active series ÷ scrape interval. 1 million series at 15-second intervals is about 67,000 samples per second.
4. **Disk.** Samples per second × retention × 1-2 bytes (measure your real ratio), plus headroom. The Prometheus docs recommend setting size-based retention to at most 80-85% of the allocated disk.
5. **Memory.** Driven mostly by active series in the head, plus query working sets. Measure under realistic load rather than relying on rules of thumb.
6. **Query load.** Count dashboards × panels × refresh rate, plus alert rules × evaluation frequency. Expensive queries that touch many series are often the real bottleneck; recording rules help.

Then set **limits** (series per target, per tenant, per query) so that the system degrades predictably rather than falling over when someone adds a bad label.

## Key takeaways

- A **series** is a metric name plus a label set; each holds (timestamp, value) **samples**. Workloads are append-heavy, recent-biased, range-and-aggregate, with deletes by time.
- **Gorilla** (VLDB 2015) stores timestamps as **delta of delta** (usually 1 bit) and values as **XOR with the previous value** (1 bit if unchanged), compressing data by over 90%; its open-source successor **Beringei** handled up to **10 billion** series.
- The **Prometheus TSDB** writes to an in-memory **head** protected by a **WAL** (128 MB segments), cuts **2-hour immutable blocks** with chunks, an **inverted index** and tombstones, **compacts** them (up to 10% of retention or 31 days), and deletes whole blocks at retention (default **15 days**). It averages **1-2 bytes per sample**.
- **Cardinality** (number of series) drives cost. Never use unbounded values as labels; watch per-metric series counts; set limits.
- **Churn** from short-lived pods inflates the index even when active series are stable.
- **Downsampling** should keep min, max, sum and count, and handle counter resets.
- At scale, **Thanos** (sidecar + object storage) and **Cortex/Mimir** (remote write to a cluster) keep recent data hot and old blocks in object storage.
- **Columnar** engines (InfluxDB 3, ClickHouse) and **relational** ones (TimescaleDB) trade some specialization for flexibility and better high-cardinality handling.

## Discussion questions

1. Which metric in your system has the most series, and which label is responsible? Would anyone notice if you dropped it?
2. A team wants to add `customer_id` as a label to latency metrics so they can find slow customers. What would you suggest instead?
3. How much does pod churn from deploys and autoscaling add to your series count over a day?
4. Why does Gorilla encoding make random access to a single point expensive, and why doesn't that matter much for typical queries?
5. When would you store metrics in ClickHouse or TimescaleDB rather than a Prometheus-compatible TSDB?
6. Your Prometheus server needs a year of retention. Would you choose Thanos, Mimir or something else, and why?

## Sources

- T. Pelkonen et al., "Gorilla: A Fast, Scalable, In-Memory Time Series Database", VLDB 2015
- Meta Engineering, ["Beringei: A high-performance time series storage engine"](https://engineering.fb.com/core-data/beringei-a-high-performance-time-series-storage-engine/), February 2017
- Prometheus documentation, ["Storage"](https://prometheus.io/docs/prometheus/latest/storage/) (blocks, WAL, compaction, retention, bytes per sample, capacity formula)
- Prometheus blog, ["Announcing Prometheus 2.0"](https://prometheus.io/blog/2017/11/08/announcing-prometheus-2-0/), November 2017
- Fabian Reinartz, "Writing a Time Series Database from Scratch" (2017) and talk ["Storing 16 Bytes at Scale"](https://www.slideshare.net/FabianReinartz/storing-16-bytes-at-scale-81282712)
- Percona, ["Prometheus 2 Times Series Storage Performance Analyses"](https://www.percona.com/blog/2018/09/20/prometheus-2-times-series-storage-performance-analyses/), September 2018
- Thanos, Grafana Mimir, VictoriaMetrics and M3 project documentation
- InfluxData, InfluxDB 3 / IOx architecture posts; ClickHouse documentation on column compression codecs; TimescaleDB documentation on hypertables, compression and continuous aggregates

*Note on verification: the Beringei figures (over 90% compression, 10 billion series, 18 million queries per minute, ~65 µs p95 reads), the Prometheus storage details (two-hour blocks, 128 MB WAL segments, 512 MB chunk segments, compaction limits, 15-day default retention, 1-2 bytes per sample, capacity formula, 80-85% guidance), the Prometheus 2.0 CPU and disk improvements, and Percona's ~3 bytes per sample were read from the linked pages today. The Gorilla paper's 1.37 bytes per point and exact bit encodings, the ~120 samples per chunk, the Thanos/Mimir/VictoriaMetrics/M3 architectures, InfluxDB 3, ClickHouse codecs and TimescaleDB come from papers and documentation as I know them and weren't re-fetched. The cardinality and sample-rate examples are illustrative arithmetic.*
