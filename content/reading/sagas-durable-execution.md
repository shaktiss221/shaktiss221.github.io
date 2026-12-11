---
title: "Sagas and durable execution: transactions that span services"
date: 2026-12-11
summary: How to keep a business operation consistent when it touches several services that each own their own database. Covers why one ACID transaction no longer fits, two-phase commit and why it blocks, the original 1987 saga idea, compensating transactions, compensable, pivot and retryable steps, the isolation anomalies sagas allow and the countermeasures (semantic locks, commutative updates, rereads), choreography versus orchestration, the plumbing every step needs (outbox, idempotency keys, timeouts with unknown outcomes, reservations), and durable execution engines such as Temporal and AWS Step Functions, including replay, determinism, history limits and versioning.
tags: distributed systems, messaging
daily: true
---

Inside one database, "take the money and create the order" is easy: open a transaction, do both, commit, and the database guarantees that either both happen or neither does. Split the system into an order service, an inventory service and a payment service, each with its own database (or worse, a third-party payment API), and that guarantee is gone. A crash between "charge the card" and "mark the order paid" leaves a customer charged for nothing. Teams usually discover this the hard way, in a support ticket, and then reach for one of two families of answers. The first is **distributed transactions** such as two-phase commit, which try to keep the all-or-nothing promise across systems and pay for it with blocking. The second is **sagas**, which give up on atomic commit and instead run a sequence of local transactions with explicit undo steps. Sagas are now the default in service-oriented systems, and a newer generation of **durable execution** engines (Temporal, AWS Step Functions and others) exists largely to make writing them less painful. This reading covers both, with an emphasis on the design decisions that decide whether a saga is correct.

## 1. The problem: one business operation, many owners

Take a checkout flow:

1. Create an order.
2. Reserve the items in inventory.
3. Charge the customer's card.
4. Mark the order approved and trigger shipping.

In a monolith with one database these are four statements in one transaction. In a service architecture they are four writes in four places, and any of the following can happen:

- A service crashes halfway through its part.
- The network drops a request or, worse, drops the **response**, so the caller doesn't know whether the action happened.
- One step fails for a business reason (the card is declined, the item is out of stock) after earlier steps succeeded.
- Two checkouts for the last unit of an item run at the same time.

What you want is something like ACID across services. What you can actually get depends on whether every participant can take part in a shared commit protocol. Third-party APIs (Stripe, a shipping carrier, an email provider) cannot, and many internal services shouldn't, which is why sagas dominate.

## 2. Two-phase commit and why it blocks

**Two-phase commit (2PC)** is the classic way to make several resource managers commit atomically. A **coordinator** runs the protocol:

1. **Prepare.** The coordinator asks every participant "can you commit?". Each participant does all the work, writes it durably along with a "prepared" record, holds its locks, and votes yes or no. Once a participant votes yes, it has given up the right to abort on its own.
2. **Commit or abort.** If every vote is yes, the coordinator durably records "commit" and tells everyone to commit. If any vote is no (or times out), it tells everyone to abort.

The protocol is correct, and it's used widely **inside** systems: distributed databases such as Spanner and CockroachDB use 2PC across shards (with consensus-replicated participants, so a "participant" is itself highly available), and Kafka transactions use a two-phase protocol with a transaction coordinator to commit writes to several partitions atomically. The XA standard lets an application server coordinate 2PC across different databases and message brokers.

The trouble is the window between the two phases. A participant that has voted yes is **in doubt**: it can't commit (maybe someone else voted no) and can't abort (maybe the coordinator already decided commit). If the coordinator crashes at that moment, in-doubt participants must wait, holding locks, until it comes back. That is the famous **blocking** problem. In a system of independent services, it means one service's outage freezes rows in everyone else's database. 2PC also adds round trips to every transaction and requires every participant to speak the protocol, which external APIs don't. Three-phase commit tries to remove blocking but relies on timing assumptions that real networks violate, so it is rarely used in practice.

