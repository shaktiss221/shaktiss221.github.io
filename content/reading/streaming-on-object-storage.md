---
title: "Streaming on object storage: tiered storage, Pulsar and diskless Kafka"
date: 2026-12-06
summary: Why message logs are moving from broker disks into S3-style object storage, and what that changes. Covers the cost structure of running Kafka in the cloud (storage, replication, cross-zone traffic), coupling of compute and storage and its operational pain, Kafka tiered storage (KIP-405, production-ready in 3.9), Apache Pulsar's brokers plus BookKeeper design, WarpStream and other S3-native systems, diskless topics (KIP-1150, accepted March 2026) with a batch coordinator, the latency and request-cost trade-offs, effects on ordering, transactions and consumers, and how to choose.
tags: messaging, infrastructure
daily: true
---

Kafka was designed in 2010 for LinkedIn's data centers, where disks were cheap, network traffic between racks was free, and servers lived for years. Its design follows from that: each partition is a log stored on a broker's local disk, and durability comes from copying every byte to two or three other brokers. In a public cloud, the same design runs into a different cost structure. Disks attached to instances are expensive per gigabyte compared with object storage, brokers are coupled to the data on them so scaling or replacing one means copying terabytes, and, most surprisingly, the network traffic between availability zones that replication depends on is billed per gigabyte. For high-throughput clusters, that cross-zone traffic can cost more than the servers. The response over the last few years has been to move the log, partly or entirely, into object storage like S3: first with **tiered storage**, then with systems like **Apache Pulsar** that separated serving from storage from the start, and most recently with **"diskless"** designs in which brokers keep no durable state at all. This reading covers why the shift is happening, how each design works, and what you give up.

## 1. Where the money goes in a cloud Kafka cluster

Recall the basic Kafka write path (covered in the Kafka internals reading): a producer sends a batch to the partition's **leader**, the leader appends it to its local log, **followers** fetch and append it too, and once enough in-sync replicas have it (`acks=all`, `min.insync.replicas`), the write is acknowledged. Consumers fetch from the leader (or, with KIP-392, from a follower in the same rack).

For durability across zone failures, the three replicas sit in three different availability zones. On the major clouds, data transferred between zones in the same region is charged in each direction. Aiven's guide to diskless Kafka puts it at **up to $0.02 per GB each direction** and points out that a typical cluster pays it on up to **four paths** for each byte:

1. producer to the leader, when the producer is in a different zone (two thirds of the time with three zones and random placement);
2. leader to the first follower;
3. leader to the second follower;
4. leader to a consumer in another zone (avoidable with follower fetching).

A cluster ingesting 1 GB/s produces several petabytes of cross-zone traffic a month. At a few cents a gigabyte, that's a bill in the hundreds of thousands of dollars a year, before paying for instances or disks.

Storage adds to it. Three replicas on block storage (EBS or similar) cost several times more per gigabyte than one copy in S3, which is itself replicated across zones by the provider. And retention multiplies it: keeping a week of data at 1 GB/s means about 600 TB of raw data, or 1.8 PB with three replicas.

## 2. The operational cost of coupling compute and storage

The second problem is operational. In classic Kafka, a broker *is* its data:

- **Scaling out** means adding brokers and **moving partitions** onto them, which copies their full logs over the network. Rebalancing a large cluster can take hours or days and competes with production traffic.
- **Replacing a failed broker** means re-replicating everything it held.
- **Uneven load** (hot partitions on one broker) is fixed by moving data.
- **Retention is limited by disk.** Keeping months of data for replay or new consumers means buying lots of expensive disk, so most clusters keep days, and long-term history is copied to a data lake separately.

The underlying issue is that storage and compute scale differently. A cluster may need more CPU at peak and far more storage for retention, but each broker bundles both. Databases went through the same shift a decade ago (Snowflake, Aurora, and the lakehouse designs from the Parquet and Iceberg reading), and messaging is now following.

## 3. Kafka tiered storage (KIP-405)

The first step was to keep the **recent** part of each partition on local disk and move **older segments** to object storage. This is **KIP-405**, first drafted in December 2018, accepted in February 2021, available as early access in Kafka 3.6, and declared **production-ready in Kafka 3.9** (November 2024).

How it works:

