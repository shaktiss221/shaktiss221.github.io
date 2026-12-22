---
title: "Consistency models and isolation levels, without the hand-waving"
date: 2026-12-22
summary: What "consistent" actually promises, from linearizability down to eventual consistency, and from serializable down to read committed. Covers histories and real-time order, linearizability and why it costs a quorum round trip, sequential and causal consistency, Bayou's session guarantees (read your writes, monotonic reads), eventual consistency and quorums, the ANSI isolation levels and Berenson's critique, the anomalies that matter in practice (lost update, write skew, read skew), what real databases ship by default (Bailis's survey, Postgres, MySQL, Oracle, the Jepsen Postgres 12.3 finding), strict serializability, what S3 and DynamoDB promise, availability classes from the Jepsen map, and patterns for getting the guarantee you need per operation.
tags: distributed systems, databases
daily: true
---

"Is it consistent?" is one of the least useful questions in backend engineering, because the word means at least three different things. In ACID, C means the database enforces your invariants. In CAP, C means linearizability, a precise property of single objects under concurrency. And in everyday talk about replicas and caches, "consistent" loosely means "I see what I just wrote." The precise vocabulary exists, and it has been around for decades: Lamport defined sequential consistency in 1979, Herlihy and Wing defined linearizability in 1990, the SQL standard defined isolation levels in 1992, and Berenson and colleagues showed in 1995 that those definitions missed important anomalies. Most bugs in this area come from assuming a stronger model than the system actually provides. This reading builds the map of models, explains what each one rules out and what it costs, and ends with patterns for getting the guarantee you actually need, operation by operation.

## 1. Histories, observers and the two families

A consistency model is a set of allowed **histories**. A history is a record of operations as clients saw them: each operation has an invocation time, a completion time, inputs and the value returned. A model says which histories are legal. "Stronger" means fewer legal histories, so fewer surprises for the application, and usually more coordination for the system.

Two families of models grew up separately and only later met:

- **Single-object models** come from distributed systems and multiprocessor memory: what happens when many clients read and write one register, key or document? Linearizability, sequential consistency, causal consistency and the session guarantees live here.
- **Transactional models** come from databases: what happens when transactions touch many objects at once? Serializability, snapshot isolation, repeatable read and read committed live here.

The interesting place is where they meet. **Strict serializability** is both: transactions appear to happen one at a time, in an order consistent with real time. It's the strongest model in common use, and the top node of the diagram below.

<!--diagram:consistency-map-1222-->

The bands in the diagram come from the Jepsen consistency map and from Bailis et al.'s 2014 paper on highly available transactions. They answer the practical question: **if the network partitions, can every replica keep answering?** Models in the top band can't be "totally available": some nodes must refuse or block. The middle band (causal, PRAM, read your writes) can stay available only if each client sticks to the same replica. The bottom band can be served by any replica that's reachable at all.

## 2. Linearizability: one copy, in real time

**Linearizability** (Herlihy and Wing, 1990) says every operation appears to take effect atomically at some instant between its invocation and its completion, and the order of those instants is consistent with real time. If write A completes before read B begins, B must see A or something later. The system behaves as if there were a single copy of the data, even though there are several replicas.

This is what you need whenever correctness depends on everyone agreeing on "the current value":

- **Compare-and-set and locks.** A lock service or leader election that isn't linearizable can grant the same lock twice.
- **Uniqueness constraints.** "Username must be unique" requires that two concurrent sign-ups can't both see "not taken."
- **Cross-channel timing.** A user uploads a photo, then a message queue tells a worker to resize it. If the worker reads from a replica that hasn't seen the upload yet, it finds nothing. The queue created a real-time ordering the storage didn't respect.

Linearizability has two well-known costs. First, **availability**: Gilbert and Lynch's 2002 proof of the CAP conjecture shows a linearizable register can't keep accepting both reads and writes on both sides of a network partition. Second, **latency**: even without partitions, every operation needs to talk to a quorum or to a leader that knows it's still the leader. That's why Raft-based systems have special read paths (ReadIndex or leader leases) and why "read from the closest replica" is never linearizable on its own. Attiya and Welch showed in 1994 that the latency cost is fundamental: a linearizable read or write must take time proportional to network delay, whereas sequential consistency can make one of the two operations local.

A useful mental test: **would a stale read be a correctness bug or just a slightly old page?** If it's a bug, you probably need linearizability for that operation, not for the whole system.

## 3. Weaker single-object models: sequential, causal and session guarantees

**Sequential consistency** (Lamport, 1979) keeps the "single order that every client agrees on" but drops real time. Each client's operations appear in program order, but the global order can place a completed write after a later read. In practice you see it in CPU memory models and in systems like ZooKeeper, whose reads may be served by a follower that is behind but never goes backwards for a given client.

**Causal consistency** drops the single global order too. It only requires that operations that are causally related appear in that order to everyone: if I read your comment and then reply, nobody sees my reply without your comment. Concurrent, unrelated operations can be seen in different orders by different clients. Causal consistency is attractive because it's the strongest model known to be achievable while staying (sticky) available under partitions, and it matches what humans notice. Research systems such as COPS and Eiger implemented it, and MongoDB offers causally consistent sessions.

Underneath causal sit the four **session guarantees** from the Bayou project (Terry et al., 1994). They're the most practically useful vocabulary in this whole field, because they describe exactly the bugs users report:

- **Read your writes.** After I update my profile, I see the update. Violated when the write goes to the primary and the next read hits a lagging replica or cache.
- **Monotonic reads.** Once I've seen a value, I don't later see an older one. Violated when successive requests are load-balanced across replicas at different lag: the comment count goes 12, 14, 12.
- **Monotonic writes.** My writes are applied in the order I made them. Violated when a retry of an old write lands after a newer one.
- **Writes follow reads.** If I write after reading something, my write is ordered after what I read. Violated when a reply is visible on a replica that doesn't yet have the message it replies to.

The PRAM model is read-your-writes plus monotonic reads and writes. Causal consistency adds writes-follow-reads. The Jepsen map is explicit that read your writes and everything above it can be at most sticky available: if my session jumps to a replica that hasn't heard of my write, that replica must either wait or refuse.

## 4. Eventual consistency and quorums

**Eventual consistency**, popularised by Werner Vogels's 2008 essay and Amazon's Dynamo paper (2007), promises that if writes stop, all replicas eventually converge to the same value. That's all. It says nothing about how long "eventually" is, what you read in the meantime, or which of two concurrent writes wins. It's a liveness property with no safety property attached, which is why Peter Bailis and others pushed for measuring it ("probabilistically bounded staleness") rather than treating it as a binary.

Dynamo-style stores make the trade-off tunable with **quorums**. With N replicas, a write waits for W acknowledgements and a read queries R replicas. If R + W > N, every read quorum overlaps every write quorum, so a read contacts at least one replica that has the latest acknowledged write. That's often described as "strong consistency," but it isn't linearizable on its own:

- **Sloppy quorums and hinted handoff** let writes land on stand-in nodes during failures, breaking the overlap.
- **Last-write-wins by timestamp** silently drops one of two concurrent writes, and with clock skew can drop the newer one.
- **Partial writes** that reach some replicas but not W leave a value that some reads return and others don't, unless reads do repair and the protocol is carefully designed (as in the ABD algorithm).

Eventual consistency is fine, even ideal, for data where convergence matters more than freshness: view counts, recommendations, shopping-cart contents designed with merge rules, and data types designed to merge (CRDTs, covered in an earlier reading). It's a poor fit wherever an application reads a value and then makes a decision that must not be based on stale data.

## 5. Isolation levels: what the standard says, and what it missed

On the transactional side, the SQL-92 standard defined four isolation levels by the "phenomena" each one forbids:

| Level | Dirty read | Non-repeatable read | Phantom |
|---|---|---|---|
| Read uncommitted | allowed | allowed | allowed |
| Read committed | prevented | allowed | allowed |
| Repeatable read | prevented | prevented | allowed |
| Serializable | prevented | prevented | prevented |

In 1995, Berenson, Bernstein, Gray, Melton and the O'Neils published "A Critique of ANSI SQL Isolation Levels," which showed the definitions were ambiguous (the English phrasing could be read strictly or loosely) and incomplete. Two missing anomalies matter in practice:

- **Lost update.** Two transactions read a counter (10), each adds one, both write 11. One increment disappears. Read committed allows it.
- **Write skew.** Two transactions read overlapping data, make decisions based on it, and write to different rows. The classic example: two doctors are on call, the rule is "at least one must remain," each checks that the other is on call and removes themselves. Both commit; nobody is on call. No row was written twice, so row-level conflict checks don't catch it.

The paper also named **snapshot isolation** (SI), which many databases implemented under other names: each transaction reads from a consistent snapshot taken at its start, and a transaction aborts if it tries to write a row that a concurrent committed transaction already wrote ("first committer wins"). SI prevents dirty reads, non-repeatable reads, the ANSI phantoms and lost updates, but **allows write skew**. It therefore isn't serializable, even though it passes the ANSI phenomena test under the loose reading.

Atul Adya's 1999 thesis replaced phenomena with dependency graphs between transactions, which is how modern tools reason about anomalies. Write-read, write-write and read-write (anti-dependency) edges form a graph; a cycle means the history isn't serializable. The labels G0 (write cycles), G1 (aborted or intermediate reads, and cycles without anti-dependencies) and G2 (cycles that include anti-dependencies) appear in Jepsen reports. Write skew is a G2 cycle.

One more anomaly is worth naming: **read skew**. A transaction reads account A, a transfer moves money from A to B and commits, then the transaction reads B. It sees the money in neither or both places. Read committed allows it; snapshot isolation prevents it. A backup or report that runs at read committed for hours can produce totals that never existed.

## 6. What databases actually give you

The names databases use don't map cleanly onto the theory, and the defaults are weaker than many people assume.

In their 2014 VLDB paper, Bailis et al. surveyed 18 databases as of January 2013. **Only 3 defaulted to serializability** (Actian Ingres, Berkeley DB and VoltDB), and **8 didn't offer it at all**, including Oracle 11g, SAP HANA and MemSQL. Things have improved since, but the default is still usually read committed or something similar:

- **PostgreSQL** defaults to read committed. Its "repeatable read" is actually snapshot isolation, and its "serializable" is **Serializable Snapshot Isolation** (SSI, Ports and Grittner, VLDB 2012), which runs snapshot isolation and tracks read-write dependencies to abort transactions that could form a dangerous structure. Serializable transactions can fail with SQLSTATE 40001 and must be retried.
- **MySQL InnoDB** defaults to repeatable read, but plain reads use a snapshot while `SELECT ... FOR UPDATE` and writes act on the latest committed version, so a transaction can see behaviour that matches neither textbook definition. It offers serializable by turning plain reads into shared-locking reads.
- **Oracle's** "serializable" level is snapshot isolation, so it allows write skew.
- **SQL Server** defaults to locking read committed, with optional snapshot-based levels (`READ_COMMITTED_SNAPSHOT`, `SNAPSHOT`) and a lock-based serializable.

Implementations also have bugs. In June 2020, Jepsen's analysis of PostgreSQL 12.3 found **G2-item anomalies under serializable isolation** during normal operation: six cases in one two-minute test run. The cause, diagnosed by Peter Geoghegan, was that with three concurrent transactions the conflict-detection code could confuse an updating transaction's ID with the one that created a tuple. The bug existed in every supported version and was fixed in the next minor releases. The same analysis pointed out that Postgres's "repeatable read" is snapshot isolation and asked the docs to say so. If a 20-year-old, well-tested database had this bug, testing your own assumptions is worth it.

## 7. Strict serializability and the systems that offer it

Serializability alone doesn't mention real time. A serializable database is allowed to order your transaction before one that committed an hour earlier, as long as some serial order explains the results. In practice single-node databases don't do that, but replicated ones can: a read-only transaction served from a lagging replica can be serializable and still stale.

**Strict serializability** adds the real-time constraint: if transaction T1 commits before T2 starts, T2 is ordered after T1. Google calls it **external consistency** in the Spanner paper, and Spanner achieves it with TrueTime and commit wait, as covered in an earlier reading on this site. FoundationDB, and systems built on deterministic ordering such as Calvin-derived designs, also provide it. CockroachDB provides serializability and handles clock uncertainty with read restarts rather than commit wait, which gives it a weaker real-time guarantee than Spanner's for unrelated transactions.

For most applications, the difference between serializable and strict serializable only shows up across channels: a client commits, tells another client out of band ("done!"), and the second client reads from somewhere that hasn't caught up. That's the same shape as the photo-resize example in section 2, and it's common in microservice architectures where events and reads take different paths.

## 8. What popular managed services promise

Reading the documentation carefully pays off, because the default is often not the strongest option, and the strong option is often limited.

- **Amazon S3** was eventually consistent for overwrites and listings for most of its history: after a PUT, there was a window where the new data was durable but not visible to every GET or LIST. Since **December 2020**, S3 provides strong read-after-write consistency for GET, PUT and LIST, including metadata and tag changes, for all objects in all regions, at no extra cost. Tools such as S3Guard and EMRFS Consistent View existed only to paper over the old behaviour, and are now unnecessary.
- **DynamoDB** reads are **eventually consistent by default**. Setting `ConsistentRead` gives strongly consistent reads on tables and local secondary indexes, at **twice the read cost**, and it's not available on global secondary indexes or streams, which are always eventually consistent. Global tables replicate across regions asynchronously by default (typically within a second); the newer multi-region strong consistency mode replicates writes synchronously so that strongly consistent reads in any replica region return the latest version.
- **Read replicas** for Postgres or MySQL in RDS, Aurora or anywhere else are asynchronous unless configured otherwise. Reading from them is eventual consistency with no bound, though usually milliseconds to seconds.
- **Caches** are the most common source of weak consistency nobody chose. A cache-aside layer in front of a linearizable database gives you, at best, eventual consistency with TTL-bounded staleness, and without care for races (the read-old, write-cache-after-invalidate problem) it gives you permanently stale entries.

The pattern is the same everywhere: the system offers the strong guarantee for some operations and paths, and the weaker one for others. Your application's effective consistency is the weakest model on the path a request actually takes.

## 9. Getting the guarantee you need, per operation

You almost never need one model for the whole system. You need the right model for each operation, and a few patterns cover most cases.

**Read your writes without making everything strong.**

- After a write, route that user's reads to the primary for a short window (a cookie or session flag with a timestamp).
- Return a token after the write (a log sequence number, a commit timestamp, a DynamoDB-style version) and have replicas wait until they've applied at least that position before serving the read. Postgres exposes replay LSNs on replicas; some proxies and ORMs implement this as "causal reads."
- Update the client-side state optimistically from the write response, so the UI doesn't depend on a read at all.

**Monotonic reads.** Pin a session to one replica (sticky load balancing by user ID), or carry the highest-seen version in the session and refuse to serve anything older.

**Prevent lost updates.**

- Use atomic operations in the database: `UPDATE accounts SET balance = balance - 10 WHERE id = ? AND balance >= 10` rather than read-modify-write in the application.
- Use **conditional writes** (compare-and-set): an ETag with `If-Match`, a version column checked in the `WHERE` clause, DynamoDB condition expressions.
- Lock explicitly with `SELECT ... FOR UPDATE` when the logic must run in the application.

**Prevent write skew.**

- Run the transaction at serializable (Postgres SSI, or a lock-based serializable level) and retry on serialization failures.
- **Materialise the conflict**: make the invariant depend on a row that both transactions must write. For on-call, lock a per-shift row; for room booking, insert into a table with a unique or exclusion constraint per time slot.
- Push the invariant into a constraint the database enforces (unique index, exclusion constraint, foreign key).

**Uniqueness and leadership.** Use a linearizable primitive: a unique index on the primary, a consensus-backed store such as etcd, ZooKeeper or Spanner, or a conditional write on a single-leader key. Combine with fencing tokens if a holder can pause (covered in the distributed locks reading).

**Cross-service ordering.** If a consumer must see the producer's write, either include the data in the event, have the consumer read from the primary or wait for a version, or publish the event via an outbox in the same transaction so it can't overtake the write.

**Know your retry story.** Stronger isolation turns some anomalies into errors. Serializable transactions abort, conditional writes fail and leaders refuse stale reads. Code that doesn't retry these correctly, with idempotency for anything with external side effects, just moves the bug.

**Test the assumption.** Jepsen and its checker Elle look for cycles in histories produced under faults. You don't need a full Jepsen setup to benefit: write a property test that runs concurrent transfers or bookings against a real database at your chosen isolation level and checks the invariant afterwards. Write skew and lost updates show up within seconds when they're possible.

## Key takeaways

- "Consistent" means different things in ACID, CAP and casual use. Name the model: linearizable, serializable, snapshot isolation, read your writes.
- Single-object models range from linearizable (real-time single copy) through sequential and causal down to the Bayou session guarantees and eventual consistency.
- Transactional models range from strict serializable through serializable, snapshot isolation and repeatable read down to read committed. Strict serializable is the meeting point of both families.
- Linearizability and anything at or above snapshot isolation or sequential consistency can't stay available in a partition; causal and read your writes need sticky sessions; weaker models can be served by any replica.
- ANSI's phenomena missed lost updates and write skew. Snapshot isolation prevents the first but allows the second. Postgres "repeatable read" and Oracle "serializable" are snapshot isolation.
- Defaults are weak: in 2013 only 3 of 18 surveyed databases defaulted to serializable. Even Postgres's serializable had a G2 bug found by Jepsen in 2020.
- Managed services mix models: S3 has been strongly consistent since December 2020; DynamoDB defaults to eventual reads, charges double for strong ones and can't do them on GSIs.
- Choose per operation: session tokens for read your writes, conditional writes for lost updates, serializable or materialised conflicts for write skew, consensus for uniqueness and leadership, and always a retry plan.

## Discussion questions

1. Think of a bug report in your product where a user "saw old data" or "lost an edit." Which named anomaly was it (stale read, read-your-writes failure, non-monotonic read, lost update, write skew), and which layer caused it: replica, cache, or isolation level?
2. Your service runs on Postgres at the default read committed level. Find one piece of logic that reads a value, decides something, then writes. Is it vulnerable to lost update or write skew? How would you fix it: atomic update, conditional write, `FOR UPDATE`, serializable, or a constraint?
3. A product manager asks for "strong consistency" across regions for a feature. What questions would you ask to find out which model they actually need, and what latency would each answer cost?
4. Why can read your writes be provided with sticky sessions during a partition, but linearizability can't? What happens to a sticky session when its replica fails?
5. Where in your architecture does an event take a different path than the data it describes (for example, a queue message and a database replica)? How do consumers avoid reading before the write is visible?

## Sources

- Jepsen, "Consistency Models" map and model pages (hierarchy and availability classes). https://jepsen.io/consistency/models
- Peter Bailis, Aaron Davidson, Alan Fekete, Ali Ghodsi, Joseph M. Hellerstein, Ion Stoica, "Highly Available Transactions: Virtues and Limitations", VLDB 2014 (database isolation survey, HAT-achievable models, latency measurements). https://www.vldb.org/pvldb/vol7/p181-bailis.pdf
- Kyle Kingsbury, "Jepsen: PostgreSQL 12.3", June 2020. https://jepsen.io/analyses/postgresql-12.3
- Maurice Herlihy and Jeannette Wing, "Linearizability: A Correctness Condition for Concurrent Objects", TOPLAS 1990.
- Leslie Lamport, "How to Make a Multiprocessor Computer That Correctly Executes Multiprocess Programs", IEEE Transactions on Computers, 1979.
- Hal Berenson, Phil Bernstein, Jim Gray, Jim Melton, Elizabeth O'Neil, Patrick O'Neil, "A Critique of ANSI SQL Isolation Levels", SIGMOD 1995.
- Atul Adya, "Weak Consistency: A Generalized Theory and Optimistic Implementations for Distributed Transactions", MIT PhD thesis, 1999.
- Douglas Terry et al., "Session Guarantees for Weakly Consistent Replicated Data", PDIS 1994.
- Seth Gilbert and Nancy Lynch, "Brewer's Conjecture and the Feasibility of Consistent, Available, Partition-Tolerant Web Services", 2002; Hagit Attiya and Jennifer Welch, "Sequential Consistency versus Linearizability", TOCS 1994.
- Werner Vogels, "Eventually Consistent", ACM Queue 2008; DeCandia et al., "Dynamo", SOSP 2007.
- Dan Ports and Kevin Grittner, "Serializable Snapshot Isolation in PostgreSQL", VLDB 2012; PostgreSQL documentation, "Transaction Isolation".
- AWS News Blog, "Amazon S3 Update – Strong Read-After-Write Consistency", December 2020. https://aws.amazon.com/blogs/aws/amazon-s3-update-strong-read-after-write-consistency/
- Amazon DynamoDB Developer Guide, "DynamoDB read consistency". https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.ReadConsistency.html
- Martin Kleppmann, *Designing Data-Intensive Applications*, chapters 5, 7 and 9.
- Earlier readings on this site: Spanner and TrueTime, Raft, CRDTs, Postgres MVCC, distributed locks, caching at scale, replication and failover.

*Verification note: the Jepsen availability classes, the Bailis et al. survey figures and HAT classifications, the Jepsen PostgreSQL 12.3 findings, S3's December 2020 change and DynamoDB's read consistency rules and cost ratio were checked against the sources above today. Definitions and history from the classic papers (Lamport, Herlihy and Wing, Berenson et al., Adya, Terry et al., Gilbert and Lynch, Attiya and Welch), the MySQL, Oracle and SQL Server behaviour, and the CockroachDB comparison are from memory and the cited book rather than re-checked today. The per-operation patterns are my synthesis.*