The practical rule: use distributed transactions when all the data lives inside one system designed for them (a distributed SQL database, a Kafka cluster). Across independently owned services, especially ones you don't control, use sagas.

## 3. Sagas: the 1987 idea

The term comes from Hector Garcia-Molina and Kenneth Salem's 1987 SIGMOD paper "Sagas". Their problem was not microservices but **long-lived transactions** inside one database: a transaction that runs for hours (say, end-of-month processing) holds locks for hours and blocks everyone else. Their proposal was to split such a transaction into a sequence of shorter transactions T1, T2, ..., Tn, each of which commits on its own, and to pair each Ti with a **compensating transaction** Ci that semantically undoes it. The system guarantees that either the whole sequence T1...Tn runs, or some prefix T1...Tj runs followed by Cj...C1.

Three things in that definition carry over directly to services:

- **Each step commits locally.** There are no cross-step locks. Other transactions can see the intermediate state.
- **Undo is semantic, not physical.** C2 doesn't restore old bytes; it performs a new business action that cancels T2's effect, such as "release the reservation" or "refund the charge". The world may have moved on in between, so the compensation has to make sense in the current state.
- **The guarantee is about completion, not isolation.** A saga gives you atomicity in the sense of "eventually all or nothing (semantically)", consistency if every step preserves invariants, and durability. It does **not** give you isolation. That missing I causes most saga bugs and gets its own section below.

The diagram shows the shape for the checkout example:

<!--diagram:saga-order-1211-->

## 4. Designing the steps: compensable, pivot, retryable

The most important design decision in a saga is the **order** of its steps, because not every step can be undone. Microsoft's saga pattern guidance (following Chris Richardson's work) names three kinds of step:

- **Compensable** steps can be undone by a compensating transaction. Creating a pending order, reserving inventory, placing a hold on a card.
- The **pivot** is the point of no return. Once it succeeds, the saga must run to completion; if it fails, the saga compensates everything before it. Often it is the step that can't be undone, or is expensive to undo, such as capturing a payment or calling a partner whose API has no cancel.
- **Retryable** steps come after the pivot. They must be idempotent and are retried until they succeed, because there is no longer any option to back out. Marking the order approved, sending the confirmation email, enqueueing the shipment.

That structure tells you how to order steps:

- **Put steps that are likely to fail for business reasons early**, while everything before them is still compensable. Checking stock and placing a card authorisation before anything irreversible avoids most compensations.
- **Put the irreversible step as late as possible**, as the pivot.
- **Make everything after the pivot unable to fail permanently.** If a post-pivot step can legitimately be rejected (say, the shipping carrier refuses the address), it isn't really retryable, and you need to rethink the order or design a business-level remedy.

Compensations have their own rules:

- A compensation **must eventually succeed**. If "refund" fails, retry it. A saga that can get stuck halfway through compensating is the worst outcome, so compensations should be idempotent and retryable, and you need an alert and a manual path when one keeps failing.
- Some actions **can't be compensated** in the technical sense. You can't unsend an email or unship a parcel. The compensation becomes a business process: send a correction, issue a credit, ask the carrier to return it. Model that honestly rather than pretending the step is reversible.
- A compensation should handle the case where **the original step never actually happened**. If T2 timed out, you don't know whether the reservation exists, so "release reservation 123" must succeed even if there is nothing to release.

Many real flows use a **reservation** pattern to make early steps cheap to compensate: a step creates a tentative state with an expiry (a card authorisation that lapses, an inventory hold that times out after 15 minutes), and a later step confirms it. This is sometimes called **try-confirm-cancel (TCC)**. Reservations double as a safety net: if the saga dies and nobody compensates, the hold expires on its own.

## 5. The missing I: anomalies and countermeasures

Because each step commits independently, other requests can observe and act on a saga's intermediate state. The anomalies are the same ones weak database isolation allows:

- **Lost updates.** Saga A reads a value, saga B overwrites it, and A writes back based on its stale read.
- **Dirty reads.** A request reads a change made by a saga that later compensates it. A customer sees "reserved" stock that is released a second later, or another saga relies on a credit that is about to be reversed.
- **Fuzzy (non-repeatable) reads.** Two steps of the same saga read the same data and see different values because something changed in between.

You can't make these go away entirely without global locks, so sagas use application-level **countermeasures**. Microsoft's guidance lists them clearly:

- **Semantic lock.** Mark records touched by an in-flight saga with a state such as `PENDING` or `APPROVAL_PENDING`. Other operations treat that as "in progress" and either wait, fail, or proceed with care. In the diagram, the order's status is a semantic lock: nobody should ship or refund an order that is still pending.
- **Commutative updates.** Design operations so their order doesn't matter, such as `balance = balance + 10` rather than `balance = 110`. Then concurrent sagas can't lose each other's updates.
- **Pessimistic view.** Reorder steps to reduce the damage from dirty reads, for example by putting the step that increases available credit in a retryable phase after the pivot, so nobody can read a credit increase that later gets compensated away.
- **Reread value.** Before updating, re-read the data and check it hasn't changed since the saga last read it (optimistic concurrency, often with a version column). If it has, abort or restart the saga.
- **Version file.** Record operations on an entity so out-of-order operations can be reordered, for example a cancel that arrives before the create it cancels.
- **Risk-based concurrency.** Use a saga for low-risk operations and something stronger (a real transaction inside one service, or a single owner for the data) for high-risk ones.

A useful exercise when reviewing a saga design is to go step by step and ask: "If another request reads this record right now, what does it see, and what will it do with it?" Most of the bugs fall out of that question.

## 6. Coordination: choreography or orchestration

Something has to decide what happens next. There are two styles.

**Choreography.** There's no central coordinator. Each service listens for events and reacts. The order service emits `OrderCreated`; the inventory service reserves stock and emits `StockReserved`; the payment service charges the card and emits `PaymentCompleted` or `PaymentFailed`; the inventory service listens for `PaymentFailed` and releases stock; and so on.

- Good: loose coupling, no extra component, natural fit if you already have an event bus.
- Bad: the flow exists only as an emergent property of many subscriptions. Nobody can point at the code that says "this is checkout". Adding a step means changing several services, it's easy to create cycles, and answering "where is order 123 stuck?" means correlating events across services.

**Orchestration.** A single **orchestrator** owns the saga. It sends commands to each participant ("reserve stock for order 123"), waits for replies, records progress, and decides the next step or the compensation.

- Good: the whole flow is in one place, readable and testable. Participants stay simple, they just handle commands. Status and stuck sagas are easy to query. No cyclic dependencies between participants.
- Bad: one more component to run and keep available, and a risk of putting too much business logic in it.

The usual advice, which matches experience, is that choreography is fine for two or three steps owned by one team, and orchestration wins as soon as the flow is long, involves compensations, or crosses team boundaries. Many systems mix them: events between bounded contexts, orchestration inside one.

## 7. The plumbing every step needs

Whichever style you choose, each step has to solve the same reliability problems. Getting these right matters more than the choice of framework.

### Atomically update state and send the message

A step usually does two things: change its own database and tell the next participant. If it commits the database change and crashes before publishing, the saga stalls. If it publishes first and then fails to commit, the next step acts on something that didn't happen. The standard fix is the **transactional outbox**: write the outgoing message into an outbox table in the same local transaction as the state change, and have a separate relay (a poller or change data capture) publish it. The exactly-once and webhooks readings cover the outbox in detail; for sagas, the point is that **every step is "local transaction plus outbox"**.

### Expect duplicates: idempotent steps and compensations

