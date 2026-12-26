---
title: "Garbage collection and tail latency in backend services"
date: 2026-12-26
summary: How garbage collectors affect the latency, CPU and memory of real services, and what to do about it. Covers the three-way trade-off between pauses, CPU and footprint, how tracing collectors work (roots, marking, generations, barriers, concurrent and moving collectors), Go's GC in detail (GOGC, assists, the two-minute forced cycle, GOMEMLIMIT and its death-spiral guard), case studies from Twitch's memory ballast, Uber's 70K-core GC tuning and Discord's Read States rewrite, the JVM's G1 and Generational ZGC (and Netflix's switch), other runtimes, how to measure GC impact, how to allocate less, and architectural fixes such as moving big caches out of the heap.
tags: infrastructure, observability
daily: true
---

In 2019, Discord noticed that one of its hottest services, the one that tracks which messages each user has read, showed latency and CPU spikes like clockwork, about every two minutes. The code was fine. The cause was the Go runtime forcing a garbage collection at least every two minutes, which then had to scan a cache of millions of entries. The same year Twitch found its API gateway running 8 to 10 GC cycles per second on a heap of under 450 MB, on machines with 64 GB of RAM, and cut CPU by about 30% with a one-line trick. Two years later Uber reported saving about 70,000 CPU cores by tuning GC across a few dozen Go services. Garbage collection is easy to ignore because it is automatic, but in a service it decides a surprising share of your CPU bill, your p99 latency and how much memory you provision. This reading explains how collectors work, how Go's and the JVM's behave in production, what those case studies actually did, and how to diagnose and fix GC problems without guessing.

## 1. The three costs

Every garbage collector trades between three things:

- **Latency (pauses).** Time when application threads are stopped or slowed so the collector can work. Visible as p99 and p999 spikes.
- **Throughput (CPU).** The share of CPU spent on collection instead of your code. Visible as higher utilisation and more machines.
- **Footprint (memory).** How much extra memory the collector needs beyond the live data, so garbage can accumulate between cycles. Visible as larger containers.

You can improve any two at the expense of the third. A collector that runs rarely uses little CPU but needs lots of memory; one that keeps memory tight runs often and burns CPU; one that never stops the application does more work concurrently, using barriers and extra CPU. Most GC tuning is choosing a point on this triangle deliberately rather than by accident.

Two numbers describe your workload's side of the equation:

- **Allocation rate:** bytes allocated per second. More allocation means more garbage, which means more frequent collections.
- **Live heap:** bytes still reachable after a collection. Marking cost grows with the live heap and especially with the number of pointers in it.

A service with a small live heap and a high allocation rate (a typical stateless API) collects often but cheaply. A service with a large, pointer-heavy live heap (an in-process cache) has expensive cycles, even if they're rare. They need different fixes.

## 2. How tracing collectors work

Most managed runtimes (Go, the JVM, .NET, JavaScript engines) use **tracing** collectors:

1. **Roots.** Start from what the program can reach directly: global variables, thread stacks, registers.
2. **Mark.** Follow every pointer from the roots, marking each object reached. Anything unmarked at the end is garbage.
3. **Reclaim.** Either **sweep** (put unmarked memory on free lists, leaving live objects where they are) or **compact/evacuate** (copy live objects together so free memory is contiguous and fragmentation disappears).

Several design choices build on this:

- **Generational collection.** The *weak generational hypothesis*, as JEP 439 puts it: "young objects tend to die young, while old objects tend to stick around." Collecting a small young generation often is cheap and frees a lot; the old generation is collected rarely. Most JVM collectors are generational.
- **Concurrent collection.** Instead of stopping the world for the whole mark, the collector marks while the application runs. Because the application keeps changing pointers, the runtime inserts **barriers**: small pieces of code run on pointer writes (write barriers) or reads (load barriers) so the collector doesn't miss objects. Concurrency shortens pauses at the cost of barrier overhead and extra CPU.
- **Moving versus non-moving.** Moving collectors defragment and allow fast bump-pointer allocation, but must update every reference to moved objects. Non-moving collectors (like Go's) are simpler and interoperate easily with native code, but can fragment.

The alternative to tracing is **reference counting** (Python's main mechanism, Swift, Rust's `Rc`/`Arc`): each object tracks how many references it has and is freed when the count reaches zero. That gives predictable, incremental reclamation but costs a counter update on every reference change and can't free cycles without a backup tracing collector.

## 3. Go's collector in detail

Go's GC is a **concurrent, non-moving mark-sweep** collector, tuned for low pauses rather than maximum throughput. The official GC guide is the best reference; the parts that matter for services:

**When a cycle starts: GOGC.** The runtime sets a heap target:

> Target heap memory = Live heap + (Live heap + GC roots) × GOGC / 100

With the default GOGC of 100, the heap may grow to roughly twice the live heap (plus roots) before the next cycle. The guide's rule of thumb: doubling GOGC roughly doubles heap overhead and halves GC CPU cost. GOGC is the dial between footprint and CPU.

**What a cycle costs.** During marking, the collector aims to use **25% of available CPU** in background workers. If the application allocates faster than marking can keep up, goroutines that allocate are drafted into **mark assists**, doing GC work before their allocation proceeds. That's where GC latency often comes from in Go: not long pauses, but requests that happen to allocate during a busy mark phase getting slower. Stop-the-world pauses are brief, and the guide notes they scale more with GOMAXPROCS (how many goroutines must be stopped) than with heap size.

**The two-minute forced cycle.** If no GC has run for about two minutes, the runtime forces one. For most services this is invisible. For a service with a huge live heap and little allocation, it means a full mark of everything every two minutes, which is exactly what Discord saw.

**GOMEMLIMIT.** Before Go 1.19, GOGC was the only dial, and it's relative: a service with a 400 MB live heap and GOGC=100 collects at about 800 MB, even in a 4 GB container. Go 1.19 added a **soft memory limit** (`GOMEMLIMIT` or `debug.SetMemoryLimit`). When total Go-managed memory approaches it, the GC runs more often regardless of GOGC. Combined with `GOGC=off`, the heap grows right up to the limit before collecting, minimising GC frequency while staying within the container.

<!--diagram:gc-budgets-1226-->

Two cautions from the guide:

- **The death spiral guard.** If the live heap itself approaches the limit, the GC would run back to back and starve the application. To prevent that, Go caps GC CPU at roughly 50% (over a window of 2 × GOMAXPROCS CPU-seconds), letting memory exceed the limit instead. If you're near the limit, you'll be slow and then OOM-killed, so the limit is not a substitute for enough memory.
- **Leave headroom.** Set the limit about 5 to 10% below the container's limit, since not all memory is Go heap, and don't use `GOGC=off` with a limit if the process shares memory with other programs.

Go 1.25 also made the default GOMAXPROCS respect the container's CPU limit (covered in the containers reading), which matters because GC background workers are sized from it.

## 4. Three Go case studies

### Twitch: the memory ballast (2019)

Twitch's API gateway, Visage, ran on machines with 64 GiB of memory, but its live heap averaged under about 450 MiB. With GOGC=100, that meant collecting every time the heap hit roughly double that: **8 to 10 GC cycles per second**, 400 to 600 a minute, and the mark assists that came with them.

Ross Engers's fix was a "ballast": allocate a 10 GiB byte slice at startup and never touch it. Because the slice is part of the live heap, the GC target jumps to about 20 GiB, so cycles become rare. Because the slice is never written, the operating system never backs it with physical pages: it shows up in virtual size but not resident memory. The result was **roughly 99% fewer GC cycles, about 30% less CPU per host and about 45% better p99 latency at peak**.

The ballast was a clever hack for a missing feature. GOMEMLIMIT, added three years later, does the same thing explicitly and safely: tell the runtime how much memory it may use.

### Uber: tuning GOGC across a fleet (2021)

Uber's Maps production engineering team found that GC was the top CPU consumer for most of its mission-critical Go services. Rather than hand-tune each service, Cristian Velazquez's team built **GOGCTuner**, a library that computes GOGC dynamically from the container's memory limit (read from the cgroup, or set by the owner) and adjusts it at runtime. It targets a hard ceiling of 70% of the limit by default, to leave room against OOMs, and re-evaluates on each GC cycle using a finaliser trick rather than a timer.

The December 2021 post reports about **70,000 cores saved** across a few dozen services, with examples like a **65% reduction in p99 CPU** for an observability service and **30% for an Uber Eats service**. The approach is essentially a precursor of GOMEMLIMIT: let the heap grow into memory you've already paid for, instead of collecting early and paying in CPU.

### Discord: when tuning isn't enough (2020)

Discord's Read States service tracks, for every user and channel, which messages have been read. It sits on the hot path for connecting, sending and reading messages, and keeps a large LRU cache of read-state entries in memory to avoid database hits.

Jesse Howarth's February 2020 post describes the problem: latency and CPU spikes roughly every two minutes, traced to Go's forced collection having to scan the enormous cache. Shrinking the cache made the spikes smaller but raised p99 because more requests missed the cache and went to the database. They tried Go versions 1.8 to 1.10 without improvement.

They rewrote the service in Rust, which has no garbage collector: memory is freed deterministically when its owner goes out of scope. The Rust version "had no latency spikes" in load testing, beat Go on latency, CPU and memory, and let them grow the cache to 8 million read states with average response times in microseconds.

The lesson isn't "rewrite in Rust." It's that **a GC'd runtime holding a very large, long-lived, pointer-rich data structure pays to scan it repeatedly**, and tuning only moves the cost around. Other options in Go would have been storing the cache in pointer-free structures (so the GC has nothing to trace inside it), moving it off-heap, or out of process. Discord chose a language change because the service was small, hot and worth it.

## 5. The JVM: from G1 to Generational ZGC

The JVM offers several collectors, all generational in their current forms:

- **Serial and Parallel.** Stop-the-world collectors. Parallel maximises throughput for batch jobs where pauses don't matter.
- **G1 (Garbage-First).** The default since JDK 9. It divides the heap into regions, collects the young generation in short pauses, and does most old-generation marking concurrently, then evacuates the regions with the most garbage first. It aims for a configurable pause-time goal and is a sensible default for most services.
- **ZGC.** A concurrent, compacting collector designed for very low pauses on heaps from hundreds of megabytes to many terabytes. It uses load barriers and coloured pointers so it can relocate objects while the application runs. **Generational ZGC** (JEP 439, delivered in JDK 21) added generations; its goals include pause times under 1 ms with lower CPU and heap overhead than the original. In the JEP's Cassandra benchmark, generational ZGC needed a quarter of the heap and reached four times the throughput of non-generational ZGC, with pauses still under 1 ms. Follow-up JEPs made generational mode the default (JEP 474) and removed the non-generational mode (JEP 490).
- **Shenandoah.** Another concurrent compacting collector with similar goals, developed by Red Hat.

**Netflix's switch.** In a 2024 post, Netflix explained that it switched its default from G1 to **Generational ZGC** on JDK 21 and later, citing the benefits of concurrent collection, and that more than half of its critical streaming video services were running on it. Concurrent collection matters for services like these because a long pause on one instance doesn't just slow a request: it can push callers past their timeouts, trigger retries and show up as errors. The full Netflix post also argues that the old assumption that concurrent collectors cost a lot of throughput deserves re-testing on modern JDKs.

**JVM in containers.** Modern JVMs read cgroup limits (container support has been on by default since JDK 10 and 8u191), but defaults are conservative: the default maximum heap is a fraction of the container's memory. Set it explicitly with `-XX:MaxRAMPercentage` (commonly 70 to 80%) or `-Xmx`, leaving room for metaspace, thread stacks, direct buffers and the JIT. Setting `-Xms` equal to `-Xmx` avoids resizing costs and makes memory use predictable.

## 6. Other runtimes in brief

- **.NET** has workstation and server GC modes; server GC uses a heap and collector thread per core for throughput, with background (concurrent) collection for the old generation. Container-aware limits are built in.
- **Node.js (V8)** uses a generational collector with a fast young-generation scavenger and a mostly concurrent, incremental old-generation collector. Old-space size defaults may not match your container; `--max-old-space-size` sets it. Long synchronous work and large heaps both hurt latency because Node runs on one main thread.
- **Python (CPython)** uses reference counting plus a generational cycle collector. In 2017 Instagram wrote about disabling the cycle collector in its prefork Django servers: collections touched objects and broke copy-on-write memory sharing between worker processes, and turning it off (and later "freezing" startup objects, which became `gc.freeze()` in Python 3.7) improved memory sharing and efficiency. A rare case where the fix for GC cost was fewer collections at the cost of leaking cycles until the worker restarted.
- **Rust and C++** have no tracing GC, so no GC pauses, but they still have allocation costs and fragmentation. Allocator choice (jemalloc, mimalloc) matters, and freeing a huge structure all at once can itself cause a latency spike.

## 7. Measuring GC impact

Before tuning, find out whether GC is actually the problem. Signals to collect:

- **GC CPU fraction.** How much CPU goes to GC. Go: `runtime/metrics` (`/cpu/classes/gc/total:cpu-seconds`) or `GODEBUG=gctrace=1`, which prints a line per cycle with heap sizes and CPU. JVM: GC logs (`-Xlog:gc*`) or JDK Flight Recorder.
- **Pause and assist time.** A histogram of stop-the-world pauses (Go exposes `/sched/pauses/total/gc:seconds`; JVM GC logs report pause durations). In Go, also look at mark assist time in execution traces, because assists slow requests without showing as pauses.
- **Allocation rate and live heap.** Heap after GC (the live heap) and bytes allocated per second. A rising live heap is a leak or a growing cache; a high allocation rate is a code-level opportunity.
- **Correlation with latency.** Overlay GC events on p99 latency. If spikes line up with cycles, GC is involved. If they don't, look elsewhere (CPU throttling from container limits is a common lookalike; see the containers reading).
- **Profiles.** Allocation profiles (Go `pprof -alloc_space`, JFR allocation events, async-profiler) show which code allocates most. That's usually more useful than any GC flag.

Be careful with load tests that measure latency badly. Tools that wait for each response before sending the next request hide pauses (the "coordinated omission" problem Gil Tene has written about extensively). Use a load generator that sends at a fixed rate and records latency from the intended send time.

## 8. Allocate less

The cheapest garbage is the garbage you never create. Common wins:

- **Reuse buffers.** Pool byte buffers and frequently allocated objects (`sync.Pool` in Go, object pools or thread-local buffers elsewhere). Be careful: pools that hold memory forever can raise the live heap.
- **Pre-size collections.** Allocate slices, maps and builders with the right capacity instead of growing them repeatedly.
- **Avoid needless boxing and conversions.** Interface conversions in Go, autoboxing in Java, string concatenation in loops and repeated `[]byte`↔`string` conversions all allocate.
- **Keep values on the stack.** Go's escape analysis keeps values on the stack when they don't escape; `go build -gcflags=-m` shows what escapes and why. Returning pointers to small structs, capturing variables in closures and storing values in interfaces often force heap allocation.
- **Stream instead of buffering.** Decode JSON or protobuf from a stream, process large responses incrementally, and avoid reading entire files or bodies into memory.
- **Make large structures pointer-free.** The mark phase follows pointers. A map of a million entries whose keys and values contain no pointers (fixed-size structs, integers, offsets into one big byte slice) is almost free for Go's GC to scan; the same map with string keys and pointer values isn't. Cache libraries such as BigCache and FreeCache use this trick to hold gigabytes in Go with little GC cost.

## 9. Architectural fixes

When code-level work isn't enough:

- **Move big state out of the GC'd heap.** Put large caches in an external store (Redis, Memcached), in off-heap memory (Java's direct buffers or memory segments, Go's manual arenas via mmap), or in a separate process with a different runtime. The service's heap then holds only per-request data, which a generational or Go-style collector handles cheaply.
- **Smaller heaps, more instances.** Pause and mark cost grow with live heap. Splitting one 32 GB instance into four 8 GB ones can reduce tail latency, at the cost of less sharing.
- **Hedge requests.** If a fraction of instances are mid-GC at any moment, sending a duplicate request after a short delay to a different instance cuts tail latency (the "tail at scale" technique from the resilience patterns reading). Some load balancers also prefer instances with lower recent latency, which naturally routes around GCing nodes.
- **Choose the collector for the job.** For JVM services with strict latency targets, Generational ZGC or Shenandoah; for batch jobs, Parallel. For Go, set GOMEMLIMIT to use the memory you're paying for.
- **Change language for the hottest path, rarely.** Discord's Read States is a legitimate case: small, hot, dominated by one huge in-memory structure. Most services are better served by allocating less and tuning the runtime.

## 10. A practical checklist

1. Measure GC CPU fraction, pause and assist time, allocation rate and live heap for each important service; graph them next to p99 latency.
2. For Go services in containers, set `GOMEMLIMIT` about 5 to 10% below the container limit, then consider raising GOGC (or `GOGC=off` if the process runs alone). Check that GOMAXPROCS matches the CPU limit.
3. For JVM services, set heap size explicitly relative to the container, use G1 as a default and Generational ZGC where latency matters, and enable GC logging in production.
4. Profile allocations and fix the top few sources before touching more flags.
5. Make large in-memory structures pointer-free, or move them out of the heap or out of process.
6. Load test with a constant-rate generator that avoids coordinated omission, and compare p99 and p999 before and after each change.
7. Watch the live heap trend; growth means a leak or an unbounded cache, which no GC setting will fix.

## Key takeaways

- GC trades pauses, CPU and memory. Most tuning means spending memory you already pay for to save CPU and latency.
- Workloads differ by allocation rate (frequency of cycles) and live heap size and pointer density (cost of each cycle).
- Go's GC is concurrent and non-moving: GOGC sets the heap target relative to the live heap, marking uses about 25% CPU plus assists, an idle heap is forcibly collected every two minutes, and GOMEMLIMIT (Go 1.19) sets an absolute soft limit with a roughly 50% CPU cap to avoid death spirals.
- Twitch's 10 GiB ballast cut GC cycles about 99%, CPU about 30% and p99 about 45%; Uber's dynamic GOGC saved about 70,000 cores; Discord removed two-minute GC spikes by rewriting a cache-heavy service in Rust.
- On the JVM, G1 is the default; Generational ZGC (JDK 21) targets sub-millisecond pauses with lower overhead than the original ZGC, and Netflix made it its default.
- Measure before tuning, profile allocations, make big structures pointer-free or move them out of the heap, and load test without coordinated omission.

## Discussion questions

1. For your busiest service, what fraction of CPU goes to GC, and how large is the live heap compared with the container's memory limit? What would setting a memory limit (or raising the heap size) change?
2. Do your p99 latency spikes line up with GC cycles, CPU throttling, or neither? How would you find out this week?
3. Which of your services hold large in-process caches? Could they be made pointer-free, moved off-heap or out of process, and what would that cost in latency or complexity?
4. Twitch's ballast worked because untouched memory isn't resident. What could go wrong with that trick, and why is an explicit memory limit better?
5. When, if ever, is rewriting a service in a language without GC the right answer? What evidence would you want first?

## Sources

- The Go team, "A Guide to the Go Garbage Collector" (GOGC formula, GOMEMLIMIT, CPU cap, latency sources, headroom advice). https://go.dev/doc/gc-guide
- Ross Engers, "Go memory ballast: How I learnt to stop worrying and love the heap", Twitch Blog, April 2019. https://blog.twitch.tv/en/2019/04/10/go-memory-ballast-how-i-learnt-to-stop-worrying-and-love-the-heap
- Cristian Velazquez, "How We Saved 70K Cores Across 30 Mission-Critical Services (Large-Scale, Semi-Automated Go GC Tuning @Uber)", Uber Engineering, December 2021. https://www.uber.com/blog/how-we-saved-70k-cores-across-30-mission-critical-services/
- Jesse Howarth, "Why Discord is switching from Go to Rust", Discord Blog, February 2020. https://discord.com/blog/why-discord-is-switching-from-go-to-rust
- JEP 439, "Generational ZGC" (JDK 21), with JEP 474 and JEP 490. https://openjdk.org/jeps/439
- Netflix Technology Blog, "Bending pause times to your will with Generational ZGC", March 2024 (summary on inside.java). https://inside.java/2024/03/06/generational-zgc-netflix
- Instagram Engineering, "Dismissing Python Garbage Collection at Instagram", 2017.
- Richard Jones, Antony Hosking, Eliot Moss, *The Garbage Collection Handbook*, 2nd edition (2023).
- Gil Tene, "How NOT to Measure Latency" (talk, on coordinated omission).
- Earlier readings on this site: containers under the hood (CPU limits, GOMAXPROCS), resilience patterns (hedged requests), observability, caching at scale.

*Verification note: the Go GC guide's formula, CPU cap, headroom and latency-source details; the Twitch, Uber and Discord figures and mechanisms; JEP 439's goals, delivery and benchmark; and Netflix's switch and adoption share were checked against the cited pages today. The 25% background-marking figure and two-minute forced GC are from the Go guide and Discord's post respectively; G1's history, Shenandoah, JVM container defaults, the .NET, Node and Python details (including Instagram's 2017 change and gc.freeze), the Go `/sched/pauses` metric name, and the BigCache/FreeCache technique are from memory and the cited book rather than re-checked today. The checklist and architectural advice are my synthesis.*
