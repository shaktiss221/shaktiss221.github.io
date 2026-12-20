---
title: "Case study: TAO, the cache that serves Facebook's social graph"
date: 2026-12-20
summary: How Facebook replaced a lookaside memcache-over-MySQL design with TAO, a graph-aware, read-optimised data store serving over a billion reads per second, based on the 2013 USENIX ATC paper and later work. Covers why key-value caching fits graph data badly, the objects-and-associations data model, the API and workload (99.8% reads), MySQL sharding, caching association lists, counts and empty results, the leader and follower cache tiers, master and replica regions, eventual consistency with read-after-write inside a tier, inverse edges and repair jobs, hot spots and failure handling, RAMP-TAO's opt-in atomic reads, and lessons for designing caches around your data model.
tags: case study, caching, databases
daily: true
---

Almost everything you see on Facebook is a small graph query: who your friends are, which of them liked this post, how many comments it has, the ten newest ones, whether you've already checked in here. Through the 2000s Facebook answered those queries from MySQL with memcache in front, and its 2013 memcache paper describes how far that design was pushed. But the social graph has a shape that a plain key-value cache handles awkwardly, and keeping it consistent was spread across thousands of web servers that didn't talk to each other. **TAO** ("The Associations and Objects") replaced that layer: a geographically distributed, graph-aware cache over sharded MySQL, which the 2013 USENIX ATC paper describes serving **over a billion reads and millions of writes per second**. It's a good case study because it shows what you gain when a cache understands your data model, and which consistency guarantees you can give up to get there.

## 1. The problem with memcache over MySQL for a graph

Before TAO, web servers read social graph data from MySQL and cached it in memcache using the **lookaside** pattern: check the cache, on a miss read the database and fill the cache, and on a write update the database and delete the cache key. The TAO paper lists three problems with that approach for graph data.

**Edge lists are a poor fit for key-value caching.** A list such as "everyone who liked this post" is naturally cached as one value. Reading the ten newest likes means fetching the whole list, and adding one like means invalidating and reloading the whole list. For popular objects with large lists, that's a lot of wasted work.

**Control logic lived in clients.** Every web server ran its own logic for filling and invalidating the cache. Thousands of uncoordinated clients make failure handling harder and **thundering herds** (many clients missing the same key and all querying the database at once) harder to prevent. Memcache needed mechanisms such as leases to cope (the caching readings cover them).

**Read-after-write consistency across regions was expensive.** With replicas of MySQL in several regions and caches in each, ensuring that a user sees their own write, even when their next request goes to a different region's replica, needed extra machinery.

TAO's answer was to move the logic **into the cache**, give the cache an API shaped like the data, and accept eventual consistency for most reads in exchange for efficiency.

## 2. The data model: objects and associations

TAO models the social graph with two primitives.

**Objects** are typed nodes: users, posts, comments, photos, check-ins, places. Each has a 64-bit ID that is unique across all types, an object type (`otype`), and a set of key-value fields.

**Associations** are typed, directed edges between objects, identified by `(id1, atype, id2)`, such as `(alice, LIKES, post_123)`. Each carries a 32-bit `time` field and optional key-value data. At most one association of a given type exists between two objects.

Two features make it a good fit for social data:

- **Inverse associations.** An association type can declare an inverse. `LIKES` from user to post can be paired with `LIKED_BY` from post to user, and TAO writes both directions when you add one. That supports queries from either side.
- **Time-ordered association lists.** All associations with the same `id1` and `atype` form a list sorted by `time`, newest first. "The 50 most recent comments on this post" or "the friends who recently checked in here" are list range queries, which is the dominant access pattern in a feed.

What the model leaves out is just as deliberate: no joins, no general queries, no secondary indexes, and no compare-and-set on objects. Anything richer is built by applications on top of these primitives.

## 3. The API and the workload

The API is small:

- Objects: `obj_add`, `obj_get`, `obj_update`, `obj_delete`.
- Association writes: `assoc_add`, `assoc_delete`, `assoc_change_type`.
- Association reads: `assoc_get` (do these specific edges exist?), `assoc_count` (how many edges of this type?), `assoc_range` (positions *i* to *j* in the time-ordered list) and `assoc_time_range` (edges within a time window). Range limits are capped per association type, typically at 6,000.