Messages are delivered at least once, and orchestrators retry. Every participant must handle the same command twice without doing the work twice. The usual tool is an **idempotency key** derived from the saga id and step (`order-123:reserve`), stored with the result so a repeat returns the original answer. Payment APIs such as Stripe accept an idempotency key header for exactly this reason. Compensations need the same treatment.

### Timeouts mean "unknown", not "failed"

The hardest case is a step that **times out**. Did the charge go through? If you compensate by refunding a charge that never happened, you may get an error; if you retry a charge that did happen without an idempotency key, you double-charge. The safe pattern is:

1. Retry the step with the same idempotency key. If the participant supports it, the retry returns the original result.
2. If you can't retry safely, **query** the participant for the status of that operation before deciding.
3. Only compensate once you know the step either failed or succeeded and must be undone, and make the compensation tolerate "nothing to undo".

### Bound the saga in time

Every step needs a timeout, and so does the saga as a whole. Use reservations with expiry where you can, so a saga that dies silently leaves no permanent damage. And run a **sweeper** that finds sagas stuck in one state for too long and either resumes them, compensates them, or pages a human.

### Keep a record

Store the saga's state and history somewhere queryable: which steps ran, with what inputs, what they returned. Support teams will ask "what happened to order 123?" far more often than you expect. This is the piece people most often skip when they hand-roll sagas, and it's the piece durable execution engines give you for free.

## 8. Durable execution: sagas as ordinary code

If you build an orchestrator by hand, you end up writing a state machine: a table with one row per saga, a `state` column, a poller that picks up sagas whose next step is due, handlers for every transition, retry counters, timers, and an admin UI. It works, many companies run exactly this, and it gets unwieldy around the fifth workflow.

**Durable execution** engines take a different approach: you write the saga as **normal code** (a function with loops, ifs and try/except), and the engine makes that code survive crashes. The best-known open-source example is **Temporal**, created by the team that previously built Uber's **Cadence**; others include AWS Step Functions, Azure Durable Functions, Restate, DBOS and Netflix's Conductor.

### How Temporal-style engines work

- A **workflow** is your orchestration code. It must be **deterministic**. All side effects (calling services, reading the clock, generating random ids) happen in **activities**, which are ordinary functions the engine runs with timeouts and **retry policies**.
- Every time the workflow schedules an activity, starts a timer or receives a signal, the engine appends an **event** to the workflow's **event history** in its database. Activity results are recorded there too.
- If the worker running the workflow crashes, another worker picks it up and **replays** the code from the beginning against the recorded history. When the code reaches an activity that already completed, the engine returns the recorded result instead of running it again. When replay catches up with the history, execution continues live.

The effect is that a function can `sleep(30 days)` or wait for a human approval, survive deployments and machine failures in between, and resume at the exact line it was on. Retries, timeouts and the history you'd otherwise build by hand come built in. A checkout saga becomes something like:

```python
@workflow
def checkout(order):
    compensations = []
    try:
        activity(create_order, order, status="PENDING")
        compensations.append(lambda: activity(reject_order, order))

        activity(reserve_stock, order)
        compensations.append(lambda: activity(release_stock, order))

        activity(charge_card, order, idempotency_key=f"{order.id}:charge")  # pivot
    except BusinessError:
        for undo in reversed(compensations):
            undo()  # each compensation has its own retry policy
        raise
    activity(approve_order, order, retry=forever)  # retryable, after the pivot
```

The saga logic reads like the business process. The engine supplies durability; you still supply idempotency keys, compensations and step ordering.

### The constraints that come with it

Replay is powerful and also the source of the main gotchas:

- **Determinism.** Workflow code must make the same decisions on replay. No reading the wall clock, random numbers, environment variables or calling the network directly from workflow code; the SDKs provide deterministic replacements (workflow time, side-effect helpers). Non-determinism shows up as replay errors, often only after a deploy.
- **Versioning.** Changing workflow code while executions are in flight is like a schema migration: an old execution replayed against new code may take a different path and fail. Engines provide versioning APIs (branch on a version marker, or route old executions to old worker builds). Plan for it from day one if workflows run for days.
- **History size.** Each execution's history is bounded. Temporal's documented limits are **51,200 events or 50 MB** per execution, with warnings at **10,240 events or 10 MB**, plus a default cap of **2,000** incomplete activities, child workflows, signals or cancellation requests per execution. Long-running or looping workflows use **Continue-As-New**, which closes the current execution and starts a fresh one with the same id and a carried-over state, resetting the history.
- **Payloads.** Activity inputs and outputs go into history, so pass ids and references, not big blobs.

### AWS Step Functions

Step Functions takes the same idea but defines workflows as JSON state machines (Amazon States Language) rather than code. Its two types illustrate the trade-off between durability and throughput clearly:

- **Standard workflows** run for up to **one year**, persist state at every transition, and provide **exactly-once** workflow execution: tasks are not run more than once unless you configure `Retry`. AWS explicitly positions them for non-idempotent actions such as processing payments. Execution history is kept for **90 days**. They are billed per state transition.
- **Express workflows** run for up to **five minutes**, don't persist state between transitions, and are billed by executions, duration and memory. Asynchronous Express workflows are **at-least-once**, synchronous ones **at-most-once**. They don't support the job-run (`.sync`) or callback (`.waitForTaskToken`) integration patterns.

That table is a good mental model in general: durable, auditable, exactly-once step execution costs a write per step; high-volume flows that can tolerate re-execution can skip it.

### When to adopt an engine

An engine is worth it when you have several long-running, multi-step processes with retries, timers or human steps, and you want history and visibility without building them. It's overkill for a two-step flow that an outbox and an idempotent consumer handle fine. And it's a significant piece of infrastructure: either a managed service or a cluster with its own database to run, upgrade and monitor.

## 9. Operating sagas in production

Sagas move failure handling from the database into your code and your operations. A few habits keep them healthy:

- **Make every saga visible.** A saga id on every log line, trace span and message; a status page or query that shows in-flight sagas by state and age.
- **Alert on age, not just errors.** A saga stuck in `PAYMENT_PENDING` for an hour is a bug or an outage even if nothing logged an error.
- **Provide a manual override.** Support and on-call engineers need to retry a step, skip a step, or force compensation for one saga, with an audit trail.
- **Test compensations as seriously as the happy path.** Inject failures at every step in tests, including after the step succeeded but before the reply arrived. Compensation code that never runs in testing tends to fail when it is finally needed.
- **Reconcile.** Run periodic jobs that compare state across services (orders marked paid versus charges in the payment provider) and flag mismatches. Sagas reduce inconsistency; reconciliation catches the rest.
- **Version deliberately.** Treat changes to step order, compensations and message formats as migrations that must work for sagas already in flight.

## 10. Choosing an approach

A rough decision guide:

- **Can the data live in one database?** Then use one transaction. The best saga is the one you don't need. Revisit service boundaries if a common operation always spans the same two services (the monoliths reading has examples of teams that merged services for exactly this reason).
- **Is everything inside one system built for distributed transactions** (a distributed SQL database, Kafka with transactions)? Use its transactions.
- **Two or three steps, one team, events already flowing?** Choreography with an outbox and idempotent consumers.
- **Longer flows, compensations, external APIs, timers, human approval, or cross-team ownership?** Orchestration, either a hand-rolled state machine with good tooling or a durable execution engine.
- **High-volume, short, idempotent flows?** A lightweight at-least-once engine or Express-style workflows; don't pay for per-step durability you don't need.

## Key takeaways

