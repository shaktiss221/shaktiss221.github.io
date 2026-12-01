---
title: "Cache eviction algorithms: from LRU to TinyLFU, S3-FIFO and SIEVE"
date: 2026-12-01
summary: How caches decide what to throw away, and why the answer changed in the last decade. Covers hit ratio and why small improvements matter, Bélády's optimal algorithm, recency vs frequency, FIFO, LRU and its costs, CLOCK and its use in Postgres and operating systems, LFU, 2Q, ARC and LIRS, scan resistance, Redis's sampled LRU and LFU, TinyLFU and Caffeine's W-TinyLFU with hill climbing, one-hit wonders and the S3-FIFO and SIEVE results from 2023-24, concurrency and lock-free hits, and how to evaluate a policy on your own traces.
tags: caching
daily: true
---

A cache is only as good as its decisions about what to keep. When it's full and a new object arrives, something has to go, and the rule for choosing it is the **eviction policy**. For decades the default answer was LRU (evict the least recently used item): it's simple, intuitive and good enough often enough that most libraries, operating systems and databases use it or something close to it. But LRU has well-known weaknesses. A single large scan can flush everything useful, and maintaining exact recency order means updating a shared data structure on every hit, which limits throughput on many cores. Researchers and practitioners have spent 30 years on better policies: CLOCK, 2Q, ARC, LIRS, TinyLFU. More recently, studies of thousands of production traces found something surprising: simple FIFO-based policies, with a small tweak to filter out objects that are requested only once, match or beat the sophisticated ones and are much faster. This piece walks through the main algorithms, what problem each solves, where they're used, and how to choose and evaluate one for your own cache.

## 1. What a policy is optimizing

The usual measure is the **hit ratio**: the fraction of requests served from the cache (or its complement, the **miss ratio**). Small differences matter more than they look. If a cache in front of a database has a 95% hit ratio, 5% of requests reach the database. Improving the hit ratio to 96% cuts the database load by 20%, from 5% to 4% of requests. For a CDN, a few points of hit ratio can mean a large difference in origin bandwidth and cost. This is why papers on eviction usually report the *reduction in miss ratio*, not the increase in hit ratio.

Other things matter too:

- **Throughput and latency of cache operations.** An algorithm that needs a global lock on every hit can't scale to dozens of cores.
- **Memory overhead per object.** Pointers, counters and metadata add up when you cache billions of small objects.
- **Robustness.** A policy that is excellent on one workload and terrible on another (a nightly batch scan, say) is risky in production.
- **Object sizes and costs.** In many caches objects differ in size, and misses differ in cost. Most classic algorithms ignore this; some caches (CDNs in particular) take size into account.

## 2. The optimal policy, and why we can't use it

In 1966, László Bélády described the optimal offline policy, often called **Bélády's MIN** or **OPT**: when you must evict, evict the object whose **next use is furthest in the future**. It's provably optimal for objects of equal size, but it requires knowing the future, so no real cache can implement it. It's still useful: running it over a recorded trace tells you the best possible hit ratio for a given cache size, so you know how much room for improvement is left.

Every practical policy is an attempt to *predict* the future from the past. The two main signals are:

- **Recency:** objects used recently are likely to be used again soon. This is the bet LRU makes.
- **Frequency:** objects used often are likely to be used again. This is the bet LFU makes.

Real workloads mix both, and they shift over time. Much of the history of eviction algorithms is about balancing these two signals cheaply.

## 3. FIFO and LRU

**FIFO** evicts the object that was inserted earliest, regardless of whether it's been used since. It's a simple queue: insert at the head, evict from the tail. Hits don't change anything, so a hit needs no writes to shared state. Its weakness is obvious: a hugely popular object gets evicted just because it's old.

**LRU** evicts the object that was *used* least recently. The textbook implementation is a hash map plus a doubly linked list: on a hit, move the object to the head of the list; on eviction, take the tail. Every operation is O(1).

LRU works well when recent access predicts future access, which is common. Its problems are:

- **Scans flush the cache.** A one-off pass over a large data set (a backup job, an analytics query, a crawler) touches many objects once. Each becomes "most recently used" and pushes out objects that are genuinely popular. After the scan, the cache is full of objects that will never be used again.
- **It ignores frequency.** An object used 1,000 times an hour ago ranks below one used once a second ago.
- **Every hit is a write.** Moving a node to the head of a shared list needs a lock or careful lock-free code. On a busy multi-core server, this lock becomes a bottleneck, even for a workload that's 99% reads.
- **Memory overhead.** Two pointers per object for the list, on top of the hash table.

