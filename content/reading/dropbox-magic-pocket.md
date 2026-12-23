---
title: "Case study: Magic Pocket, Dropbox's exabyte-scale block store"
date: 2026-12-23
summary: How Dropbox moved hundreds of petabytes off Amazon S3 onto Magic Pocket, its own immutable block store, and kept evolving it for a decade. Based on Dropbox's engineering posts from 2016 to 2026 and conference talks. Covers why they built it, the migration timeline, the data model (content-addressed blocks, 1 GB buckets, volumes), zones and cells, the Block Index, Replication Table and cell Master, the put and get paths, replication versus erasure coding, repair, the verification systems that consume over half the workload, SMR drives and removing the SSD cache, the cross-region cold tier, compaction after a 2025-2026 fill-level incident, and lessons for anyone storing large immutable data.
tags: case study, infrastructure
daily: true
---

In 2012 Dropbox stored about 40 PB of user data, almost all of it on Amazon S3. By 2016 that had grown to roughly 500 PB, and on 7 October 2015 Dropbox hit its goal of serving 90% of it from **Magic Pocket**, a storage system it built in-house. A decade later Magic Pocket holds exabytes across more than 600,000 drives, is designed for over twelve nines of annual durability, and runs mostly on shingled (SMR) hard drives that most companies avoid. It's an unusually well-documented system: Dropbox engineers have written about its architecture, verification, hardware, cold tier and failures in a series of posts since 2016. It's worth studying because it shows what a storage system looks like when it is designed around one property, **immutability**, and because its operational lessons (verify everything, move slowly, keep the control plane off the data path) apply far beyond storage.

## 1. Why build your own S3?

"Don't build your own storage" is good default advice, so it's worth being precise about why Dropbox did. Akhil Gupta's 2016 announcement gives three reasons:

1. **Performance as a product feature.** Sync speed is what users notice. Owning the whole stack, from the drives to the network to the software, let Dropbox tune it end to end.
2. **A narrow, unusual workload.** Dropbox stores files as content-addressed blocks that are written once and never modified. A general-purpose object store pays for features (in-place overwrites, rich metadata, arbitrary key layouts) that Dropbox doesn't need. Building for exactly this workload improved unit economics.
3. **Nothing off the shelf was proven at that scale.** The post says no open-source system they evaluated had been shown to be reliable at hundreds of petabytes.

Scale is what made the economics work. At tens of petabytes, a team of storage engineers plus data centres costs more than a cloud bill. At hundreds of petabytes and growing roughly 12x in four years, the comparison flips, and the savings show up directly in gross margin. Dropbox kept using AWS for some things, including storage for customers who needed data kept in specific regions such as Germany.

The **migration timeline** is a lesson in itself:

- **Summer 2013:** a small prototype becomes a major project.
- **August 2014:** "dark launch." Magic Pocket stores real data mirrored across two regions, while S3 still serves users. Dropbox kept extra AWS backups for about six more months.
- **27 February 2015:** for the first time, user files are stored and served exclusively from Magic Pocket.
- **30 April 2015:** "BASE Jump" begins, the bulk transfer into three regions, peaking at over half a terabit per second.
- **7 October 2015:** 90% of data served in-house, almost a month ahead of the 30 October target.

Two years from prototype to serving traffic, then eight months to move the bulk. Running in parallel with S3 for months before cutting over is what let the team find bugs while S3 was still the source of truth.

## 2. The data model: blocks, buckets, volumes

Magic Pocket doesn't store files. Dropbox's sync engine splits each file into **blocks** of up to 4 MB, compresses and encrypts them, and names each by the **SHA-256 hash** of its contents. File metadata, meaning which blocks make up which version of which file, lives in a separate metadata system (the "File Journal"). Magic Pocket's API is essentially `put(hash, bytes)` and `get(hash)`.

Content addressing gives three properties for free:

- **Immutability.** A block with a given hash can never change. If you edit a file, the changed parts become new blocks with new hashes.
- **Deduplication.** Before storing, the frontend checks whether that hash already exists. Identical content is stored once.
- **End-to-end integrity.** Anyone holding the bytes can recompute the hash and check them.