- Once a business operation spans services with their own databases, you lose the single ACID transaction. Two-phase commit restores atomicity but blocks when the coordinator fails, needs every participant to cooperate, and doesn't work with external APIs, so it lives mostly inside databases and brokers.
- A **saga** is a sequence of local transactions with **semantic compensations**, from Garcia-Molina and Salem's 1987 paper. It gives eventual all-or-nothing and durability, but **no isolation**.
- Order steps as **compensable, then pivot, then retryable**: failure-prone checks early, the irreversible step as late as possible, and only steps that can't permanently fail after it. Compensations must be idempotent, must eventually succeed, and must tolerate "nothing to undo".
- Handle the missing isolation with **semantic locks** (PENDING states), commutative updates, careful step ordering, rereads with version checks, and reservations with expiry.
- **Orchestration** keeps the flow readable and debuggable; choreography suits short flows within a team.
- Every step needs a local transaction plus **outbox**, **idempotency keys**, timeouts treated as **unknown outcomes**, overall time bounds, and a queryable history.
- **Durable execution** engines let you write sagas as ordinary code that survives crashes by recording an event history and replaying it. You pay with determinism rules, versioning discipline, and history limits (Temporal: 51,200 events or 50 MB per execution). Step Functions Standard gives exactly-once steps for up to a year; Express trades that for throughput.

## Discussion questions

1. In your system, pick a flow that touches at least two services. Which step is the pivot? Are any steps after it able to fail for business reasons, and what would you do about that?
2. A payment call times out after 30 seconds and the payment provider has no status endpoint, only idempotency keys. Walk through exactly what your saga should do next, and what the customer sees.
3. Two customers try to buy the last item at once, and both sagas reserve stock in a system without semantic locks. Describe what happens, then redesign it so it can't oversell.
4. Your team is debating choreography versus orchestration for a five-step onboarding flow owned by three teams. What questions would settle it, and what would you need in place before going live with either?
5. You run a Temporal workflow that waits up to 30 days for a document upload. Halfway through, the product team wants to add a new step before the wait. How do you deploy that change safely for executions already in flight?

## Sources

- Hector Garcia-Molina and Kenneth Salem, "Sagas", ACM SIGMOD 1987.
- Microsoft Azure Architecture Center, "Saga distributed transactions pattern" (transaction types, orchestration vs choreography, data anomalies and countermeasures). https://learn.microsoft.com/en-us/azure/architecture/patterns/saga
- Chris Richardson, "Managing data consistency in a microservice architecture using Sagas" series, microservices.io, 2019, and *Microservices Patterns* (Manning, 2018), chapter 4. https://microservices.io/post/microservices/2019/07/09/developing-sagas-part-1.html
- Temporal documentation, "Workflow Execution limits" and "Events and Event History"; Temporal blog, "Managing very long-running Workflows". https://docs.temporal.io/workflow-execution/limits
- AWS Step Functions Developer Guide, "Choosing workflow type in Step Functions" (Standard vs Express, execution guarantees). https://docs.aws.amazon.com/step-functions/latest/dg/choosing-workflow-type.html
- Jim Gray and Andreas Reuter, *Transaction Processing: Concepts and Techniques* (1992), on two-phase commit and blocking; Philip Bernstein, Vassos Hadzilacos, Nathan Goodman, *Concurrency Control and Recovery in Database Systems* (1987).
- Martin Kleppmann, *Designing Data-Intensive Applications*, chapter 9 (atomic commit and 2PC) and chapter 12.
- Pat Helland, "Life beyond Distributed Transactions: an Apostate's Opinion", CIDR 2007.
- Stripe API documentation, "Idempotent requests".
- Caitie McCaffrey, "Distributed Sagas: A Protocol for Coordinating Microservices", talks 2015-2017.

*Verification note: the Temporal history and pending-operation limits, the Step Functions Standard and Express durations, guarantees, retention and integration restrictions, and the saga transaction types, coordination trade-offs, anomalies and countermeasures were checked against the linked documentation today. The 1987 paper's framing, 2PC and blocking, the Cadence-to-Temporal lineage, the other engines named, Kafka's and Spanner's use of two-phase commit, and the code sketch (which is illustrative pseudocode, not a specific SDK) are from memory and well-established references.*