The paper's analysis of a sample of 6.5 million requests over 40 days shows why TAO is read-optimised:

- **99.8% of requests are reads**, 0.2% writes.
- Reads break down as `assoc_range` 40.9%, `obj_get` 28.9%, `assoc_get` 15.7%, `assoc_count` 11.7% and `assoc_time_range` 2.8%.
- Only **19.6%** of `assoc_get` calls found the association, and **45%** of `assoc_count` calls returned zero. Most "does this edge exist?" questions have the answer "no".
- **39.5%** of associations carry no data at all; the average association payload is under 100 bytes and the average object payload under 700 bytes.

Those numbers drive the design: make list ranges and counts cheap, cache **negative** answers as well as positive ones, and optimise for many small items.

## 4. Storage: sharded MySQL

MySQL remains the durable store. Data is divided into many **shards**, each a logical database, and shards are mapped onto database servers.

- Every **object ID embeds its shard ID**, so finding an object's shard needs no lookup.
- An association is stored on the shard of its **`id1`**, so an object's outgoing edge lists live with the object, and a list range is a query against one shard.
- Inverse associations live on the other object's shard, so writing an edge and its inverse can touch **two shards**. TAO doesn't make those two writes atomic, a choice that comes back in section 8.

The sharding idea, embedding the shard in the ID, is the same one Instagram used in its ID scheme (see the unique IDs reading).

## 5. What TAO caches

TAO's cache servers understand the data model, so they can cache at the right granularity:

- **Objects**, keyed by ID.
- **Association lists**, stored as a contiguous prefix of the time-ordered list. Because feed queries ask for the newest items, caching the head of the list serves most `assoc_range` calls, and a new edge can be **inserted into the cached list** rather than invalidating it.
- **Association counts**, cached separately, so "how many likes?" doesn't need the list.
- **Negative results**: an `assoc_get` that found nothing is cached as "doesn't exist", which matters when 80% of such calls find nothing.

Caches use LRU eviction. Compare this with the memcache design, where a list was one opaque value and any change to it meant deleting and refetching the whole thing.

## 6. Leaders and followers

<!--diagram:tao-architecture-1220-->

Within a region, TAO's cache servers are organised in **tiers**, each holding a complete set of shards. A single large tier would have problems: many servers means many all-to-all connections from web servers, and hot shards would overload single servers. So TAO uses two levels.

- **Followers.** Clients talk only to follower tiers. There can be several follower tiers per region (for example, one per cluster of web servers). Followers serve reads from cache.
- **Leaders.** Each shard has **one leader** in the region's leader tier. On a cache miss, followers ask the leader; writes also go through the leader. **Only the leader reads from and writes to MySQL** for its shards.

This split gives several benefits at once:

- **Read capacity scales** by adding follower tiers, without adding load on the database, because misses are funnelled through one leader per shard.
- **Thundering herds** are handled in one place: a leader can coalesce concurrent misses for the same item instead of every client hitting MySQL.
- **Write ordering** per shard is managed by the leader, which applies writes to MySQL and then sends **invalidation and refill messages** asynchronously to followers so they update their copies.

**Consistency within a tier.** The follower that handled a write updates its own cache synchronously with the leader's response, so a client that keeps talking to the same follower tier sees its own writes. The paper states read-after-write consistency within a single tier under normal operation. Other follower tiers see the change when the leader's asynchronous invalidation or refill arrives. **Version numbers** on cached items let followers discard messages that arrive out of order.

## 7. Multiple regions

Each region holds a **complete copy** of the social graph, so reads are served locally. One region holds the **master** MySQL database for each shard; other regions have **replicas** fed by MySQL replication.