### CLOCK: LRU without moving things

**CLOCK**, from the operating-systems literature of the late 1960s and 1970s, approximates LRU at much lower cost. Objects sit in a circular buffer, each with a **reference bit**. A hit just sets the bit; nothing moves. To evict, a "hand" sweeps around the circle: if the object's bit is set, clear it and move on (a "second chance"); if it's clear, evict that object.

CLOCK is used widely because hits are so cheap. **PostgreSQL's shared buffer cache uses a clock-sweep variant** in which each buffer has a small usage count (capped at 5) rather than a single bit; the sweep decrements counts until it finds a buffer at zero. Operating systems use CLOCK-like schemes for the page cache. Postgres also avoids the scan problem in a different way: large sequential scans, `VACUUM` and bulk writes use a small **ring buffer** of their own instead of churning the main shared buffer pool.

### Redis: approximate LRU by sampling

Redis takes a third approach. It doesn't keep a global LRU list at all. Each key stores a small timestamp of last access, and when Redis needs to evict under `maxmemory`, it **samples** a handful of keys (`maxmemory-samples`, default 5) and evicts the best candidate among them, keeping a small pool of good candidates between evictions. More samples get closer to true LRU at more CPU cost. Redis 4.0 added **LFU** policies (`allkeys-lfu`, `volatile-lfu`) that store a logarithmic access counter in the same field, with a decay so that old popularity fades. The Redis internals reading covers this in more detail.

## 4. LFU and the problem of history

**LFU** evicts the object with the fewest accesses. It captures popularity well for stable workloads and resists scans, because scanned objects only have one access. But plain LFU has two serious problems:

- **Stale popularity.** An object that was very popular yesterday keeps its high count and stays in the cache long after nobody wants it. Practical LFU needs **aging**: periodically halving counts, or decaying them over time.
- **New objects struggle.** A newly inserted object has a count of 1 and is the first candidate for eviction, even if it's about to become very popular.
- **Cost.** Exact LFU needs a priority structure ordered by count, which is more expensive than a list, and counters for every object.

The algorithms in the next section, and TinyLFU after them, are ways to get the benefits of frequency without these drawbacks.

## 5. Adaptive and scan-resistant policies: 2Q, ARC, LIRS

**2Q** (Johnson and Shasha, VLDB 1994) splits the cache into two parts. New objects go into a small FIFO queue (**A1in**). If an object is accessed again after it's evicted from that queue, which the algorithm detects using a **ghost** list of recently evicted keys (**A1out**, keys only, no data), it's promoted into the main LRU queue (**Am**). Objects touched only once never reach the main queue, so a scan can only pollute the small probationary area. The idea of a small probationary queue plus a ghost list of keys recurs in almost every modern design.

**ARC**, the Adaptive Replacement Cache (Megiddo and Modha, IBM, FAST 2003), keeps two LRU lists: **T1** for objects seen once recently and **T2** for objects seen at least twice. It also keeps ghost lists **B1** and **B2** of keys recently evicted from each. The key idea is self-tuning: a hit in B1 means "we evicted a recency object too early", so ARC grows T1's share; a hit in B2 means frequency objects deserve more room, so it grows T2. This lets ARC adapt between recency-heavy and frequency-heavy workloads without manual tuning. ARC was patented by IBM, which limited its adoption in some open-source projects (PostgreSQL briefly used it in 2004-2005 and replaced it with clock-sweep partly for that reason). ZFS uses a variant of ARC for its cache, which is where many engineers first meet it.

**LIRS** (Jiang and Zhang, SIGMETRICS 2002) uses **reuse distance**, the number of other distinct objects accessed between two accesses to the same object, rather than plain recency. Objects with short reuse distance are "LIR" (hot) and stay; objects with long reuse distance are "HIR" and are evicted first. LIRS is very scan-resistant and performs well on many traces, but it's complex to implement correctly. Variants are used in some databases and in the MySQL/MariaDB and Infinispan ecosystems.

The cost of these policies is complexity and, in ARC's and LIRS's case, extra metadata for ghost entries. The Caffeine project notes that ARC needs space to track as many evicted keys as it caches, and LIRS can need up to three times as much.

## 6. TinyLFU and Caffeine's W-TinyLFU

**TinyLFU** (Einziger, Friedman and Manes, published in ACM Transactions on Storage in 2017) reframes the problem. Instead of an eviction policy, it's an **admission policy**: when the cache is full and a new object arrives, should it be admitted at all, at the cost of evicting the current victim? TinyLFU answers by comparing their **estimated frequencies**. If the newcomer is less popular than the victim, it isn't admitted, and the cache stays as it is.

