---
title: "Event sourcing and CQRS: storing what happened instead of what is"
date: 2026-11-29
summary: What event sourcing and CQRS are, where they came from, and what it takes to run them in production. Covers events vs state, aggregates and streams, optimistic concurrency with expected versions, snapshots, projections and read models, eventual consistency and read-your-writes, the event store options (EventStoreDB, Postgres tables, Kafka and why it is awkward as a store), schema evolution (weak schema, upcasting, copy-and-transform), privacy and crypto-shredding, side effects during replay, what an industry study of 19 systems found, and when not to use either pattern.
tags: messaging, distributed systems
daily: true
---

Most systems store the *current state* of things: an `accounts` row with `balance = 20`. When you update it, the old value is gone. Event sourcing turns this around. Instead of storing the balance, you store every fact that changed it: the account was opened, 100 was deposited, 30 was withdrawn, 50 was withdrawn. The balance is something you compute from those facts. The idea is old (accountants have kept ledgers for centuries, and databases have write-ahead logs), but as an application design pattern it became popular in the late 2000s together with its frequent partner, CQRS, which separates the code and models that change data from those that read it. Both patterns promise a lot: a complete audit trail, the ability to answer questions about the past, read models tuned for every screen, and a natural fit with event-driven architectures. Both also carry real costs, and practitioners who have run them for years tend to talk more about schema evolution, rebuilding projections and eventual consistency than about the benefits. This piece covers how the patterns work, the engineering needed to run them, and how to decide whether they fit.

## 1. The core idea: events as the source of truth

Martin Fowler's 2005 description is still the clearest definition: event sourcing "ensures that all changes to application state are stored as a sequence of events." The events are the system of record. Any state you need is derived from them.

An **event** is a record of something that happened in the domain, named in the past tense: `OrderPlaced`, `ItemAddedToCart`, `PaymentCaptured`, `AddressChanged`. A good event:

- describes a **business fact**, not a database operation. `CustomerRelocated` says more than `CustomerAddressUpdated`, and much more than `RowUpdated`;
- is **immutable**: once written, it is never changed or deleted (with exceptions we'll come to, for privacy);
- carries the data needed to understand it later, plus **metadata**: an event ID, the stream it belongs to, its position, a timestamp, and often a correlation ID, causation ID and the user or service that caused it.

To get the current state, you **fold** the events: start from an empty state and apply each event in order.

```text
state = {}
for event in stream("account-42"):
    state = apply(state, event)
# AccountOpened -> balance 0
# CashDeposited(100) -> 100
# CashWithdrawn(30) -> 70
# CashWithdrawn(50) -> 20
```

Fowler listed three things this makes possible:

- **Complete rebuild.** You can throw away all derived state and rebuild it by replaying the log.
- **Temporal query.** You can find the state at any point in the past by replaying events up to that time. "What did this customer's cart contain at 14:03 yesterday?" becomes a query, not an investigation.
- **Event replay.** If a past event was wrong, you can compute the consequences of correcting it by replaying the corrected history.

Compare this with a typical CRUD design with an audit table on the side. In that design, the state is authoritative and the audit log is a by-product that might be incomplete or out of sync. In event sourcing, the log *is* the data, so it can't be out of sync with itself.

## 2. Aggregates, streams and the write path

Event-sourced systems usually borrow structure from domain-driven design (DDD).

An **aggregate** is a cluster of domain objects treated as one unit for changes, with one consistency boundary: an order with its lines, a bank account, a shopping cart. Each aggregate instance has its own **stream** of events, identified by something like `order-1234`. Business rules ("you can't withdraw more than the balance", "you can't ship a cancelled order") are enforced inside one aggregate.

The write path for a **command** (a request to change something, named in the imperative: `WithdrawCash`, `PlaceOrder`) is:

1. **Load** the aggregate's stream and fold it into current state.
2. **Decide**: run the business rules against that state. Either reject the command or produce one or more new events.
3. **Append** the new events to the stream.

Commands can be rejected; events can't, because they record what already happened. This split is a useful discipline: all validation happens in step 2, and `apply` in step 1 is a simple, side-effect-free function that never fails.

<!--diagram:es-cqrs-flow-1129-->

### Optimistic concurrency with expected versions

What if two commands for the same account arrive at once? Both load the stream at version 3, both decide the withdrawal is fine, and both try to append event 4. If both succeed, the balance could go negative.

Event stores solve this with **optimistic concurrency**. The append includes the **expected version**: "append these events only if the stream is still at version 3." The first writer succeeds; the second gets a conflict error, reloads the stream (now at version 4), re-runs its business rules against the new state, and either appends at version 5 or rejects the command. This is the same compare-and-set idea as a `version` column in a relational table, but it falls out naturally because every stream has a sequence number.

The consequence for design: **the aggregate is the unit of consistency.** Rules that span many aggregates ("usernames must be globally unique", "don't oversell the 100 concert tickets across all orders") need extra machinery: a separate aggregate that owns the constraint, a reservation pattern, a unique index in a lookup table updated in the same transaction, or a process that detects and compensates for violations after the fact. Choosing aggregate boundaries is one of the hardest design decisions in an event-sourced system. Too large, and every command contends on the same stream; too small, and important rules span aggregates.

### Snapshots

Replaying a few dozen events per command is cheap. Replaying 50,000 for a long-lived aggregate isn't. A **snapshot** stores the folded state as of some version, so loading means "read the latest snapshot, then the events after it." Snapshots are a cache: they can be deleted and rebuilt at any time, and they must be versioned, because when the aggregate's state shape changes, old snapshots become invalid.

Many experienced practitioners treat the need for snapshots as a design smell. If an aggregate has thousands of events, its boundary may be too wide, or it may model something that naturally has a lifecycle ("account for the fiscal year" rather than "account forever") that would let streams close and new ones start.

## 3. CQRS: separating writes from reads

**Command Query Responsibility Segregation (CQRS)** is a separate pattern, described by Greg Young around 2010 and popularized by Fowler's 2011 bliki post. Its name extends *command–query separation*, the principle that a method should either change state or return data, but not both. CQRS applies that idea at the architectural level: use **one model for updates and a different model (or several) for reads.**

The motivation is that the shape that makes writes safe is rarely the shape that makes reads fast. The write side wants aggregates, invariants and transactions. The read side wants denormalized views: "order history page with product names and current shipping status", "search across all orders by customer email", "daily revenue by region". In a single-model system, you serve both with one schema and a lot of joins, or you bolt on caches and reporting replicas.

CQRS doesn't require event sourcing, and event sourcing doesn't strictly require CQRS. You can do CQRS with an ordinary relational write model and a separate read store populated by change data capture. But they are closely linked in practice: an event log is awkward to query directly ("find all orders over $500 shipped to Paris" can't be answered by folding one stream), so event-sourced systems almost always build separate read models. That's CQRS.

### Projections and read models

A **projection** is a process that subscribes to events and builds a **read model**: a table, document, search index, cache entry or anything else shaped for a particular query. One event log can feed many projections:

- a `account_balances` table for the account page,
- an Elasticsearch index for search,
- a column store for analytics,
- a cache of "recent activity" per user.

Projections must be built carefully:

- **Track position.** Each projection records the last event position it processed, ideally in the same transaction as its updates, so that after a crash it resumes exactly where it left off.
- **Be idempotent.** Delivery to projections is typically at-least-once. Applying the same event twice must not double-count. Storing the position atomically with the update gives you this; otherwise use event IDs to deduplicate.
- **Process in order** within the scope that matters, usually per stream. Global ordering across all streams is expensive and often unnecessary.
- **Be rebuildable.** Because read models are derived, you can add a new projection months later and backfill it from the start of the log, or fix a bug in a projection by deleting its table and replaying. This is one of the pattern's most practical benefits.

### Eventual consistency and read-your-writes

Projections run asynchronously, so read models **lag behind** the log, usually by milliseconds, sometimes by much longer during a backlog or a rebuild. A user who submits a form and is redirected to a page backed by a read model may not see their own change. This is the most common complaint about CQRS in user-facing systems.

Common mitigations:

- **Return the result from the command.** The write path knows the new state; return it and let the UI render it without re-querying.
- **Wait for the projection.** The command returns the position of its new events; the query says "wait until the read model has processed at least position N", with a short timeout.
- **Update some read models synchronously**, in the same transaction as the append, when the event store and read model share a database. This gives up some independence for consistency on critical screens.
- **Design the UI for it**: optimistic updates on the client, or "your order is being processed" states that are honest about asynchrony.

Every one of these is extra work that a single-database CRUD system doesn't need. That's the core trade-off of CQRS.

## 4. Where to store events

An event store needs a small set of operations: append events to a stream with an expected version, read a stream from a position, and subscribe to new events (per stream and across all streams, in a stable order). Options include:

**Purpose-built stores.** EventStoreDB (now developed under the name KurrentDB) was designed by Greg Young's company for exactly this model: streams, expected-version appends, persistent and catch-up subscriptions, and a global `$all` stream. Axon Server plays a similar role in the Java/Axon ecosystem.

**A relational table.** Many teams use Postgres or another relational database with a table like:

```sql
CREATE TABLE events (
  global_position bigserial PRIMARY KEY,
  stream_id       text        NOT NULL,
  stream_version  int         NOT NULL,
  event_type      text        NOT NULL,
  data            jsonb       NOT NULL,
  metadata        jsonb       NOT NULL,
  created_at      timestamptz NOT NULL DEFAULT now(),
  UNIQUE (stream_id, stream_version)
);
```

The unique constraint enforces optimistic concurrency: two writers trying to insert version 4 of the same stream can't both succeed. Libraries such as Marten (.NET) and the Python `eventsourcing` package take this approach. The appeal is operational: you already know how to back up, replicate and monitor Postgres, and you can update a read model in the same transaction when you need strong consistency. The subtle trap is the global position. A `bigserial` value is assigned at insert time, but transactions commit in a different order, so a subscriber reading "everything after position 1,000" can skip position 1,001 if it was assigned earlier but committed later. Robust implementations handle this, for example by only reading up to positions older than any still-running transaction, or by assigning positions in a separate step after commit.

**Kafka.** Kafka looks like an event store, since it is a durable, ordered log, and it is excellent for *distributing* events to other services. As the primary store for event-sourced aggregates it is awkward. Loading one aggregate's events efficiently requires either a topic per aggregate (impractical at scale) or scanning a partition. Kafka also doesn't support "append only if the stream is at version N", so optimistic concurrency per aggregate needs another mechanism. A common architecture is to keep the event store in a database, then publish events to Kafka (often via an outbox or change data capture) for other services to consume.

## 5. Schema evolution: the hard part

Events are immutable and kept forever, but your understanding of the domain changes. A field gets renamed, a value gets split in two, an event turns out to be modeled wrongly. Code written today must read events written five years ago. This is the problem practitioners mention most.

Greg Young's guidance, collected in his book *Versioning in an Event Sourced System* and summarized from his talks, and the tactics catalogued in academic studies, come down to a handful of approaches:

- **Versioned event types.** Introduce `OrderPlacedV2` alongside `OrderPlaced`, and make handlers understand both. Simple but leads to version sprawl in every consumer.
- **Weak schema.** Store events as JSON (or similar) and map fields by name, with defaults for missing ones. Adding an optional field needs no new version, and old code can still read new events. The rules: don't rename fields and don't change the meaning of an existing field. Young prefers this over strictly typed "strong schema" events.
- **Upcasting.** When reading, transform old event versions into the latest shape before handlers see them, like a database migration that runs on read. Handlers only deal with the current version; the upcasters form a chain from old to new.
- **New event types.** If an old event can't be converted into the new one, the change isn't a new version; it's a new event with a different meaning.
- **Copy-and-transform.** For large structural changes (splitting or merging streams, fixing modeling mistakes), read the old store, transform the events, and write a new store, then switch over. Young strongly advises against editing events in place, which defeats the point of an immutable log.

One more design choice helps a lot: decide which events are **internal** (used only to rebuild one service's aggregates) and which are **integration events** published to other services. Internal events can evolve with the service's code. Integration events are a public API with the same compatibility obligations as any other (see the Kafka and API design readings on schema registries and compatibility modes). Publishing your internal event stream directly couples every consumer to your internal model, and makes every refactoring a cross-team migration.

## 6. Hard problems in production

### Privacy and the right to be forgotten

An immutable log of everything a user ever did is in tension with privacy laws like the GDPR, which give people the right to have personal data erased. Approaches include:

- **Keep personal data out of events.** Store a reference (`customer_id`) in the event and the personal data in a separate, mutable store that can be deleted.
- **Crypto-shredding.** Encrypt personal fields in events with a per-subject key. To "forget" the person, delete the key; the events remain but the personal data in them is unreadable.
- **Rewriting streams.** As a last resort, use copy-and-transform to produce a store without the data.

Each has trade-offs (crypto-shredding complicates projections and backups, for instance), and the legal analysis is beyond the scope of this piece. The point is to decide early, because retrofitting is painful.

### Side effects during replay

Rebuilding state means re-running code over old events. If that code sends emails, charges cards or calls other services, a rebuild repeats those effects. Fowler's 2005 article already warned that external systems "don't know the difference between real processing and replays," and suggested wrapping them in gateways that can be switched off during replay. In modern designs, the cleaner rule is that **folding events into state never has side effects.** Side effects belong in separate handlers (often called *process managers*, *sagas* or *reactors*) that react to new events once, track their own position, and are themselves idempotent. Those handlers are where the patterns from the exactly-once and webhooks readings apply: outbox, idempotency keys and retries.

### Rebuilding projections at scale

"Just replay the log" is easy with a million events and hard with ten billion. A full rebuild can take hours or days, during which the new read model isn't ready. Teams handle this with blue-green projections (build the new version alongside the old, switch when caught up), parallel replay partitioned by stream, and keeping projection code fast and free of external calls. The cost of rebuilds should be measured early, not discovered during an incident.

### Debugging and tooling

Reading a stream of events to understand a bug is powerful, but it needs tools: a UI to browse streams, the ability to replay one aggregate locally, and tracing that links commands, events and projections through correlation and causation IDs. Mainstream ORMs, admin panels and BI tools assume current-state tables, so event-sourced systems often need to build or buy their own.

### What practitioners report

In 2021, Michiel Overeem, Marten Spoor, Slinger Jansen and Sjaak Brinkkemper published "An Empirical Characterization of Event Sourced Systems and Their Schema Evolution — Lessons from Industry." They interviewed 25 engineers about 19 event-sourced systems. The challenges they identified were **event system evolution, a steep learning curve, a lack of available technology, rebuilding projections, and data privacy**. The schema evolution tactics they found in use were the ones above: **versioned events, weak schema, upcasting, in-place transformation, and copy-and-transform.** Their advice was to start with versioned events and weak schema and move to upcasting and copy-and-transform when needed. It's a useful reality check: the problems are less about the core idea than about operating it for years.

## 7. Related patterns, and what event sourcing is not

A few terms get mixed up:

- **Event-driven architecture** means services communicate by publishing events. A service can publish events without being event-sourced; its source of truth can still be ordinary tables.
- **Event notification vs event-carried state transfer.** A notification ("order 1234 changed") makes consumers call back for details; event-carried state transfer includes the data so consumers can keep their own copy. Fowler's 2017 talk "What do you mean by 'Event-Driven'?" separates these from event sourcing and CQRS.
- **Change data capture (CDC)** reads a database's log (for example the Postgres WAL via Debezium) and emits row-change events. This gives you an event stream from a CRUD system, but the events describe rows (`orders row updated`), not business facts (`OrderShipped`). CDC plus an outbox table is often a better first step than full event sourcing.
- **The log as the database.** Martin Kleppmann's *Designing Data-Intensive Applications* and Jay Kreps's essay "The Log" make the broader argument that an append-only log is a natural core for data systems, with databases, caches and indexes as derived views. Event sourcing applies that idea inside one application.

## 8. When to use it, and when not to

Fowler's 2011 CQRS post is blunt: "for most systems CQRS adds risky complexity," and you should "be very cautious about using CQRS." He recommends using it only within a specific bounded context, not across a whole system. Event sourcing deserves the same caution.

Event sourcing tends to pay off when:

- **History is part of the domain.** Ledgers, payments, trading, insurance claims, healthcare records, logistics tracking: places where "how did we get here?" is a business question and auditors ask it.
- **Temporal questions matter.** "What did we know at the time we made this decision?" is valuable in compliance, fraud investigation and pricing.
- **Many different read models are needed** from the same facts, and new ones keep appearing.
- **The domain is behavior-rich**, with complex rules and workflows, rather than forms over data.

It tends to be a poor fit when:

- the domain is mostly **CRUD** (a settings page, a content management screen),
- the team is new to the patterns and the deadline is tight,
- strong consistency across many entities is required everywhere,
- the main need is an audit trail, which an audit table, temporal tables or CDC can provide far more cheaply.

A sensible middle path is to apply the patterns to one bounded context where history is core (say, the payments ledger), keep the rest of the system as conventional services, and use an outbox or CDC to publish integration events between them.

## Key takeaways

- **Event sourcing** stores every change as an immutable event and derives state by folding the events. Fowler defined it in **2005**; it enables complete rebuilds, temporal queries and replay.
- **Commands** can be rejected; **events** record what already happened. Validation happens in the decide step, and applying events has no side effects.
- The **aggregate** is the consistency boundary. **Expected-version appends** give optimistic concurrency; rules that span aggregates need extra design.
- **Snapshots** are a cache for long streams, and needing many of them may signal an aggregate boundary that's too wide.
- **CQRS** separates the write model from one or more read models. **Projections** build read models from events; they must track position, be idempotent and be rebuildable.
- Read models are **eventually consistent**, so read-your-writes needs deliberate handling.
- Event stores can be purpose-built (EventStoreDB/KurrentDB) or a **relational table with a unique (stream, version) constraint**. **Kafka is better for distributing events than for storing aggregates.**
- **Schema evolution** is the hardest long-term problem. Use weak schema and upcasting, create new event types for changed meanings, use copy-and-transform for big changes, and never edit events in place. Keep **internal events** separate from **integration events**.
- Plan for **privacy** (keep personal data out of events, or crypto-shred), **side effects during replay**, and the cost of **rebuilding projections**.
- An industry study of **19 systems** found evolution, learning curve, tooling, projection rebuilds and privacy to be the main challenges. Fowler warns that CQRS adds **risky complexity** for most systems; use these patterns in the bounded contexts where history is core.

## Discussion questions

1. In your current system, which entity's history would be most valuable to keep as events? What question would you be able to answer that you can't today?
2. How would you enforce "usernames must be globally unique" in an event-sourced user service? Compare at least two approaches.
3. A product manager complains that after users update their profile, the profile page sometimes shows the old data for a second. What are your options, and which would you choose?
4. You need to rename a field in an event that has been written 200 million times over four years. Walk through how you'd do it without downtime.
5. Where would you draw the line between internal events and integration events for an order service? What goes wrong if other teams consume your internal events directly?
6. Could an audit table or Postgres temporal tables give you what you need instead of event sourcing? Where would they fall short?

## Sources

- Martin Fowler, ["Event Sourcing"](https://martinfowler.com/eaaDev/EventSourcing.html), 12 December 2005
- Martin Fowler, ["CQRS"](https://www.martinfowler.com/bliki/CQRS.html), 14 July 2011
- Greg Young, *CQRS Documents* (2010) and [*Versioning in an Event Sourced System*](https://leanpub.com/esversioning) (Leanpub)
- Jan Stenberg, ["Versioning of Events in Event Sourced Systems"](https://www.infoq.com/news/2017/07/versioning-event-sourcing), InfoQ, July 2017 (Greg Young at DDD eXchange 2017)
- M. Overeem, M. Spoor, S. Jansen, S. Brinkkemper, ["An Empirical Characterization of Event Sourced Systems and Their Schema Evolution — Lessons from Industry"](https://arxiv.org/abs/2104.01146), 2021
- Microsoft patterns & practices, [*Exploring CQRS and Event Sourcing* ("CQRS Journey")](https://learn.microsoft.com/en-au/previous-versions/msp-n-p/jj591559(v=pandp.10)), 2012, and Azure Architecture Center: Event Sourcing pattern
- Martin Kleppmann, *Designing Data-Intensive Applications* (O'Reilly, 2017), chapter 11; Jay Kreps, "The Log: What every software engineer should know about real-time data's unifying abstraction" (2013)
- Martin Fowler, "What do you mean by 'Event-Driven'?" (2017)
- Oskar Dudycz, [event-driven.io articles on event versioning](https://event-driven.io/en/simple_events_versioning_patterns/); EventStoreDB/KurrentDB, Marten and Python `eventsourcing` documentation

*Note on verification: Fowler's two articles (dates, definition, replay and gateway advice, CQRS warnings), the InfoQ summary of Greg Young's versioning advice, and the Overeem et al. study's interview counts, challenges and tactics were read from the linked pages today. The CQRS Journey and Young's CQRS Documents were confirmed to exist via search but not re-read. Details about EventStoreDB/KurrentDB, Marten, Kafka's limitations as an event store, the Postgres global-position gap problem, crypto-shredding, Kleppmann, Kreps and Fowler's 2017 talk come from my own knowledge and weren't re-fetched.*
