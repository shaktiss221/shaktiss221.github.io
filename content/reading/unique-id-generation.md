---
title: "Unique IDs at scale: auto-increment, UUIDs, Snowflake and UUIDv7"
date: 2026-12-14
summary: How to choose identifiers for rows, events and API resources, and why the choice matters for databases, sharding and security. Covers what an ID has to do, auto-increment and its limits, Flickr's ticket servers, random UUIDv4 and collision maths, why random keys hurt B-tree indexes, Twitter's Snowflake and Instagram's in-Postgres variant, clock problems and worker IDs, UUIDv7 under RFC 9562 and Postgres 18's uuidv7(), ULID, KSUID and ObjectId, hot spots in range-partitioned stores, enumeration and information leaks, public versus internal IDs, encodings and prefixed IDs, and a decision guide.
tags: distributed systems, databases, APIs
daily: true
---

Every row, event, order and API resource needs an identifier, and the first one you pick usually stays forever. It ends up in URLs, logs, foreign keys, partner integrations and customer support tickets. Picking it is a small decision with long consequences: the ID scheme decides whether two servers can create records without talking to each other, whether inserts stay fast as tables grow, whether your data can be sharded later, and whether anyone can count your customers by looking at their invoice numbers. The industry has cycled through several answers, from database auto-increment, through Flickr's "ticket servers", random UUIDs and Twitter's Snowflake, to the time-ordered UUIDv7 that was standardised in 2024 and built into Postgres 18 in 2025. This reading explains how each scheme works, what it costs, and how to choose.

## 1. What an ID has to do

Before comparing schemes, it helps to list the properties people actually care about. No scheme has all of them.

1. **Uniqueness.** Within its scope (a table, a whole system, the world), forever, including across backups, restores, merges and migrations.
2. **Generation without coordination.** Can any server, or even a client device, create an ID on its own, or does it need to ask a central authority?
3. **Size.** 8 bytes or 16? IDs are repeated in every index and every foreign key, so size multiplies.
4. **Ordering.** Are IDs roughly sortable by creation time? That makes "newest first" queries, pagination and debugging easier, and it matters a lot for index performance.
5. **Index locality.** Do new IDs land near each other in a B-tree, or scattered across it?
6. **Opacity.** What does an ID reveal: how many records exist, how fast you're growing, when a record was created, which server created it? Can an attacker guess other valid IDs?
7. **Representation.** How does it look in a URL, a JSON payload, a log line or a support call? Does it survive JavaScript's number type?

Different parts of a system weigh these differently. An internal join key cares about size and locality. A public API ID cares about opacity and representation. An event ID in a distributed log cares about coordination-free generation. You don't have to use one scheme for all of them.

## 2. Auto-increment: simple until it isn't

The default in most databases is an integer that the database increments for each insert (`SERIAL` or, better, `GENERATED ... AS IDENTITY` in Postgres; `AUTO_INCREMENT` in MySQL).

Strengths:

- **Small**: 8 bytes as a `bigint` (use `bigint`, not 32-bit `int`; running out of 2.1 billion values is a well-known and painful outage).
- **Perfect locality**: every new key is the largest so far, so inserts append to the rightmost leaf of the index.
- **Human-friendly**: short, readable, easy to say on a phone.

Weaknesses appear as systems grow:

- **One authority.** The database that owns the sequence must hand out every ID. That's fine for one primary, but if you shard, every shard has its own sequence and IDs collide across shards unless you partition the number space. Merging two databases, or importing data from another environment, becomes a renumbering project.
- **No IDs before the insert.** The application only learns the ID after writing, which complicates creating graphs of related objects in one go, idempotent retries, and offline clients.
- **Information leaks.** Sequential IDs reveal volume. If your invoice is number 10,450 and next month's is 11,200, a competitor knows your monthly sales. (Statisticians estimated German tank production in World War II from serial numbers the same way.) They also make enumeration trivial: if `/orders/1001` exists, try `/orders/1002`. That's only a vulnerability if authorization is broken (see the authorization reading), but sequential IDs make broken authorization much easier to find and exploit.
- **Gaps and assumptions.** Sequences skip numbers after rollbacks and crashes. Code that assumes "no gaps" or "ID order is commit order" will eventually be wrong: a transaction that got ID 100 can commit after one that got ID 101.

For a single-database application with internal IDs, auto-increment `bigint` is still an excellent choice. The problems start with sharding, multi-region writes, offline generation and public exposure.

## 3. Coordinated schemes: ticket servers and block allocation

The first scaling answer was to keep a central counter but make it cheap and highly available.