Estimating the frequency of every key ever seen would be expensive, so TinyLFU uses a **Count-Min Sketch** (covered in the probabilistic data structures reading): a small array of counters indexed by several hash functions. Caffeine's implementation uses **4-bit counters**, costing about **8 bytes per cache entry**, and periodically **halves all counters** so that popularity decays over time. That gives frequency information for many more keys than the cache holds (including recently evicted ones), at a tiny fraction of the memory a ghost list would need.

Pure TinyLFU has a weakness: a brand-new object with a burst of accesses has a low historical count and may never get admitted. **W-TinyLFU** ("windowed" TinyLFU), the policy in the Java library **Caffeine** by Ben Manes, adds a small **admission window**: a little LRU area where every new object goes first. Objects evicted from the window compete with the main area's victim through the TinyLFU filter, and the main area is a **segmented LRU** with a probationary and a protected segment.

The right window size depends on the workload: recency-heavy workloads want a bigger window, frequency-heavy ones a smaller one. Caffeine **adapts it with hill climbing**: it samples the hit rate, changes the window size a step, keeps going if the hit rate improves, reverses if it gets worse, and shrinks the step size over time, restarting when the hit rate changes sharply. In a test that alternated a recency-skewed and a frequency-skewed trace, Ben Manes reported that adaptive W-TinyLFU achieved a 39.6% hit rate, against 40.3% for the optimal policy, while ARC, LIRS and a fixed-window W-TinyLFU were all at 20% or below.

Caffeine is the default local cache in much of the Java ecosystem (Spring, for example, supports it directly), and the design has been ported to Go (Ristretto, Otter), Rust (Moka) and other languages.

## 7. One-hit wonders and the return of FIFO

Recent work by Juncheng Yang, Rashmi Vinayak and colleagues at Carnegie Mellon (with collaborators including Yazhuo Zhang and Ymir Vigfusson at Emory) studied a very large collection of production traces: for the S3-FIFO paper, **6,594 traces from 14 datasets**, covering 856 billion requests collected between 2007 and 2023, including traces from Twitter, Meta, Wikimedia, Tencent, Alibaba, CDNs and block storage.

Their key observation is about **one-hit wonders**: objects requested only once. Across whole traces, the median fraction of objects requested only once was 26%. But a cache never sees a whole trace at once; it sees a window. In shorter sequences of the traces, containing 10% of the objects, the median one-hit-wonder ratio rose to **72%**. In other words, most objects that enter a cache will not be requested again before they would be evicted anyway. LRU and FIFO admit them all into the main cache, where they push out useful data.

### S3-FIFO

**S3-FIFO** ("Simple, Scalable, Static FIFO", SOSP 2023) is built around filtering them out quickly:

- A **small FIFO queue S** holds **10%** of the cache space. All new objects go here.
- A **main FIFO queue M** holds the other **90%**.
- A **ghost FIFO queue G** stores only keys (no data) for objects recently evicted from S. It tracks as many keys as M holds objects.
- Each object has a small **frequency counter** (2 bits, capped at 3). A hit just increments it. **Nothing moves on a hit.**

When an object reaches the tail of S, if it was accessed while in S it moves into M; otherwise it's evicted and its key goes to G. On a miss for a key that's in G, the object is inserted directly into M, since it has proven it gets reused. M uses **FIFO with reinsertion**: when the tail object has a nonzero counter, it's moved back to the head and its counter decremented; otherwise it's evicted.

<!--diagram:s3fifo-queues-1201-->

The results reported in the paper and the authors' summary:

- Compared with plain FIFO, S3-FIFO reduced the miss ratio by more than **32% at the 90th percentile** of traces, with a **mean reduction of 14%**. It had the lowest miss ratio of the 13 algorithms compared on **10 of the 14 datasets**, with TinyLFU the closest competitor.
- Because hits only update a counter and all queues are FIFO, it scales much better on many cores. The authors report **6x the throughput of an optimized LRU** implementation in Meta's CacheLib at **16 threads**.

### SIEVE

**SIEVE** (Zhang, Yang, Yue, Vigfusson and Rashmi, NSDI 2024) is even simpler. It uses a single FIFO queue with one "visited" bit per object, plus a **hand** pointer that moves from the tail towards the head. A hit sets the visited bit. To evict, the hand checks the object it points at: if visited, clear the bit and move on; if not, evict it. Unlike CLOCK, objects that survive *stay where they are* rather than being moved to the head, and new objects are always inserted at the head. The effect is that new objects that aren't reused are evicted quickly, while popular old objects stay near the tail, protected by their bits. This "quick demotion" of new objects and "lazy promotion" of old ones is the same principle as S3-FIFO, in a single queue.