Blocks are grouped by upload time into **buckets** of about 1 GB. A bucket is the unit the placement and replication logic deals with, which reduces the number of things tracked by a factor of hundreds compared with tracking blocks. One or more buckets are stored on a **volume**, a set of physical storage nodes holding the data either fully replicated or erasure coded. On disk, data lives in 1 GB **extents**.

The lifecycle follows from immutability. A volume is **open** while it's being filled with new blocks, and open volumes are replicated so writes are simple and fast. Once full, a volume is **closed** and never written again, which makes it safe to **erase code** it in the background into a more space-efficient form. Deletes don't modify anything in place: garbage collection marks blocks no longer referenced, and **compaction** later copies live blocks out of mostly dead volumes so their space can be reused (section 9).

## 3. Topology: zones, cells and the components

The diagram shows the main pieces.

<!--diagram:magic-pocket-1223-->

**Zones.** Magic Pocket runs in three North American regions (West Coast, Central and East Coast). Every block is stored in **at least two zones**, and replicated or erasure coded within each zone. A whole region can be lost without losing data.

**Cells.** Within a zone, storage is divided into self-contained **cells**, each around 50 PB of raw capacity at the time of the 2016 description. Growth means adding cells, not growing one indefinitely. Each cell has its own Replication Table and Master, so a bug or overload in one cell stays in that cell. The post estimates a cell could reach about 100 PB before its Master became a bottleneck, which gives a clear scaling ceiling and a reason to keep cells smaller.

The components:

- **Frontends** accept put and get requests from Dropbox's application servers and decide where new blocks go.
- **Block Index**: a sharded MySQL cluster behind an RPC layer, mapping `hash → cell, bucket, checksum`. This is the one big index of every block.
- **Replication Table** (per cell, MySQL): maps `bucket → volume` and `volume → OSDs, open/closed, type, generation`. It's small enough to fit in memory, because it tracks volumes rather than blocks.
- **OSDs** (object storage devices): the storage machines. The 2016 post describes boxes holding over a petabyte each and over 8 PB per rack; by 2023 a machine had about 100 disks and over 2 PB. OSDs are deliberately "dumb": they store and return extents and know little about the global picture.
- **Volume Managers** run on the OSD hosts and do the heavy background work: moving volumes, reconstructing data and erasure coding closed volumes.
- **Master** (one per cell): watches OSD health, triggers repairs, creates buckets and coordinates garbage collection. Crucially, it is **not on the data path**. Puts and gets never wait for it.
- **Cross-zone replication**: an asynchronous process that copies each put to the second zone, typically within one second of the local write.

The separation is the design's core idea. **Metadata about blocks** (Block Index) is sharded MySQL, a technology Dropbox already knew how to run at scale. **Metadata about placement** (Replication Table) is small and per cell. **Bytes** live on simple machines. And the **control plane** (Master) can be slow, restarted or briefly unavailable without stopping reads and writes.

## 4. The put and get paths

A **put** goes like this, per Cowling's 2016 description:

1. The frontend checks the Block Index. If the hash already exists, there's nothing to store.
2. It picks a target volume, balancing load across cells and limiting cross-cluster traffic.
3. It looks up that volume's OSDs in the Replication Table and sends them the block.
4. Each OSD **fsyncs before acknowledging**. No acknowledgement is sent from memory.
5. When all succeed, the frontend writes the Block Index entry and returns success. If anything fails, it retries the whole put on a different volume, possibly in a different cell.

Two details matter. The index entry is written **after** the data is durable, so the index never points at bytes that don't exist; the worst case is orphaned bytes, which garbage collection can clean up. And a failed write is never repaired in place: the frontend just picks somewhere else. Immutability makes "try somewhere else" always safe, since there's no partially updated object to reconcile.

A **get** is the reverse: Block Index for cell and bucket, Replication Table for volume and OSDs, then fetch from an OSD, retrying another if one is unavailable. For erasure-coded volumes the scheme is arranged so that **each block can usually be read whole from a single OSD**. Only if that OSD is down does the system read fragments from others and reconstruct the block, with a Volume Manager's help. This matters because most reads are for recent data: InfoQ's 2023 write-up of a Dropbox talk says about 90% of retrievals are for data uploaded in the last year and 80% happen within the first 100 days. Making the common read path a single disk read keeps latency and network traffic low.