- A partition's log is a sequence of **segments** (files). Once a segment is closed (it's no longer the active one being appended to), the leader copies it to a **remote storage** backend (S3, GCS, Azure Blob, HDFS) through a pluggable `RemoteStorageManager`.
- Metadata about which segments are remote is stored in an internal topic through a `RemoteLogMetadataManager`.
- Two retention settings apply: **local retention** (`local.retention.ms` / `local.retention.bytes`), how long segments stay on disk, and the normal **total retention**, how long they're kept at all.
- Consumers reading recent data are served from local disk as before. Consumers reading old data (a new consumer group replaying from the beginning, a backfill) are served by the broker fetching from remote storage.

What it gives you:

- **Much cheaper long retention**, since the bulk of the data is a single copy in object storage.
- **Smaller local disks** and **faster rebalancing and recovery**, since moving a partition only copies its local tail.
- **Isolation** between catch-up reads and live traffic is partly improved, since historical reads don't thrash the page cache with old data in the same way (though they still go through the broker).

What it doesn't change: the **hot path is unchanged**. Producers still write to a leader, followers still replicate across zones, and cross-zone traffic for recent data is the same. Tiered storage solves the retention and elasticity problems, not the network bill. It also has limits worth checking for your version, such as restrictions with compacted topics.

## 4. Apache Pulsar: separate layers from the start

**Apache Pulsar**, created at Yahoo and open-sourced in 2016, took a different approach from the beginning: **brokers don't own data.**

- **Brokers** are stateless serving nodes. They handle producer and consumer connections, own topics for a while, and cache recent data.
- **Apache BookKeeper** stores the data. A topic's log is a series of **ledgers**, each written to a set of storage nodes called **bookies**.
- Metadata lives in ZooKeeper or another metadata store.

When writing a ledger, BookKeeper uses three numbers: an **ensemble** size (how many bookies the ledger is striped across), a **write quorum** (how many bookies each entry is written to) and an **ack quorum** (how many must confirm before the write is acknowledged). For example, ensemble 5, write quorum 3, ack quorum 2. Because entries are striped across bookies and each ledger is relatively short-lived, a topic's data is spread over many nodes, and adding bookies adds capacity immediately without rebalancing old data.

Pulsar's design delivers some of the benefits that Kafka gained later: brokers can be added or replaced without moving data, a topic can move to another broker in seconds, and Pulsar added **tiered storage** to object storage early (offloading old ledgers to S3). It also has built-in multi-tenancy, geo-replication and both streaming and queue-style subscriptions (shared, key-shared, failover), which suits some use cases better than Kafka's partition-per-consumer model.

The costs: Pulsar has more moving parts (brokers, bookies, metadata store) to operate and tune, its ecosystem is smaller than Kafka's, and BookKeeper still replicates writes across zones, so the cross-zone traffic problem remains. Pulsar shows that separating serving from storage solves elasticity, but replication between storage nodes still costs network.

## 5. S3-native streaming: WarpStream and friends

The more radical idea is to make the object store the **only** durable storage, so that durability comes from S3's own replication (which is free to the user across zones) instead of broker-to-broker copying.

**WarpStream**, launched in 2023 by Richard Artoul and Ryan Worl, built a Kafka-protocol-compatible system on this idea. Its "agents" are stateless: they accept produce requests, buffer data from **many partitions together** for a short time, write it to object storage as one file, and then commit the metadata (which offsets of which partitions are in which file) to a separate metadata service. Consumers read through agents, which fetch file ranges from object storage and cache them. With no local state, agents can be scaled, replaced and run in any zone, and producers and consumers can talk to agents in their own zone, avoiding cross-zone charges entirely. **Confluent acquired WarpStream in September 2024**, offering it as a bring-your-own-cloud option, and Confluent's own cloud service had already been moving towards object-storage-based designs. Other systems in the same space include AutoMQ, Bufstream, and Redpanda's and StreamNative's object-storage-based offerings.

The trick that makes this affordable is **batching across partitions**. Object stores charge per request (PUT and GET), and an S3 PUT takes tens of milliseconds or more. Writing one object per partition per batch would be slow and expensive. Writing one object per broker every few hundred milliseconds, containing data for hundreds of partitions, keeps request costs low. The flip side is that a consumer reading one partition needs to read byte ranges from many objects, which is why these systems rely on caching and background **compaction** that rewrites small multi-partition objects into larger, per-partition ones.