- **Reads** are always served in the local region, by the local follower and leader tiers and the local MySQL replica.
- **Writes** in a replica region are forwarded by the local leader to the **master region's leader**, which writes to the master database. The local cache is updated when the write returns, and the change reaches the local MySQL replica through replication.
- Replication lag was **under 1 second 85% of the time**, under 3 seconds 99% of the time, and under 10 seconds 99.8% of the time.
- Write latency reflects the geography: about **12.1 ms** median in the master's region versus **74.4 ms** from a region 58.1 ms away, which is the price of a single master per shard.
- Reads that need the latest data can be marked **critical** and proxied to the master region.

This is the same single-leader replication trade-off covered in the replication reading: local reads are fast and possibly stale, and writes pay a round trip to the leader.

## 8. Consistency: eventual by default, and the gaps

TAO's default is **eventual consistency**, plus the read-after-write guarantee within a tier. The paper is upfront about where weaker behaviour shows up:

- **Cross-tier and cross-region staleness**, bounded in practice by the replication lag above.
- **Rare races** in replica regions where a value can briefly appear to go backwards.
- **Failover** to a backup follower tier can violate read-after-write for affected clients.
- **Inverse edges aren't atomic.** If writing `LIKES` succeeds and writing `LIKED_BY` on another shard fails, a "hanging" edge remains until a background job repairs it.

For most social features that's acceptable: a like count lagging by a second, or a comment appearing on one device slightly before another, harms nobody. For features that need more, applications use critical reads or other systems.

### RAMP-TAO: opt-in atomic reads

In 2021 Meta described **RAMP-TAO** (VLDB 2021), which adds transactional read guarantees on top of TAO for applications that opt in. TAO had gained the ability to write several items atomically, but a reader could still see a **fractured read**: some of a transaction's writes but not others, because they're cached and replicated independently. RAMP-TAO, based on the RAMP (Read Atomic Multi-Partition) protocols, lets readers detect and fix fractured reads for recently written transactional data. Meta reports about **0.42% memory overhead**, over **99.9%** of reads still completing in one round trip to the local cache, and tail latency comparable to ordinary TAO reads. The design principle is worth noting: strong guarantees are **opt-in** and paid for only by the applications that need them.

## 9. Hot spots and failures

Social graphs have extreme skew: a celebrity's post can get millions of likes in minutes.

- **Shard cloning** spreads reads for a hot shard across several follower servers.
- **Small client-side caches** on web servers absorb repeated reads of the hottest items.
- Caching **counts** and **list prefixes** means even a giant list's hot queries don't touch the whole list.

For failures, TAO uses aggressive timeouts and marks hosts down after repeated timeouts, probing them for recovery:

- If a **leader** fails, followers send writes to a random leader in the same tier, which handles them and queues recovery work.
- If a follower can't reach a leader, it can read **directly from the database**.
- If a **master database** fails, a replica is promoted.

The paper reports a failed-query fraction of **4.9 × 10⁻⁶** over 90 days, with a **96.4% overall read hit rate**, median latency of about 1 ms for cache hits and 5 to 8 ms for misses.

## 10. How it compares

- **Versus plain memcache**: TAO caches at the granularity of the data model (list prefixes, counts, negative results), updates cached lists in place, and centralises miss handling and invalidation in leaders rather than in every client.
- **Versus a graph database**: TAO doesn't do multi-hop traversals or graph algorithms. It does single-hop lookups extremely fast, at enormous scale, because that's what serving pages requires. Complex graph analysis happens offline in other systems.
- **Versus a strongly consistent store**: TAO gives up linearizability and cross-shard atomicity by default for read throughput and availability, then adds targeted mechanisms (critical reads, RAMP-TAO) where needed.

## 11. Lessons for your own systems

You probably don't need TAO, but its design ideas apply at much smaller scale.

