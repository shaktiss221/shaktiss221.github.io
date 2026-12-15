---
title: "Case study: one Postgres primary behind ChatGPT"
date: 2026-12-15
summary: How OpenAI runs PostgreSQL for about 800 million ChatGPT users with a single unsharded primary and nearly 50 read replicas, based on its January 2026 engineering post. Covers why one primary can go so far for read-heavy workloads, where it hurts (write spikes, MVCC bloat, WAL fan-out, connection limits, expensive ORM queries, cache-miss and retry storms), the mitigations (moving shardable writes to sharded stores, PgBouncer, cache leases, layered rate limits and blockable query digests, priority tiers, five-second schema change timeouts, rate-limited backfills), the ImageGen launch SEV-0, cascading replication, and what to copy for your own systems.
tags: case study, databases
daily: true
---

The usual story about scaling a relational database ends with sharding: the single primary runs out of headroom, the team splits data across many databases, and a routing layer appears (the Figma reading from November is a good example). OpenAI's January 2026 engineering post, "Scaling PostgreSQL to power 800 million ChatGPT users", tells a different story. Its core PostgreSQL deployment still has **one primary** taking every write, with **nearly 50 read replicas** spread across regions, serving millions of queries per second at low double-digit millisecond p99 latency and five nines of availability. Load grew more than tenfold in a year. They didn't get there by finding a magic setting. They got there through a long list of disciplined, mostly unglamorous decisions about what is allowed to touch the primary, how fast load may grow, and what happens when something upstream fails. That list is the interesting part, because nearly all of it applies to systems far smaller than ChatGPT.

## 1. The setup

From the post, the architecture is:

- A single **Azure Database for PostgreSQL flexible server** primary, unsharded, handling all writes. It runs in high-availability mode with a **hot standby** ready for failover.
- **Nearly 50 read replicas** across multiple regions, with several per region so that losing one replica doesn't cause a regional outage.
- **PgBouncer** connection poolers, deployed as Kubernetes pods per replica, with poolers, clients and replicas co-located in the same region.
- Caching in front of the database, and newer, write-heavy workloads in **sharded systems such as Azure Cosmos DB** rather than in PostgreSQL.

<!--diagram:openai-postgres-1215-->

The reported outcomes: low double-digit millisecond p99 client-side latency, five-nines availability, near-zero replication lag across the replicas, and only **one SEV-0** (the most severe incident level) involving PostgreSQL in the previous twelve months.

## 2. Why one primary can go so far

It's worth being clear about why this works at all, because it isn't a general claim that sharding is never needed.

**The workload is read-heavy.** Most requests read user, conversation and configuration data far more often than they change it. Reads scale horizontally with replicas; only writes are bound to the primary. If your read-to-write ratio is high, a single primary is limited by **write** throughput, which is usually much lower than total query volume.

**Machines are big.** A modern cloud database instance has many cores, a lot of memory and fast storage. A single Postgres primary on such hardware can sustain a large write rate, provided each write is cheap and nothing pathological happens.

**Sharding has real costs.** Cross-shard queries, transactions and schema changes become hard; every query needs a shard key; operational tooling multiplies. The post says sharding PostgreSQL is **not a near-term priority**. Instead of sharding the existing database, OpenAI shards **new** workloads in a system built for it and keeps the remaining Postgres workload small enough for one primary.

That last point is the strategic insight: you don't have to choose between "shard everything" and "shard nothing". You can **stop the growth** of the single-primary database and send new write-heavy data elsewhere.

## 3. Where a single primary hurts

The post lists the pressure points plainly. They're the same ones any large Postgres deployment hits.

### Write pressure

A single primary can't scale writes horizontally. Write spikes, from a feature launch or from a cache failure that turns into a burst of writes, hit it directly. The ImageGen incident (section 9) was exactly this.

### MVCC costs

PostgreSQL implements multi-version concurrency control by writing a **new version of a row on every update**, leaving the old version for concurrent readers until vacuum removes it. The post calls out the consequences: write amplification (a small change rewrites the whole row and touches indexes), read amplification (scans step over dead versions), **table and index bloat**, and the complexity of tuning **autovacuum** so it keeps up. Update-heavy tables are the worst case. This is one reason write-heavy workloads were the first candidates to move out.

### WAL fan-out