## 6. Diskless topics in Apache Kafka (KIP-1150)

In April 2025, Aiven proposed bringing this design into Apache Kafka itself as **KIP-1150: Diskless Topics**. After a year of discussion, including competing proposals (KIP-1176 for tiering the active segment, and KIP-1183 for unified shared storage, whose authors withdrew in favor of KIP-1150), the vote **passed on March 2, 2026**. It's an umbrella KIP; the detailed design is split into follow-ups including **KIP-1163 (Diskless Core)**, **KIP-1164 (the batch/diskless coordinator)** and **KIP-1165 (object compaction)**.

The design, as described in Aiven's guide:

- A topic can be created as **diskless**. Classic topics remain available in the same cluster, so you choose per topic.
- Any broker can accept writes for a diskless partition; there's no single leader holding the data. Brokers buffer produced batches and upload them as **shared objects** containing data for many partitions, sized at a few megabytes (smaller objects lower latency but increase request costs; larger ones do the opposite).
- After uploading, the broker sends the object ID and byte ranges to a **batch coordinator**, which acts as a centralized, order-preserving sequencer: it assigns the **offsets** for each partition's batches. Only after that is the produce request acknowledged.
- Reads find the relevant objects through the coordinator's metadata, and brokers cache data so repeated reads don't go to object storage each time. Aiven's guide estimates around **100 ms** for cold reads from object storage and **under 20 ms** for cached reads.
- **Object compaction** later rewrites the small shared objects into larger per-partition segments for efficient historical reads.

Combined with rack-aware producer partitioning and consumers reading in their own zone, the aim is to remove almost all cross-zone data transfer. Aiven claims cost reductions of **up to 80%** for suitable workloads. The KIP doesn't set a release date, and some features (Aiven mentions exactly-once semantics) will follow in later KIPs.

<!--diagram:kafka-storage-1206-->

## 7. What you trade away

Object-storage-based streaming isn't free. The trade-offs:

- **Higher produce latency.** A write isn't acknowledged until it's in object storage and sequenced. With S3 Standard, that typically means hundreds of milliseconds end to end, compared with single-digit milliseconds for classic Kafka on local disks. Lower-latency storage classes (such as S3 Express One Zone) and smaller objects can reduce this, at higher cost. For logging, analytics, CDC to a lake and most event pipelines, a few hundred milliseconds don't matter. For request-response patterns built on Kafka, or trading and gaming systems, they do.
- **Request costs.** Object stores bill per request. Throughput that's too low to fill objects efficiently, or many consumers reading small ranges, can make request costs significant. These designs favor high-throughput topics.
- **A new critical component.** The coordinator or metadata service is on every write path. It must be highly available and fast, and its design determines ordering guarantees and throughput limits.
- **Feature gaps.** Transactions, exactly-once semantics, compacted topics and some admin operations depend on assumptions about leaders and local logs, so they're often added later or work differently.
- **Dependence on the provider's object store**, its consistency model and its availability. S3 has been strongly consistent since 2020, which these designs rely on.

The trade-off also has a clear upside beyond cost: **elasticity**. When brokers are stateless, you can autoscale them like web servers, replace them freely and run them in the same zone as your producers and consumers. Long retention becomes nearly free, which makes Kafka more usable as a system of record and as a source for lakehouse tables (several vendors now expose topics directly as Iceberg tables).

## 8. How to choose

A practical way to think about it:

- **Classic Kafka (with KRaft)** remains the right choice for **low-latency** topics, moderate volumes where cross-zone costs are small, on-premises deployments, and workloads that need every Kafka feature today.
- **Tiered storage** is the easy win for **long retention** and faster operations, with no change to latency or clients. If you run Kafka 3.9 or later and keep more than a few days of data, it's worth evaluating.
- **Diskless or S3-native systems** fit **high-throughput, latency-tolerant** topics in the cloud: logs, metrics, clickstreams, CDC feeds into a lake. Because KIP-1150 allows diskless and classic topics side by side, the likely pattern is mixing them in one cluster, not choosing one design for everything.
- **Pulsar** fits when you want its feature set (built-in multi-tenancy, geo-replication, queue-style subscriptions) and can operate its components.