- **Shape the cache around the data model.** If your hot reads are "newest N items in a list" or "count of X", cache list heads and counts as first-class items and update them on write, rather than caching opaque blobs and invalidating them.
- **Cache negative answers.** When most existence checks return "no", caching misses saves more load than caching hits. Use a TTL or explicit invalidation so a later "yes" isn't hidden.
- **Centralise miss handling.** Routing misses for a key through one owner (a leader, a lease holder, a request coalescer) prevents thundering herds better than asking every client to behave.
- **Separate read scaling from write ownership.** Many read replicas or cache tiers, one owner per shard for writes and database access. It's the same pattern as the OpenAI Postgres case study: scale reads out, protect the one place writes go.
- **Choose consistency per use case.** Eventual consistency with read-your-writes where users would notice, and stronger reads only for the features that need them, is cheaper than strong consistency everywhere.
- **Plan for non-atomic multi-shard writes.** If a write touches two shards without a transaction, have a repair job that finds and fixes partial results, as TAO does for hanging inverse edges (the sagas reading covers the general pattern).
- **Measure the workload first.** TAO's design follows directly from its numbers: 99.8% reads, mostly list ranges, small items, most existence checks false. Your numbers will suggest different choices.

## Key takeaways

- TAO replaced lookaside memcache over MySQL for Facebook's social graph because key-value caching handled edge lists poorly, client-side cache logic multiplied failure modes and thundering herds, and cross-region read-after-write was expensive.
- The data model is typed objects and typed, time-ordered associations `(id1, atype, id2)` with optional inverses. The API is small: object CRUD plus association add, delete, get, count, range and time-range.
- The workload is 99.8% reads, dominated by list ranges and object gets; most `assoc_get` calls find nothing and many counts are zero, so caching list prefixes, counts and negative results pays off.
- MySQL shards are durable storage; object IDs embed their shard, and associations live on their `id1`'s shard.
- Follower tiers serve reads, one leader per shard handles misses, writes and all database access, and leaders send asynchronous invalidations and refills. Read-after-write holds within a tier.
- Each region has a full copy; replica regions forward writes to the master region (12.1 ms versus 74.4 ms median write latency in the paper) and replication lag was under a second 85% of the time.
- Consistency is eventual by default; inverse edges are repaired asynchronously; RAMP-TAO (2021) adds opt-in atomic reads with about 0.42% memory overhead.
- The 2013 paper reports over a billion reads per second, a 96.4% hit rate, about 1 ms median hit latency and a failed-query fraction of 4.9 × 10⁻⁶.

## Discussion questions

1. Which hot read paths in your product are really "newest N items" or "count of items" queries? How are they cached today, and what happens to the cache when one item is added?
2. TAO caches the fact that an edge doesn't exist. Where would caching negative results help your systems, and how would you avoid serving a stale "no" after something is created?
3. Why does TAO route misses through one leader per shard instead of letting followers query MySQL directly? What would break, and what would get better, if followers did?
4. A user likes a post from a replica region, then immediately reloads the page and their request lands on a different follower tier. What might they see, and how would you guarantee they see their own like?
5. If you had to add a feature requiring that two related edges appear together or not at all, would you use something like RAMP-TAO, a single-shard data model, or a repair job? What are the costs of each?

## Sources

- Nathan Bronson et al., "TAO: Facebook's Distributed Data Store for the Social Graph", USENIX ATC 2013 (data model, API, architecture, consistency, workload and performance figures). https://www.usenix.org/conference/atc13/technical-sessions/presentation/bronson
- Audrey Cheng et al., "RAMP-TAO: Layering Atomic Transactions on Facebook's Online TAO Data Store", VLDB 2021, and Meta Engineering summary, August 2021. https://engineering.fb.com/2021/08/18/core-infra/ramp-tao/
- Rajesh Nishtala et al., "Scaling Memcache at Facebook", NSDI 2013.
- Peter Bailis et al., "Scalable Atomic Visibility with RAMP Transactions", SIGMOD 2014.
- Earlier readings on this site: replication and failover, unique ID generation, sagas, OpenAI's Postgres case study, cache eviction, HTTP and CDN caching.

*Verification note: the TAO data model, API limits, architecture, consistency guarantees, failure handling and all workload, latency, hit-rate, lag and hardware figures were checked against the 2013 paper today, and the RAMP-TAO overhead figures against Meta's summary. The description of RAMP protocols and the comparisons in sections 10 and 11 are my synthesis, not claims from the papers.*