## 5. Durability: replication, erasure coding and repair

Dropbox's stated goal since 2016 is annual durability above 99.9999999999% (twelve nines) and availability above 99.99%. The mechanisms are layered:

- **Within a zone**, open volumes are replicated across several OSDs, and closed volumes are erasure coded. The 2023 talk summary says closed volumes use **Reed-Solomon 6+3**: data is split into six fragments, three parity fragments are computed, and any six of the nine reconstruct it. That's a storage overhead of 1.5x while tolerating three simultaneous failures in the group. Cowling's 2016 post notes the production encoding is a bit more complex than plain Reed-Solomon, optimised so reconstruction needs to read from fewer OSDs, a family of techniques known as locally repairable codes.
- **Across zones**, every block is in at least two regions, so even a regional disaster doesn't lose data.
- **Encryption at rest**, plus per-block checksums and SHA-256 names, means corruption is detectable everywhere.

Durability at this scale isn't about how many copies exist. It's about **how fast you repair** compared with how fast things fail. With over half a million disks, failure is constant: the 2023 summary mentions hundreds of hardware failures repaired per day, around four extents per second, with a repair SLA under 48 hours.

Magic Pocket's repair design keeps that window short:

- An OSD that's been offline for **15 minutes** triggers repair. Short enough to limit exposure, long enough to ride out a reboot.
- Each OSD holds **several thousand volumes**, and each volume's other members are spread across different machines. When one OSD dies, its data is rebuilt by hundreds of other OSDs in parallel, each doing a small share. Repair time is set by the whole cell's bandwidth, not by one replacement disk.
- A repair commits by bumping the volume's **generation number** and updating the Replication Table, so stale OSDs that come back can't be mistaken for current members.

The general lesson: wide, random placement turns a single-disk rebuild (hours to days for a 20 TB drive) into a fleet-wide trickle that finishes quickly. The same idea appears in Ceph's CRUSH placement and in most large blob stores.

## 6. Verify everything: Pocket Watch

The most distinctive part of Magic Pocket is how much effort goes into **checking** that data is still there. James Cowling's 2016 post "Pocket watch" describes six independent verifiers, and says that over half of the system's disk and database workload is internal verification traffic:

- **Cross-zone Verifier.** Sits outside Magic Pocket, walks the File Journal (the file metadata) and checks that every block every user file needs exists in every zone it should.
- **Storage Watcher.** A black-box end-to-end checker, deliberately written by someone who didn't build the storage system. It samples 1% of written blocks, queues their hashes in Kafka, and checks that each can be fetched after one minute, one hour, one day, one week and one month.
- **Metadata Scanner.** Scans the Block Index at about a million blocks per second, works out which storage nodes should hold each block, and asks them to confirm. A full pass over "many hundreds of billions of blocks" takes about a week.
- **Disk Scrubber.** Runs continuously on every storage node, reading every bit and checking it against checksums. It catches bad sectors, silent corruption and bit flips, and schedules re-replication. Each disk is swept every one to two weeks, with recently written areas checked more often.
- **Trash Inspector.** Before any extent is actually deleted, checks that every block in it was either safely moved elsewhere or genuinely marked for deletion. Even then, a passing extent stays on disk one more day.
- **Extent Referee.** Watches every filesystem move or unlink on storage nodes and alerts if any doesn't match both a successful trash inspection and an explicit instruction from the Master.

The pattern is **independent checks at every layer**, each designed to catch a different class of bug: metadata pointing at nothing, data rotting on disk, a deletion bug removing live data, a cross-zone replication gap. The Storage Watcher being written by an outsider is a nice touch: it encodes the system's contract rather than its implementation, so it won't share its authors' blind spots. Spending more than half your I/O on verification sounds extravagant until you compare it with losing customer files.

## 7. Hardware: dense boxes and shingled drives

Owning the hardware was part of the point, and Dropbox has pushed density hard.