Every replica streams the write-ahead log (WAL) from the primary. With nearly 50 replicas, the primary sends its WAL nearly 50 times, which costs network bandwidth and CPU on the primary and can increase replica lag as the replica count grows. This sets a practical ceiling on how many replicas the primary can feed directly.

### Expensive queries

The post mentions a query that **joined 12 tables** and caused past high-severity incidents. Queries generated by ORMs are a frequent source of such surprises: innocent-looking application code that produces large joins or unbounded scans. On a shared primary, one bad query can consume the resources everyone else needs.

### Storms

Several failure modes share a shape: something upstream fails and turns into a flood of database work.

- **Cache-miss storms**: a cache's hit rate drops suddenly and every miss becomes a database read.
- **Connection storms**: many clients reconnect at once and exhaust the connection limit (5,000 per instance on Azure's service, per the post).
- **Retry storms**: clients retry failed requests too quickly, amplifying load in a feedback loop.

And **noisy neighbours**: with many products sharing one database, an inefficient query from one product degrades all the others.

## 4. Keeping writes small

The primary's capacity is the scarcest resource, so most of the strategy is about protecting it.

**Move shardable, write-heavy workloads out.** OpenAI migrated workloads that shard naturally (for example, data keyed by a single user or entity with few cross-entity queries) to sharded systems such as Cosmos DB. New tables are no longer added to the PostgreSQL deployment, and **new workloads default to sharded systems**. That's an organisational rule as much as a technical one: it stops the primary's write load from growing with every new feature.

**Remove unnecessary writes.** They fixed application bugs that caused redundant writes, and introduced **lazy writes** to smooth spikes, deferring and batching writes that don't need to happen synchronously.

**Rate-limit backfills.** Data backfills (populating a new column, migrating data between tables) are strictly rate-limited, even if that means a backfill takes **more than a week**. The online schema migrations reading makes the same argument: a backfill that finishes in an hour by saturating the primary is worse than one that finishes in a week without anyone noticing.

The general lesson: on a single-primary system, **write capacity is a budget**, and every team that writes to the database is spending from it. Treat new write paths like new infrastructure, with review.

## 5. Reads: replicas, routing and query hygiene

With writes contained, reads scale out across replicas.

**Replica placement.** Replicas run in multiple regions close to users and services, with more than one per region so that one replica failing doesn't take a region down. Client, pooler and replica are co-located in the same region to keep latency low.

**Routing.** Reads go to replicas wherever possible; only reads that must see the latest write go to the primary. That requires the application to know which queries can tolerate slight staleness. The replication and failover reading covers read-your-writes techniques for the cases that can't.

**Query hygiene.** The post describes avoiding complex multi-table joins and, where needed, **moving join logic into the application**, where it can be cached, batched or broken up. It also mentions timeouts such as `idle_in_transaction_session_timeout`, which kills sessions that open a transaction and then sit idle. Such sessions hold locks and stop vacuum from cleaning up dead rows, so they slowly harm the whole database. Statement timeouts are the companion setting: no query should be able to run for minutes on a shared production database by accident.

**Watch the ORM.** Since ORM-generated SQL is a common source of expensive queries, review what the ORM actually sends for hot paths, especially joins, eager loading and pagination. The query optimizers and indexing readings cover how to read `EXPLAIN` output for these cases.

## 6. Connections: PgBouncer

Each PostgreSQL connection is a separate backend process with its own memory, and a managed instance has a hard connection limit, 5,000 in this case. Thousands of application pods each holding a pool of connections would blow through that.

OpenAI runs **PgBouncer** in front of each replica, in **transaction or statement pooling mode**, so many client connections share a small number of server connections; a server connection is only held for the duration of a transaction (or a single statement). In their benchmarks, average connection time fell from **50 ms to 5 ms**, because clients connect to a nearby pooler instead of doing a full Postgres connection setup each time.

The connection pooling reading covers the trade-offs in detail. Transaction pooling breaks session-level features (session variables, advisory locks held across transactions, `LISTEN/NOTIFY`, and historically prepared statements), so applications have to be written with that in mind. In exchange, connection storms hit PgBouncer, which is cheap to scale, rather than Postgres.

## 7. Cache-miss storms and leases

A cache in front of a database is a load multiplier in reverse: at a 99% hit rate the database sees 1% of reads; if the hit rate drops to 90% because a cache node fails or a popular key expires, the database suddenly sees **ten times** as many reads.

The specific danger is many clients missing on the **same** key at the same moment, the thundering herd or cache stampede. OpenAI's mitigation is a **locking/leasing** mechanism: when a key misses, only one reader gets the lease and queries PostgreSQL; other readers for that key wait for the result instead of all hitting the database. This is the same idea as the **leases** in Facebook's memcache paper and as request coalescing in CDNs (the HTTP caching reading covers request collapsing).

Leases fix the same-key herd. They don't fix a cache that loses most of its contents at once, which is why the post groups cache failures with other upstream failures that the database must survive through rate limiting (next section).

## 8. Rate limiting and blockable queries

The post describes rate limiting at **several layers**: in the application, in the connection pooler, in the proxy and at the query level. Two details stand out.

**Blockable query digests.** Through ORM support, the team can **block a specific query digest outright**: a normalised query shape, such as "the 12-table join from endpoint X". When one query pattern starts overwhelming the database, on-call engineers can switch it off without a deploy, sacrificing one feature to save the rest. It's the database equivalent of a kill switch from the progressive delivery reading, and very few teams have it.

**Retry discipline.** Retry intervals must not be too short. A retry storm is the classic way a brief overload becomes a long outage, because clients keep load high exactly when the database needs it to drop. Exponential backoff with jitter and retry budgets, from the resilience patterns reading, are what stop that loop.

## 9. Workload isolation

To contain noisy neighbours, OpenAI separates **high-priority and low-priority** workloads onto **separate instances**, and applies the same split across products. A runaway analytics query or a batch job then degrades its own tier, not the requests users are waiting on.

This is the bulkhead pattern (see the resilience and cell-based architecture readings) applied to database replicas. It costs some efficiency, since capacity can't be shared freely, but it turns "the database is slow for everyone" into "this one feature is slow".

## 10. Schema changes under a strict budget

Schema changes on a busy single primary are dangerous because some `ALTER TABLE` operations take locks that block all reads and writes on a table, and a lock waiting in the queue blocks everything behind it (the online schema migrations reading explains the lock queue). OpenAI's rules, from the post:

- Only **lightweight schema changes** are allowed: ones that don't rewrite the table.
- Every schema change runs with a strict **5-second timeout**. If it can't get its lock and finish quickly, it fails and is retried later rather than queueing and blocking traffic.
- Creating and dropping indexes is allowed only **concurrently** (`CREATE INDEX CONCURRENTLY`, `DROP INDEX CONCURRENTLY`).
- Backfills are rate-limited, even if that stretches them past a week.

These rules make schema changes boring, which is the goal. A five-second ceiling is short enough that the worst case is a brief blip, not an outage.

## 11. The one SEV-0: the ImageGen launch

In the twelve months before the post, there was a single SEV-0 related to PostgreSQL. It happened during the viral launch of ChatGPT's image generation, when **more than 100 million users signed up within a week** and **write traffic rose more than tenfold**.

That incident is the clearest illustration of the single-primary trade-off. Reads were fine, because they scale out. Writes, especially sign-ups and everything that comes with creating accounts, couldn't be spread out, and a tenfold jump hit the one place that can't be scaled horizontally in minutes. Many of the mitigations in this case study (moving write-heavy workloads out, lazy writes, rate limits, isolation) reduce how much a launch like that can concentrate on the primary.

The post also notes that several earlier incidents were caused by PostgreSQL overload **triggered upstream**: cache failures, expensive joins, write storms. The database is often where an incident shows up, not where it starts.

## 12. What's next: more replicas, not shards

The near-term plans are incremental:

- Keep migrating the remaining hard-to-shard, write-heavy workloads off the primary.
- Roll out **cascading replication**, being tested with Azure, where some replicas receive WAL from the primary and relay it to others. The primary then streams WAL to a few relays instead of to every replica, which the post says could allow **more than 100 replicas**. The cost is slightly higher lag on the downstream replicas and an extra layer to monitor and fail over.
- Explore sharded PostgreSQL or other distributed systems over the longer term, but not as an immediate priority.

## 13. What to copy

Most teams will never run 50 replicas, but the practices transfer directly:

- **Treat primary write capacity as a budget.** Review new write paths, and default new write-heavy features to a store that scales writes horizontally.
- **Stop the growth before you need to shard.** You don't have to shard the existing database if you stop adding to it.
- **Keep every query cheap and bounded.** Statement and idle-in-transaction timeouts, review of ORM-generated SQL, no surprise 12-table joins on hot paths.
- **Pool connections** with PgBouncer or similar, close to the database and in the same region as clients.
- **Protect the database from upstream failures**: cache leases for herds, rate limits at several layers, backoff and retry budgets, and a way to block a single query shape without deploying.
- **Isolate workloads** by priority, so batch and analytics can't hurt interactive traffic.
- **Make schema changes boring** with short lock timeouts, concurrent index builds and slow, throttled backfills.
- **Plan for launches.** Viral growth is a write problem as much as a read problem. Load-test write paths at 10x.

And one more, about reading case studies in general: OpenAI's post is upfront that this design depends on its workload being read-heavy and on moving write-heavy data elsewhere. If your workload is write-heavy and can't be split, the Figma-style sharding path in the earlier reading is the more relevant story.

## Key takeaways

- OpenAI runs ChatGPT's core PostgreSQL on one unsharded Azure primary with a hot standby and nearly 50 read replicas across regions, at millions of QPS, low double-digit millisecond p99 and five nines (January 2026).
- It works because the workload is read-heavy and because OpenAI stopped the primary's write growth: shardable, write-heavy workloads moved to sharded systems like Cosmos DB, and new tables and workloads go there by default.
- The pain points are generic: write spikes, MVCC bloat and autovacuum, WAL fan-out to many replicas, a 5,000-connection limit, expensive ORM-generated joins, and cache-miss, connection and retry storms.
- Mitigations: PgBouncer in transaction/statement mode (connection time 50 ms to 5 ms), cache leases so one reader per missed key hits the database, rate limits at four layers, blockable query digests, priority-tier isolation, timeouts, and lazy writes.
- Schema changes are limited to lightweight ones with a 5-second timeout and concurrent index builds; backfills are throttled even if they take over a week.
- The only SEV-0 in a year came from a tenfold write surge when 100 million users signed up in a week for ImageGen: writes are the single primary's weak point.
- Next is cascading replication to pass 100 replicas; sharding Postgres is not a near-term priority.

## Discussion questions

1. What is your main database's read-to-write ratio, and what share of its writes come from workloads that could be sharded by user or tenant? Would a "no new tables here" rule be realistic for your team?
2. If your cache's hit rate dropped from 99% to 90% for five minutes, how many extra queries per second would your database see? What would stop that from becoming an outage?
3. Could your on-call engineers block one specific query shape in production right now, without a deploy? What would you need to build to make that possible?
4. OpenAI allows schema changes a 5-second lock timeout and lets backfills take a week. What are your equivalent rules, and what has gone wrong when they weren't followed?
5. Imagine your product goes viral and sign-ups rise 10x in a week. Which write paths would hit your primary hardest, and which could you defer, batch or move?

## Sources

- Bohan Zhang, "Scaling PostgreSQL to power 800 million ChatGPT users", OpenAI engineering blog, 22 January 2026. https://openai.com/index/scaling-postgresql/
- PostgreSQL documentation: MVCC and routine vacuuming, streaming and cascading replication, `idle_in_transaction_session_timeout` and `statement_timeout`, `CREATE INDEX CONCURRENTLY`.
- PgBouncer documentation: pooling modes and their feature limitations.
- Rajesh Nishtala et al., "Scaling Memcache at Facebook", NSDI 2013 (leases against thundering herds).
- Marc Brooker, "Exponential Backoff And Jitter", AWS Architecture Blog, 2015.
- Microsoft Azure documentation, Azure Database for PostgreSQL flexible server (high availability, read replicas, connection limits) and Azure Cosmos DB partitioning.
- Earlier readings on this site: Figma's Postgres sharding, connection pooling, replication and failover, online schema migrations, resilience patterns, and HTTP and CDN caching.

*Verification note: all OpenAI-specific facts and figures (architecture, replica count, connection limit, PgBouncer result, rate-limiting layers, query digest blocking, isolation tiers, schema change rules, the ImageGen SEV-0, cascading replication plans and outcomes) were checked against OpenAI's post today. Explanations of MVCC, WAL fan-out, pooling modes, leases and retry behaviour are general background from the listed documentation and earlier readings, not claims about OpenAI's exact configuration.*