Before switching, measure: per-topic throughput and latency requirements, cross-zone traffic in your cloud bill, retention needs, and consumer patterns (many small consumers reading cold data can be expensive on object storage).

## Key takeaways

- Kafka's design assumed cheap disks and free networks. In the cloud, **cross-zone replication traffic** (up to **$0.02/GB each direction**, paid on up to **four paths** per byte) and replicated block storage dominate cost.
- Coupling data to brokers makes **scaling, rebalancing and recovery** slow, and limits retention.
- **Tiered storage (KIP-405)**, production-ready in **Kafka 3.9**, moves closed segments to object storage: cheaper retention and faster operations, but the **hot path and its cross-zone traffic are unchanged**.
- **Pulsar** separates stateless brokers from **BookKeeper** storage (ensemble, write quorum, ack quorum), giving elasticity, but storage-node replication still crosses zones.
- **S3-native systems** like **WarpStream** (acquired by Confluent, **September 2024**) use stateless agents, batch many partitions into each object and commit offsets in a metadata service, relying on the object store for durability.
- **KIP-1150 diskless topics** (accepted **March 2, 2026**) bring that design to Apache Kafka with a **batch coordinator** that sequences offsets, **object compaction**, and per-topic choice; Aiven claims up to **80%** cost savings.
- The trade-offs are **higher produce latency** (hundreds of ms), **per-request costs**, a **critical coordinator**, and **feature gaps** such as exactly-once at first. Choose per topic.

## Discussion questions

1. Look at your cloud bill: how much of your streaming cost is cross-zone traffic, and how much is storage? Which design change would affect it most?
2. Which of your topics could tolerate 300-500 ms of produce latency, and which couldn't?
3. If retention were nearly free, would you keep months of events in Kafka? What new uses would that enable, and what risks (privacy, schema evolution) would it create?
4. What happens to a diskless cluster if the batch coordinator becomes slow? How would you design it to fail safely?
5. When would Pulsar's queue-style subscriptions be a better fit than Kafka consumer groups or share groups?
6. How would you migrate a high-volume topic from classic to diskless storage without disrupting consumers?

## Sources

- Aiven, ["The Hitchhiker's guide to Diskless Kafka"](https://aiven.io/blog/guide-diskless-apache-kafka-kip-1150), April 2025, and ["KIP-1150 Accepted, and the Road Ahead"](https://aiven.io/blog/kip-1150-accepted-and-the-road-ahead), March 2026
- Apache Kafka, [KIP-1150: Diskless Topics](https://cwiki.apache.org/confluence/display/KAFKA/KIP-1150:+Diskless+Topics), KIP-1163, KIP-1164, KIP-1165; KIP-405: Kafka Tiered Storage
- Apache Kafka, ["Apache Kafka 3.9.0 Release Announcement"](https://kafka.apache.org/blog/2024/11/06/apache-kafka-3.9.0-release-announcement/), November 2024, and [tiered storage operations docs](https://kafka.apache.org/39/operations/tiered-storage/)
- TechCrunch, ["Confluent acquires streaming data startup WarpStream"](https://techcrunch.com/2024/09/09/confluent-acquires-streaming-data-startup-warpstream/), September 2024; WarpStream architecture documentation and blog
- Apache Pulsar and Apache BookKeeper documentation (architecture, ledgers, ensemble/write/ack quorum, tiered storage)
- KIP-392: Allow consumers to fetch from closest replica
- J. Kreps, N. Narkhede, J. Rao, "Kafka: a Distributed Messaging System for Log Processing", NetDB 2011
- AWS, Amazon S3 strong read-after-write consistency announcement (December 2020); AWS data transfer pricing pages

*Note on verification: the KIP-1150 timeline and related KIPs, Aiven's cross-zone cost figures, coordinator design, object sizing and read latencies and 80% claim, Kafka 3.9's tiered storage status, and the WarpStream acquisition details were read from the linked pages today. KIP-405 details (local retention settings, plugin interfaces, compacted-topic limits), WarpStream's internal design, Pulsar/BookKeeper internals, produce latency ranges for S3-based systems, and the other vendors mentioned come from documentation as I know it and weren't re-fetched. The 1 GB/s cost and storage figures are illustrative arithmetic.*