**Flickr's ticket servers** (described in a 2010 post, in production since January 2006) are a classic example. Flickr sharded data across many MySQL master-master pairs and needed IDs unique across all of them. GUIDs were rejected because they were large and indexed poorly in MySQL, and Flickr needed its indexes to fit in memory. Instead they ran dedicated "ticket" databases, each with a one-row table:

```sql
CREATE TABLE Tickets64 (
  id   bigint(20) unsigned NOT NULL auto_increment,
  stub char(1) NOT NULL default '',
  PRIMARY KEY (id),
  UNIQUE KEY stub (stub)
) ENGINE=InnoDB;

REPLACE INTO Tickets64 (stub) VALUES ('a');
SELECT LAST_INSERT_ID();
```

`REPLACE INTO` deletes and reinserts the single row, bumping the auto-increment counter. For availability they ran **two** ticket servers, one configured with `auto-increment-increment = 2, offset = 1` (odd numbers) and the other with offset 2 (even numbers), and round-robined between them. The two counters drift apart a little, so IDs are only roughly time-ordered. The author called it "not particularly elegant" but an instance of "the dumbest possible thing that will work".

**Block (hi/lo) allocation** reduces round trips further: each application server asks the central counter for a **range** ("give me the next 1,000"), then hands out IDs from that range locally. The central service is touched once per block, and if a server dies, its unused IDs are simply skipped. Many ORMs and distributed databases use variations of this.

Coordinated schemes keep IDs small and mostly ordered, but they add a dependency that must be highly available, and ordering is only approximate once there are multiple allocators.

## 4. Random UUIDs: no coordination at all

A **UUID** is a 128-bit identifier, usually written as 36 characters of hex with hyphens (`f47ac10b-58cc-4372-a567-0e02b2c3d479`). The current standard is **RFC 9562** (May 2024), which obsoleted the original RFC 4122 and defines versions 1 to 8. The most common is **version 4**: 122 random bits, plus 6 fixed bits for version and variant.

Randomness gives you the most important property for distributed systems: **any process can generate an ID with no coordination**, including mobile clients offline, and IDs can be created before the insert. Merging datasets is trivial.

**Will two collide?** With 122 random bits, the birthday bound says you'd need to generate on the order of 2.7 × 10^18 UUIDs before the chance of even one collision reaches 50%. At a billion IDs per second, that takes about 85 years. In practice the risk isn't the maths, it's a **bad random number generator**: a VM image cloned with the same seed, or a non-cryptographic generator. Use the operating system's cryptographic source. RFC 9562 also says implementations should not assume UUIDs are hard to guess and that UUIDs **must not be used as security capabilities** (identifiers whose mere possession grants access).

The costs are real, though:

- **Size.** 16 bytes as a native `uuid` type, twice a `bigint`, and every secondary index and foreign key carries it. Stored as a 36-character string (a common mistake in MySQL), it's more than four times larger and slower to compare.
- **Index locality.** This is the big one, and it gets its own section next.
- **No ordering.** You can't sort by ID to get creation order, so you need a separate timestamp column and index for "newest first".

## 5. Why random keys hurt B-trees

Most relational databases store tables and indexes as B-trees (see the database indexing reading). Where a new key lands in a B-tree determines how expensive the insert is.

- With an **increasing** key (auto-increment, timestamp-first IDs), every insert goes to the **rightmost leaf page**. That page is always hot in memory. When it fills, it splits, and the left half is left full and never touched again. The working set for inserts is a handful of pages, no matter how big the table gets.
- With a **random** key (UUIDv4), each insert goes to a **random leaf page** anywhere in the index. Once the index is bigger than memory, most inserts need a page that isn't cached: a disk read before the write. Pages split all over the index and tend to be left half-full, so the index takes more space. In Postgres, the first change to each page after a checkpoint writes a full page image to the WAL, so touching many different pages multiplies WAL volume too (see the WAL reading).

The effect is small for tables that fit in memory and grows sharply once they don't. In MySQL's InnoDB it's even more pronounced, because the table itself is clustered by primary key: a random primary key means the **rows themselves** are scattered, not just an index. This is the main reason the industry moved towards time-ordered IDs.

## 6. Time-ordered IDs: Snowflake and friends

The insight behind the next generation is simple: put a **timestamp in the high bits**. IDs created later sort later, so inserts land near the right edge of the index, and the remaining bits make IDs unique without central coordination.

<!--diagram:id-layouts-1214-->

### Twitter's Snowflake (2010)

Twitter announced **Snowflake** in June 2010 when it moved off MySQL auto-increment for tweets. A Snowflake ID is a 64-bit integer:

- **1 bit** unused (keeps the number positive in signed 64-bit types),
- **41 bits** of milliseconds since a custom epoch (Twitter's is 1288834974657, in November 2010), enough for about 69 years,
- **10 bits** of machine (worker) ID, so up to 1,024 generators,
- **12 bits** of sequence, so 4,096 IDs per millisecond per worker, about 4 million per second each.

A generator increments the sequence within a millisecond, resets it when the millisecond changes, and if it runs out of sequence numbers within one millisecond, waits for the next. IDs are k-sorted: roughly ordered by time across machines, strictly ordered within one machine.

Snowflake's design brings two operational problems that any similar scheme inherits:

- **Assigning worker IDs.** Two generators with the same worker ID will produce duplicates. The original Snowflake coordinated this with ZooKeeper. Alternatives are static configuration, deriving IDs from a lease in a coordination service (see the distributed locks reading), or from something unique per process like a pod ordinal. Whatever you choose, duplicates are silent, so this deserves real care.
- **Clocks going backwards.** If NTP steps the clock back, a generator could reissue timestamps it already used. Implementations either refuse to generate IDs until the clock catches up, or keep using the last timestamp and borrow from the sequence. Monitor for it.

Snowflake-style IDs are now everywhere. **Discord** uses them with an epoch of 1 January 2015. **Mastodon** uses a variant with a 48-bit millisecond timestamp and 16 bits of sequence data. Many open-source libraries (Sonyflake and others) tune the bit split for different trade-offs between lifetime, generator count and throughput.

### Instagram: Snowflake inside Postgres (2012)

Instagram's 2012 post "Sharding & IDs at Instagram" is a nice example of fitting the idea to existing infrastructure. Their requirements were IDs sortable by time, ideally 64 bits, and as few new moving parts as possible. They rejected UUIDs (128 bits, unsorted), Snowflake itself (it needed ZooKeeper and new servers), and Flickr-style ticket servers (a write bottleneck and single point of failure, and odd/even servers break time ordering).

Their layout:

- **41 bits** of milliseconds since a custom epoch,
- **13 bits** of **logical shard ID**,
- **10 bits** from a per-table sequence modulo 1,024, so 1,024 IDs per shard per millisecond.

Each of several thousand logical shards is a Postgres **schema**, with logical shards mapped to fewer physical servers. A PL/pgSQL function `next_id()` in each schema combines the current time, the shard ID and the sequence with shifts and ORs, and each table's `id` column defaults to it. The application gets the ID back with `INSERT ... RETURNING`. A nice side effect: the shard ID is **inside the ID**, so given any ID, you know which shard holds it without a lookup table.

## 7. UUIDv7 and the other 128-bit formats

Snowflake-style 64-bit IDs need worker-ID management. Random UUIDs don't but have poor locality. **UUIDv7** combines the good parts and is now a standard.

### UUIDv7 under RFC 9562

A UUIDv7 is laid out as:

- **48 bits** of Unix time in milliseconds,
- **4 bits** of version (7),
- **12 bits** `rand_a`,
- **2 bits** of variant,
- **62 bits** `rand_b`.

Because the timestamp comes first, UUIDv7s sort by creation time and insert at the right edge of a B-tree like a sequence, but with 74 random bits after the timestamp, separate generators need no coordination and no worker IDs. RFC 9562 explicitly says implementations should prefer v7 over v1 and v6 where possible.

Within a single millisecond, random bits alone don't guarantee order. The RFC describes optional methods for **monotonicity** within a generator: a dedicated counter right after the timestamp, "monotonic random" (increment the random part by a random amount each time), or using up to 12 bits of `rand_a` for **sub-millisecond** clock precision.

**Postgres 18** (released September 2025) added a built-in `uuidv7()` function, with an optional interval argument to shift the timestamp, `uuidv4()` as an alias for `gen_random_uuid()`, and `uuid_extract_timestamp()` support for v7. Its implementation puts a 12-bit sub-millisecond fraction after the millisecond timestamp, which keeps values monotonic within one database session. Most languages now have UUIDv7 libraries too, so you can generate IDs in the application before inserting.

### ULID, KSUID and ObjectId

Before UUIDv7 was standardised, several formats filled the same niche:

- **ULID**: 48-bit millisecond timestamp plus 80 random bits, written as a 26-character Crockford base32 string that sorts lexicographically in time order. Functionally very close to UUIDv7, and it fits in a `uuid` column.
- **KSUID** (from Segment): a 32-bit seconds timestamp with a custom epoch plus 128 random bits, 20 bytes, written as 27 base62 characters.
- **MongoDB ObjectId**: 12 bytes made of a 4-byte seconds timestamp, a 5-byte per-process random value and a 3-byte counter. It's why MongoDB `_id`s are roughly time-ordered.

For new systems that want 128-bit IDs, UUIDv7 is now the default choice because databases, drivers and tooling understand the `uuid` type natively.

## 8. When time-ordered keys become a problem

Time-ordered keys are great for a single-node B-tree. They're a problem in systems that **partition data by key range**, because all new writes go to the partition that holds the highest keys. That one partition becomes a write hot spot while the others sit idle.

- **Spanner** and other range-partitioned distributed SQL databases warn against monotonically increasing primary keys for exactly this reason, and recommend UUIDv4, hashed prefixes or bit-reversed sequences.
- **DynamoDB** and similar hash-partitioned stores avoid the problem for the partition key (it's hashed), but a time-ordered **sort key** within one partition key concentrates writes in that partition. The DynamoDB reading covers partition design.
- **HBase/Bigtable-style** stores have the same issue with row keys, and their docs suggest salting or field reordering.

So the right choice depends on the storage engine: time-ordered for single-node B-trees (Postgres, MySQL) and for append-heavy logs; random or hashed for range-partitioned distributed stores. If you'll move from one to the other later, a common compromise is a hash-based shard prefix (as Instagram effectively did with its shard bits) or a separate shard key.

## 9. IDs as part of your API and security surface

### What IDs reveal

- **Volume and growth**: sequential IDs reveal how many records exist and how fast they're created.
- **Creation time**: Snowflake IDs, UUIDv7, ULIDs and ObjectIds all embed a timestamp. Anyone can extract when a record was created. Usually harmless, sometimes not (account creation times, the moment a document was uploaded).
- **Infrastructure**: worker or shard bits reveal how many generators or shards you run.

### Guessability

Sequential IDs are trivially enumerable. Time-ordered IDs are partly guessable (the timestamp narrows the space a lot), though 74 random bits in UUIDv7 still make blind guessing impractical. Random UUIDv4 is the least guessable. But **no ID scheme replaces authorization**: every request for `/orders/{id}` must check that the caller may see that order. Treat unguessable IDs as defence in depth, not access control. When an ID really does grant access by itself (a password-reset link, an unlisted share link), use a dedicated random token with at least 128 bits of entropy, store a hash of it, and expire it. RFC 9562 says the same: if a UUID is used in any security operation, use v4, and never treat UUIDs as capabilities.

### Internal and external IDs

A common pattern is two identifiers per entity:

- An **internal key** optimised for the database: `bigint` identity or UUIDv7, used for joins and foreign keys.
- A **public ID** optimised for the outside world: opaque, stable, URL-safe, possibly random, and never reused.

That lets you change internal storage (sharding, renumbering, migrating) without breaking customers, and keeps volume information private. The cost is an extra unique index and a lookup at the API boundary.

### Representation

- **JavaScript numbers** are IEEE doubles and only represent integers exactly up to 2^53. A 64-bit Snowflake ID parsed as a JSON number in a browser gets silently rounded. Twitter's API famously added string versions of IDs (`id_str`) for this reason. If your IDs are 64-bit integers, send them as **strings** in JSON.
- **Encodings**: hex UUIDs are long. Base32 (Crockford's alphabet avoids confusable characters like I, L, O and U) and base62 produce shorter strings. Be careful with case-sensitive encodings in systems that lowercase things (DNS names, some file systems, humans reading IDs aloud).
- **Prefixed IDs**: Stripe's API uses IDs like `cus_...`, `ch_...` and `pi_...`, where the prefix names the resource type. It makes logs and support tickets self-describing and catches bugs where the wrong kind of ID is passed. The open-source **TypeID** format formalises this as a type prefix plus a base32-encoded UUIDv7. A good API design detail that costs almost nothing.

## 10. Choosing

A practical decision guide:

| Situation | Good default |
| --- | --- |
| Single database, internal keys only | `bigint` identity |
| Need IDs before insert, multiple writers, or merging data | UUIDv7 |
| Must fit in 64 bits at very high rates across many generators | Snowflake-style, with careful worker-ID assignment |
| Range-partitioned distributed database (Spanner-style) | UUIDv4 or hashed/bit-reversed keys, not time-first |
| Public API identifiers | Opaque public ID (random or UUIDv7), type-prefixed, sent as strings |
| Secret links, reset tokens, API keys | Dedicated 128+ bit random tokens, hashed at rest, never a database ID |

And a few rules that apply everywhere:

- Use **`bigint`**, never 32-bit integers, for anything that could grow.
- Store UUIDs in a native **16-byte type**, not as strings.
- Don't let code depend on IDs being **gap-free** or on ID order equalling **commit order**.
- Decide early whether IDs are **public**. Changing an exposed ID scheme later means supporting two forms forever.
- Make the ID **opaque** in your API contract (documented as "a string"), so you keep the freedom to change the internals.

Migrating ID schemes on a live system is painful: every foreign key, index, cache key, log pipeline and external integration that stored the old ID is affected. It's one of the few early decisions where spending an extra hour pays off for years.

## Key takeaways

- An ID scheme trades off uniqueness scope, coordination, size, ordering, index locality, opacity and representation. Internal keys and public IDs can make different trade-offs.
- Auto-increment `bigint` is small, ordered and ideal for one database, but needs a single authority, can't be generated before the insert, and leaks volume and invites enumeration.
- Coordinated schemes such as Flickr's odd/even ticket servers or block allocation scale the counter at the cost of a central dependency and only approximate ordering.
- UUIDv4 needs no coordination and is effectively collision-free with a good random source, but random keys scatter B-tree inserts, which hurts badly once indexes exceed memory.
- Timestamp-first IDs fix locality: Snowflake (41-bit ms, 10-bit worker, 12-bit sequence), Instagram's in-Postgres variant with shard bits, and now UUIDv7 (RFC 9562, May 2024; `uuidv7()` built into Postgres 18). Snowflake-style schemes need careful worker-ID assignment and handling of clocks going backwards.
- Time-ordered keys create hot spots in range-partitioned stores like Spanner; use random or hashed keys there.
- IDs reveal volume, creation time and infrastructure. Authorization, not unguessability, protects resources; use dedicated random tokens for capability links. Send 64-bit IDs as strings in JSON, and consider type-prefixed public IDs.

## Discussion questions

1. List the ID schemes in a system you work on. Which are exposed to customers or partners, and what could someone learn from them?
2. A table keyed by UUIDv4 has grown to 3x your database's RAM and insert latency is climbing. How would you confirm the ID scheme is the cause, and how would you migrate to UUIDv7 without breaking foreign keys or external references?
3. You're generating Snowflake-style IDs from Kubernetes pods that come and go. How would you assign worker IDs so that two live pods never share one, and what happens during a network partition?
4. Your company is moving from Postgres to a range-partitioned distributed SQL database. Your tables use time-ordered IDs. What changes, and what would you do about it?
5. Would you put a type prefix on internal database keys as well as public API IDs? What would you gain and what would it cost?

## Sources

- RFC 9562, "Universally Unique IDentifiers (UUIDs)", IETF, May 2024 (UUIDv7 layout, monotonicity methods, UUIDv8, security considerations). https://www.rfc-editor.org/rfc/rfc9562.html
- Flickr Code, "Ticket Servers: Distributed Unique Primary Keys on the Cheap", 8 February 2010. https://code.flickr.net/2010/02/08/ticket-servers-distributed-unique-primary-keys-on-the-cheap/
- Instagram Engineering, "Sharding & IDs at Instagram", 2012. https://instagram-engineering.com/1cf5a71e5a5c
- Twitter Engineering, "Announcing Snowflake", June 2010; Wikipedia, "Snowflake ID" (layout, epochs, Discord and Mastodon variants). https://en.wikipedia.org/wiki/Snowflake_ID
- Nile, "UUIDv7 Comes to PostgreSQL 18", May 2025, and PostgreSQL 18 release announcement, September 2025. https://www.thenile.dev/blog/uuidv7
- ULID specification (github.com/ulid/spec); Segment, "A Brief History of the UUID" and KSUID repository; MongoDB ObjectId documentation.
- Google Cloud Spanner documentation, schema design best practices (avoiding hot spots with monotonically increasing keys).
- Stripe API reference (prefixed object IDs); Jetify TypeID specification.
- Markus Winand, *Use The Index, Luke*; PostgreSQL documentation on WAL full-page writes; MySQL InnoDB clustered index documentation.

*Verification note: the RFC 9562 details, Flickr's ticket-server design, Instagram's ID layout and rationale, Snowflake's layout and the Discord and Mastodon variants, and Postgres 18's uuidv7() behaviour were checked against the linked sources today. The birthday-bound figures are calculated. ULID, KSUID and ObjectId layouts, Twitter's id_str, Spanner's hot-spot guidance, Stripe and TypeID prefixes, and the B-tree and WAL effects of random keys are from memory and standard documentation.*