**SMR drives.** Shingled magnetic recording overlaps tracks like roof shingles, because a drive's read head can resolve narrower tracks than its write head can write without disturbing neighbours. That gives about 20% more capacity than conventional drives, but writes must be mostly sequential within large zones; rewriting a sector in the middle means rewriting everything after it. For most databases that's a deal-breaker. For an append-only, immutable block store it's nearly free: Magic Pocket writes extents sequentially and never modifies them.

Dropbox began deploying SMR in 2017, starting with 14 TB drives. Eric Shobe's 2023 retrospective says about 25% of the fleet was SMR in 2019, and by 2023 about 90% of the HDD fleet was SMR-capable, with 18 TB and 20 TB models. Other figures from that post: terabytes per watt improved about 5 to 6x since the first 4 TB-drive deployment; the 18 and 20 TB drives use about 0.30 W/TB idle; one high-density drive replaces four or five 4 TB drives; and the sixth-generation server needs five fewer megawatts and a third of the rack space per exabyte compared with the fourth generation. The post looks ahead to HAMR drives of 50 TB and beyond.

**Removing the SSD cache.** When SMR arrived, Dropbox put an SSD in each storage host as a write-back cache: writes were acknowledged once on SSD, then flushed sequentially to SMR. By 2020-2021, with 14 to 20 TB drives and 100-plus disks per host, the single SSD had become the bottleneck: even an NVMe SSD at roughly 15 to 20 Gbps couldn't keep up with hundreds of disks. A 2020 incident in which many SSDs hit their write-endurance limits at once triggered a large wave of repairs, and the SSD was a single point of failure per host.

Starting from a 2021 Hack Week project, the team wrote live data straight to SMR. They changed the extent format to store block metadata inline with the data, so an in-memory index could be rebuilt from disk at startup, and dropped the SSD read cache for recent blocks. Rollout finished in early 2022. Load tests showed write throughput up 2 to 2.5x at peak and p95 write latency 15 to 20% better; in production, fleet-wide write throughput rose 15 to 20% with no extra machines, and 8 to 10 SSD failures a month disappeared. The cost was slightly slower reads of very recent blocks and a 10 to 15% increase in last-mile disk write latency at average load, about 2% end to end. It's a good example of a component that was right when it was added and wrong five years later, because the surrounding hardware changed.

## 8. The cold tier: erasure coding across regions

Warm data is stored in two zones, each with its own internal redundancy: total overhead is **2 × the in-region replication factor**. Preslav Le's 2019 post describes the cold tier, built for blocks that are rarely read.

Instead of a full copy in each of two regions, each cold block is split into **two fragments plus an XOR parity fragment**, and the three pieces go to three different regions. Any two of the three reconstruct the block, so losing a whole region still loses nothing. The overhead becomes **1.5 × the in-region factor**, a **25% reduction** in disk use. With four regions and a 3+1 scheme, the estimate is 33%. As a rough worked example (my arithmetic, combining the 2019 cold-tier scheme with the 6+3 coding from the 2023 talk), warm data at 2 × 1.5 = 3x raw overhead drops to 1.5 × 1.5 = 2.25x when cold.

The interesting part is latency. A cold read sends requests to all three regions and uses the **first two responses**. At the median and most percentiles, cold reads were about one cross-region round trip slower than warm reads, as you'd expect. At the 99th percentile, cold reads were *faster*, because asking three regions and taking the first two works like a hedged request, while the warm tier's retry logic waited for one region to fail before asking the other. Dropbox then changed the warm tier to optimistically query the second region too. The cold tier accidentally taught the warm tier about tail latency.

## 9. Compaction, and an incident in 2026

Immutability makes writes and replication simple but pushes the complexity into **space reclamation**. When users delete files, blocks become garbage, but volumes are fixed-size and immutable once closed, so a volume with 10% live data still occupies its full allocation: about ten times the space the data needs. Compaction copies live blocks from sparse volumes into new ones so the old ones can be freed.

Dropbox's April 2026 post describes what happened when that balance slipped. A new service called **Live Coder**, which erasure codes data on the fly, rolled out to new regions over several months and produced badly under-filled volumes; in the worst cases less than 5% of allocated capacity held live data. The problem went unnoticed for weeks, and the existing compaction strategy, which packs a few sparse "donor" volumes into a mostly full host, reclaimed less than one volume per run on average and couldn't keep up with the long tail.