On **1,559 traces from 7 sources**, the paper reports that SIEVE had a lower miss ratio than nine state-of-the-art algorithms on **more than 45%** of traces (the next best algorithm was best on 15%), and a miss ratio **up to 63.2% lower than ARC**. It was added to five production cache libraries with, on average, fewer than 20 lines of code changed, and achieved **twice the throughput of an optimized 16-thread LRU**, because hits need no locking. The authors note that SIEVE is aimed at web cache workloads; it's not scan-resistant in the way that block and page caches need, where policies like S3-FIFO or ARC fit better.

### What this means

These results have prompted a lot of discussion, and some caution is warranted. The comparisons depend on implementation details, cache sizes and workloads, and other researchers and library authors (including Caffeine's) have pointed out cases where W-TinyLFU or other policies do better, especially on workloads with strong frequency patterns or adversarial scans. But the core lessons are well supported:

1. **Filtering out one-hit wonders early** is one of the most important things a policy can do.
2. **Hits should be cheap.** Moving objects on every hit costs throughput and gains less hit ratio than you'd expect.
3. **Simple can be competitive.** A FIFO-based design with a probation queue is easier to implement correctly and to make concurrent than ARC or LIRS.

## 8. Concurrency: making hits cheap

On modern servers, cache *throughput* is often as important as hit ratio. A local in-process cache might serve millions of lookups per second across dozens of threads. Approaches:

- **Avoid writes on hits.** CLOCK, SIEVE and S3-FIFO only set a bit or increment a counter, which can be done with a relaxed atomic operation or even racily.
- **Buffer policy updates.** Caffeine records reads into striped, lossy ring buffers and applies them to the policy in batches under a lock that's only tried, never waited on. If a buffer is full, some recency updates are simply dropped, which barely affects the hit ratio but keeps lookups fast.
- **Shard the cache.** Many caches split keys into independent segments, each with its own lock and policy. This scales well but makes the policy less accurate globally, since each shard evicts locally.
- **Sample instead of maintaining order**, as Redis does.

The general lesson is to separate the *data path* (lookups) from the *policy path* (bookkeeping) and let the policy be slightly approximate.

## 9. Choosing and evaluating a policy

For most engineers, the practical question is which library or setting to use, and whether it matters.

- **In-process caches:** use a mature library with a modern policy (Caffeine on the JVM; Ristretto, Otter or a SIEVE/S3-FIFO implementation in Go; Moka in Rust). They give near-best hit ratios and good concurrency without tuning.
- **Redis/Valkey and Memcached:** choose the policy that fits. For a pure cache, `allkeys-lru` or `allkeys-lfu` in Redis; `volatile-*` policies only evict keys with a TTL, which can surprise you if most keys have none. Memcached uses a segmented LRU per slab class with a background crawler.
- **Databases and OS page caches:** you rarely choose the policy, but you can protect it. Avoid big scans on the primary during peak hours, and know whether your database uses ring buffers or similar for scans.

To evaluate a policy properly:

1. **Collect a trace.** Log the sequence of keys (and sizes) requested, even a sample over an hour or a day. Sample by key (for example, hash the key and keep 1 in 100 keys), not by request, so that each kept key's full access pattern is preserved.
2. **Simulate.** Tools like **libCacheSim** (from the S3-FIFO and SIEVE authors) and Caffeine's simulator can replay a trace against many policies and cache sizes.
3. **Plot miss ratio against cache size.** The *miss ratio curve* shows how much a larger cache would help, which is often a bigger lever than the policy. Compare against Bélády's optimum to see what's achievable.
4. **Check robustness.** Replay traces that include your worst cases: nightly jobs, deploys that cold-start caches, traffic spikes from a single tenant.
5. **Measure in production** with an A/B split if the change matters, watching both hit ratio and backend load.

And don't forget the alternatives to a smarter policy: a bigger cache, a better key design (caching whole responses vs fragments), TTLs that match data freshness needs, and request coalescing to stop thundering herds. The caching-at-scale reading covers those.

## Key takeaways

- The goal is usually **miss ratio**; going from 95% to 96% hits cuts backend load by **20%**. Throughput, memory and robustness matter too.
- **Bélády's MIN** (evict the object used furthest in the future) is the offline optimum and a benchmark for simulations.
- **LRU** is simple but **scan-sensitive**, ignores frequency and **writes on every hit**. **CLOCK** approximates it cheaply; **Postgres** uses clock-sweep with usage counts capped at 5 and ring buffers for scans. **Redis** samples keys (default 5) and offers LFU with decay since 4.0.
- **2Q** introduced the small probation queue plus a **ghost list**; **ARC** adapts between recency and frequency using ghost hits; **LIRS** uses reuse distance. All resist scans but add complexity and metadata.
- **TinyLFU** is an **admission** policy using a Count-Min Sketch (4-bit counters, ~8 bytes per entry in Caffeine, periodic halving). **W-TinyLFU** adds a small window and **hill-climbs** its size; it's the policy in **Caffeine** and its ports.
- Across thousands of production traces, most objects entering a cache are **one-hit wonders** (median **72%** in shorter sequences).
- **S3-FIFO** (SOSP 2023): S = 10%, M = 90%, ghost G; mean **14%** lower miss ratio than FIFO, best on **10 of 14** datasets, **6x** LRU throughput at 16 threads.
- **SIEVE** (NSDI 2024): one FIFO queue, a visited bit and a moving hand; best on **45%+** of **1,559** traces, up to **63.2%** lower miss ratio than ARC, **2x** LRU throughput.
- Make **hits cheap**, filter newcomers early, and **evaluate on your own traces** with a simulator and a miss-ratio curve before changing anything.

## Discussion questions

1. Which caches in your system would suffer most from a large scan, and what protects them today?
2. Your Redis cache uses `volatile-lru`, but most keys are set without a TTL. What happens when memory fills up, and how would you fix it?
3. Why does S3-FIFO send a key that misses while in the ghost queue straight to the main queue? What would happen if it went to the small queue instead?
4. When is an admission policy (deciding not to cache something) better than a better eviction policy?
5. How would you collect a representative trace from a production cache serving 500,000 requests per second without hurting it?
6. For a CDN where objects range from 1 KB to 1 GB, what would you change about these algorithms?

## Sources

- Juncheng Yang et al., ["FIFO queues are all you need for cache eviction"](https://www.pdl.cmu.edu/PDL-FTP/Storage/FIFOqueues-SOSP23.pdf), SOSP 2023, and the [author's blog post](https://blog.junchengyang.com/system/cache/2023/08/01/s3fifo)
- Yazhuo Zhang, Juncheng Yang, Yao Yue, Ymir Vigfusson, K. V. Rashmi, ["SIEVE is Simpler than LRU: an Efficient Turn-Key Eviction Algorithm for Web Caches"](https://www.usenix.org/conference/nsdi24/presentation/zhang-yazhuo), NSDI 2024
- Gil Einziger, Roy Friedman, Ben Manes, ["TinyLFU: A Highly Efficient Cache Admission Policy"](https://www.arxiv.org/pdf/1512.00727), ACM Transactions on Storage, 2017
- Ben Manes, [Caffeine wiki: Efficiency](https://github.com/ben-manes/caffeine/wiki/Efficiency), and ["Design of a Modern Cache, Part Deux"](https://highscalability.com/design-of-a-modern-cachepart-deux/), High Scalability, 2019
- N. Megiddo, D. S. Modha, "ARC: A Self-Tuning, Low Overhead Replacement Cache", USENIX FAST 2003
- T. Johnson, D. Shasha, "2Q: A Low Overhead High Performance Buffer Management Replacement Algorithm", VLDB 1994
- S. Jiang, X. Zhang, "LIRS: An Efficient Low Inter-reference Recency Set Replacement Policy", SIGMETRICS 2002
- L. A. Bélády, "A study of replacement algorithms for a virtual-storage computer", IBM Systems Journal, 1966
- PostgreSQL source and documentation on the buffer manager (clock-sweep, buffer ring strategies); Redis documentation, "Key eviction"
- libCacheSim (cacheMon project) for trace-driven cache simulation

*Note on verification: the S3-FIFO design, trace counts, one-hit-wonder ratios and results; the SIEVE trace count and headline results; Caffeine's W-TinyLFU design, sketch size and the hill-climbing experiment figures were read from the linked pages today. Bélády, 2Q, ARC, LIRS, CLOCK, the PostgreSQL clock-sweep details (usage count cap of 5, ring buffers, the 2005 move away from ARC), Redis sampling and LFU details, Caffeine's read buffers and the library ports come from papers and documentation as I know them and weren't re-fetched.*