The fix was three layered strategies: the existing one for steady state; a second that uses bounded dynamic programming to find groups of under-half-full volumes that together nearly fill a new one (30 to 50% lower compaction overhead than the baseline in a week-long comparison); and a third that streams live blocks from the sparsest volumes back through Live Coder, which is fastest but rewrites more metadata. A control loop now adjusts eligibility thresholds from fleet signals instead of manual tuning, compaction is rate-limited and kept within cells, and new metrics warn when fill levels drift. Dropbox reports overhead ended up below the previous baseline.

The lesson is general: **in an immutable store, storage efficiency is a continuous process, not a property**, and it needs its own monitoring. A change in one component (how volumes are filled) quietly broke an assumption in another (how fast compaction must run), and nothing alerted because nothing was technically failing.

## 10. How it compares

- **Amazon S3** is the system Magic Pocket replaced. S3 must support arbitrary keys, overwrites, versioning, lifecycle rules and millions of customers. Magic Pocket serves one customer with one access pattern, which is why it could be simpler and cheaper per byte, and also why "build your own S3" rarely makes sense for others.
- **Facebook's Haystack and f4** are the closest relatives: Haystack (2010) packed photos into large append-only volumes to reduce metadata I/O, and f4 (2014) moved "warm" blobs to erasure-coded storage with cross-datacentre XOR, very close to Magic Pocket's cold tier.
- **Ceph** and other general-purpose distributed storage systems compute placement (CRUSH) instead of looking it up. Magic Pocket looks it up in MySQL, which is simpler to reason about and easy to change, at the cost of running the index.
- **GFS/Colossus and HDFS** share the split between a metadata service and dumb data nodes, but are file systems with appends and directories. Magic Pocket's content addressing removes most of that complexity.

## 11. Lessons for your own systems

1. **Design around immutability when you can.** Content-addressed, write-once data makes retries, replication, caching, deduplication and verification simple. The cost moves to garbage collection and compaction, which you must budget for.
2. **Keep the control plane off the data path.** The cell Master can be restarted or slow without stopping puts and gets. The same principle helps in any system with a coordinator.
3. **Cells cap the blast radius and give you a scaling ceiling you can see.** Add capacity by adding cells, not by growing one.
4. **Use boring technology where you can.** The Block Index and Replication Table are sharded MySQL. Dropbox spent its novelty budget on the storage nodes and hardware, not on a new metadata database.
5. **Durability is repair speed.** Spread data widely so many machines share each rebuild, and trigger repair quickly.
6. **Verify at every layer, independently.** Over half of Magic Pocket's workload is checking itself. Have someone outside the team write the end-to-end checker.
7. **Migrate with a long parallel run.** Months of dark launch and dual storage found bugs while S3 was still the source of truth.
8. **Revisit old decisions when hardware changes.** The SSD cache was right in 2017 and a bottleneck by 2021.
9. **Monitor efficiency, not just failures.** The 2026 fill-level problem broke nothing visible for weeks.

The InfoQ summary of the 2022 QCon talk boils the team's philosophy down to four phrases: protect and verify; it's okay to move slowly at scale; keep things simple; prepare for the worst.

## Key takeaways

- Dropbox moved from about 40 PB (2012) to about 500 PB (2016) and served 90% of it from Magic Pocket by 7 October 2015, after a 2014 dark launch and a February 2015 cutover. It now holds exabytes on over 600,000 drives.
- Files become encrypted, compressed blocks of up to 4 MB named by SHA-256; blocks go into 1 GB buckets on volumes, replicated while open and erasure coded (Reed-Solomon 6+3 per the 2023 talk) once closed.
- Each block lives in at least two of three US zones; zones are split into cells (about 50 PB raw in 2016) with their own Replication Table and Master, which stays off the data path. The Block Index is sharded MySQL.
- Puts fsync on every OSD before the index entry is written, and failed puts simply retry elsewhere. Gets usually read a whole block from one OSD.
- Repair starts after 15 minutes offline and is spread across hundreds of OSDs; the target is over twelve nines of durability.
- Six independent verifiers (cross-zone, Storage Watcher, Metadata Scanner, Disk Scrubber, Trash Inspector, Extent Referee) account for over half the disk and database workload.
- About 90% of the HDD fleet is SMR. Removing the per-host SSD cache raised fleet write throughput 15 to 20%. The cold tier's 2+1 cross-region scheme saves 25% and improved p99 by acting like a hedged read.
- Compaction is a continuous process; a 2026 incident with under-filled volumes led to three layered compaction strategies and fill-level monitoring.

## Discussion questions

1. Which data in your systems is effectively immutable (uploads, events, logs, build artefacts)? What would get simpler if you stored it content-addressed, and what would you need to build for deletion and compaction?
2. Magic Pocket keeps its cell Master off the request path. Which coordinator, leader or config service in your architecture sits on the request path today, and what happens to traffic when it's slow?
3. Dropbox spends more than half its storage I/O on verification. What independent checks exist today that would detect silent data loss in your most important datastore, and who wrote them?
4. The cold tier's "ask three regions, use the first two" read improved p99. Where could a hedged or redundant request cut tail latency in your systems, and what would it cost in extra load?
5. At what scale and growth rate would it make sense for your organisation to run its own storage instead of a cloud object store? What else besides the storage bill would you need to count?

## Sources

- Akhil Gupta, Dropbox Tech post announcing Magic Pocket, March 2016 (motivation, migration timeline, data volumes, durability and availability targets). https://dropbox.tech/infrastructure/magic-pocket-infrastructure
- James Cowling, "Inside the Magic Pocket", Dropbox Tech, May 2016 (data model, zones, cells, components, put/get paths, repair). https://dropbox.tech/infrastructure/inside-the-magic-pocket
- James Cowling, "Pocket watch: Verifying exabytes of data", Dropbox Tech, July 2016. https://dropbox.tech/infrastructure/pocket-watch
- Preslav Le, "How we optimized Magic Pocket for cold storage", Dropbox Tech, May 2019. https://dropbox.tech/infrastructure/how-we-optimized-magic-pocket-for-cold-storage
- Ankur Kulshrestha, Rajat Goel, Sandeep Ummadi, "Increasing Magic Pocket write throughput by removing our SSD cache disks", Dropbox Tech, December 2022. https://dropbox.tech/infrastructure/increasing-magic-pocket-write-throughput-by-removing-our-ssd-cache-disks
- Eric Shobe, "Four years of SMR storage: what we love and what's next", Dropbox Tech, March 2023. https://dropbox.tech/infrastructure/four-years-of-smr-storage-what-we-love-and-whats-next
- "Improving storage efficiency in Magic Pocket, our immutable blob store", Dropbox Tech, April 2026. https://dropbox.tech/infrastructure/improving-storage-efficiency-in-magic-pocket-our-immutable-blob-store
- Facundo Agriel, InfoQ article on Magic Pocket, May 2023, based on a QCon San Francisco 2022 talk (drive count, durability, RS 6+3, access patterns, repair rates, lessons). https://www.infoq.com/articles/dropbox-magic-pocket-exabyte-storage
- Sandeep Ummadi and Eric Shobe, "Scaling Magic Pocket to Exabyte Scale", SNIA SDC 2024 slides.
- Doug Beaver et al., "Finding a Needle in Haystack: Facebook's Photo Storage", OSDI 2010; Subramanian Muralidhar et al., "f4: Facebook's Warm BLOB Storage System", OSDI 2014.
- Earlier readings on this site: consistent hashing and partitioning, WAL and crash recovery, LSM trees, resilience patterns, cell-based architecture.

*Verification note: the migration dates and volumes, data model, component roles, put/get paths, repair trigger, verifier designs and rates, cold-tier scheme and latency findings, SSD-cache removal results, SMR fleet and power figures, the 2026 compaction incident, and the InfoQ figures (drive count, twelve nines, RS 6+3, access patterns, repair rate) were checked against the cited posts today. The 3x versus 2.25x overhead example is my arithmetic combining two posts from different years. The descriptions of SMR mechanics, locally repairable codes, Haystack/f4, Ceph and GFS, and the lessons in section 11 are my synthesis rather than claims from Dropbox's posts.*
