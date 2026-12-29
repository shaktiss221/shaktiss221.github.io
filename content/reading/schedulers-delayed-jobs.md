---
title: "Doing things later: timers, delay queues and distributed schedulers"
date: 2026-12-29
summary: How backend systems run work at a future time, from millisecond timeouts inside one process to millions of durable schedules across a fleet. Covers timer data structures (heaps versus hierarchical timing wheels, and Kafka's purgatory redesign), delay queues and their limits (SQS's 15 minutes), cron and its pitfalls (time zones, DST, missed and overlapping runs, the top-of-the-hour stampede, Kubernetes CronJob semantics), designing a durable scheduler (task store indexed by due time, polling and leasing, at-least-once execution, heartbeats, priorities, Dropbox's ATF), managed options such as EventBridge Scheduler, workflow engines with durable timers, and an operations checklist.
tags: messaging, distributed systems
daily: true
---

A surprising share of backend work is "do this later." Retry this request in 200 milliseconds. Time out this RPC after 2 seconds. Send a reminder email in 24 hours. Cancel this unpaid order after 30 minutes. Renew this subscription on the 1st of next month. Run the billing job every night at 02:00 in each customer's time zone. These look like one feature, but they span six orders of magnitude in time and very different reliability needs: a timeout that fires 5 ms late is fine and must not survive a restart, while a subscription renewal must happen exactly once even if every server reboots in between. This reading walks up that ladder: the data structures behind in-process timers, delay queues and their limits, cron and its traps, how to build or choose a durable distributed scheduler, and how workflow engines fold timers into code.

## 1. The spectrum of "later"

It helps to sort delayed work by two questions: **how far in the future** and **what happens if the process dies**.

| Kind | Typical delay | Survive restart? | Typical tool |
|---|---|---|---|
| Timeouts, retries with backoff, heartbeats | Milliseconds to seconds | No | In-process timers (timing wheels, heaps) |
| Short deferrals ("retry in 30 s", "debounce") | Seconds to minutes | Usually yes | Delay queues, visibility timeouts |
| Business timers ("cancel order in 30 min", "remind in 24 h") | Minutes to days | Yes | Durable scheduler, workflow engine |
| Recurring jobs ("nightly at 02:00", "every 5 min") | Fixed cadence | Yes | Cron, Kubernetes CronJob, managed schedulers |
| Calendar logic ("1st of each month in the user's time zone") | Months | Yes | Durable scheduler with time-zone-aware rules |

Most incidents come from using a tool from one row for a job in another: an in-memory `setTimeout` for a 24-hour reminder (lost on deploy), a cron job for per-user schedules (one job iterating millions of rows at midnight), or a database poll every 100 ms for millisecond timeouts.

## 2. In-process timers: heaps and timing wheels

Inside one process, timers are a data structure problem. A server may hold hundreds of thousands of pending timeouts (one per open request or connection), and most are cancelled before they fire because the request completed.

**Priority queues (heaps)** are the textbook answer: insert each timer keyed by expiry time; a thread sleeps until the earliest expiry, pops it and fires it. Insert and delete-min cost O(log n). Cancelling an arbitrary timer is awkward: either O(n) search, or lazy deletion where cancelled entries stay in the heap until they reach the top. Java's `DelayQueue` and `java.util.Timer` work this way.

**Timing wheels** (Varghese and Lauck, published in 1987 and later expanded) trade precision for constant-time operations. A wheel is a circular array of buckets, each covering one tick (say 1 ms). A pointer advances one bucket per tick and fires everything in that bucket. Inserting a timer due in 5 ticks means appending it to the bucket 5 positions ahead: O(1). If each bucket is a doubly linked list and each timer keeps a reference to its list node, cancelling is also O(1).

A single wheel covers only `buckets × tick`. **Hierarchical timing wheels** handle longer delays the way a clock has hour, minute and second hands: timers too far out go into a coarser overflow wheel (each bucket spanning a whole rotation of the finer wheel), and are moved down to finer wheels as their time approaches.

<!--diagram:scheduler-layers-1229-->

**Kafka's purgatory** is a well-documented example. Kafka brokers park requests that can't complete yet (a produce request waiting for `acks=all`, a fetch waiting for enough data) in a "purgatory" with a timeout. Yasuhiro Matsuda's 2015 Confluent post explains the problem with the old design, built on `DelayQueue`: O(log n) inserts, no efficient cancellation, and completed requests lingering until a reaper thread purged them, which under load could exhaust the heap. The redesign used hierarchical timing wheels with a 1 ms tick: O(1) cancel, insert cost proportional to the (small) number of wheel levels, and only buckets, not individual requests, placed in a `DelayQueue` to drive time forward. In a microbenchmark with 1 ms ticks, 20-slot wheels and a 200 ms timeout, the old design saturated at about 25,000 requests per second in the high-timeout case while the new one reached about 105,000.

Netty's `HashedWheelTimer`, Linux kernel timers and many RPC frameworks use the same idea. The lesson for application code: if you create a timer per request, use your runtime's efficient timer facility (and cancel timers on completion) rather than spawning a thread or goroutine that sleeps.

## 3. Delay queues and visibility timeouts

The next step up is "run this in N seconds, even if I restart." Message queues offer two related features:

- **Delay queues and per-message timers.** Amazon SQS can hide a message for a delay after it is sent, either for the whole queue or per message (`DelaySeconds`). The maximum is **15 minutes**. RabbitMQ has a delayed-message exchange plugin, and many teams emulate delays with per-message TTLs and dead-letter exchanges. Redis-based job libraries (Sidekiq, BullMQ and others) store scheduled jobs in a sorted set keyed by run time and move them to the ready queue when due.
- **Visibility timeouts.** When a consumer receives an SQS message, it's hidden for the visibility timeout; if the consumer doesn't delete it in time, it reappears. SQS's documentation draws the distinction cleanly: a delay hides a message when it's first added, while a visibility timeout hides it only after it's consumed. Visibility timeouts give you retry-with-delay almost for free: don't delete the message, optionally extend or shorten its visibility, and it comes back.

The limits shape designs. A 15-minute ceiling means delay queues are for short deferrals: backoff between retries, debouncing, batching windows. For "remind in 24 hours," people sometimes chain delays (re-enqueue with another 15 minutes until the due time arrives), which works but multiplies message traffic and makes the delay hard to inspect or cancel. Past a few minutes, a durable store designed for scheduled tasks is usually the better tool.

## 4. Cron and its traps

Cron, from 1970s Unix, is still the default way to run something on a schedule: `0 2 * * *` runs at 02:00 every day. Its semantics are simple on one machine, and full of traps in a distributed system.

**Which machine?** A cron entry on every server runs the job on every server. A cron entry on one server stops running when that server is replaced. Distributed alternatives either run cron in one elected leader, use a scheduler service, or rely on a platform feature such as Kubernetes CronJob.

**Time zones and daylight saving time.** "02:00 every day" in a zone with DST doesn't exist on the spring-forward day and happens twice on the fall-back day. Different implementations skip, run once or run twice. Schedule in UTC unless the business meaning is local time, and when it is local (billing at midnight in the customer's zone), make the behaviour on DST transitions an explicit decision and test it. Kubernetes added a stable `timeZone` field to CronJob in version 1.27; before that, schedules used the controller's local time.

**Missed runs.** If the scheduler is down at 02:00, should the job run when it comes back, run once for all missed slots, or skip? Kubernetes CronJob's `startingDeadlineSeconds` bounds how late a run may start; runs that miss the deadline are skipped. Batch jobs that process "yesterday's data" usually want to catch up; jobs that send "good morning" notifications usually don't.

**Overlapping runs.** If the 02:00 run is still going at 03:00, should the next run start? Kubernetes offers `concurrencyPolicy`: `Allow` (the default, runs overlap), `Forbid` (skip the new run) and `Replace` (cancel the old run and start the new one). Overlapping runs of a non-idempotent job are a classic source of double-charging and duplicate emails.

**"Approximately once."** The Kubernetes documentation is candid that a CronJob creates a Job "approximately once per execution time": in some circumstances two Jobs might be created, or none, so "the Jobs that you define should be idempotent." That's true of nearly every distributed scheduler, and it's the most important sentence in this reading.

**The top-of-the-hour stampede.** Humans pick round numbers. Thousands of jobs scheduled at `0 * * * *` or midnight hit databases and downstream APIs at the same second, creating load spikes that look like attacks. Add jitter: spread recurring jobs across the hour with a hash of the job ID, or use a scheduler that supports flexible windows (EventBridge Scheduler, below, has one specifically to spread invocations and reduce load on targets).

**Cron is for system jobs, not per-user schedules.** A nightly cron that queries "all subscriptions due today" and processes them in a loop works until it takes longer than a night, or fails halfway with no record of which ones were done. For per-entity schedules, store each schedule as its own durable task (section 5), or have the cron job only enqueue per-entity tasks, each idempotent.

## 5. Designing a durable scheduler

When you need millions of individually scheduled tasks that survive restarts (reminders, expirations, renewals, follow-ups), the core design is the same everywhere:

1. **A schedule API** that accepts a task type, payload, due time and an **idempotency key** (so scheduling the same thing twice doesn't create two tasks). It returns a task ID that can be used to cancel or reschedule.
2. **A durable task store indexed by due time.** In a relational database this is a table with an index on `(due_at)` or `(partition, due_at)`; in a key-value store it's often time-bucketed keys (for example, one partition per minute) so "what's due now" is a narrow read.
3. **Pollers that find due tasks and claim them.** Every second or two, scan for tasks with `due_at <= now` and a ready state, **atomically claim** them (a conditional update from `scheduled` to `enqueued`, or `SELECT ... FOR UPDATE SKIP LOCKED` in Postgres), and push them to a work queue. To scale, split the task space into partitions and lease each partition to one poller at a time, so pollers don't fight over the same rows.
4. **Workers** that execute tasks, **heartbeat** while running long tasks, and record the result: success, retriable failure (reschedule with backoff by moving `due_at` forward) or fatal failure (dead-letter for humans to inspect).
5. **A sweeper** that finds tasks claimed long ago with no heartbeat (crashed worker) and makes them due again.

This gives **at-least-once** execution: a task can run twice if a worker finishes the work but crashes before recording success, or if a heartbeat is missed and the task is re-dispatched while the original is still running. So task handlers must be idempotent (check-then-act with a unique key, conditional writes, or deduplication tables), as with any queue consumer.

**Dropbox's Async Task Framework** (ATF), described by Arun Sai Krishnan in 2020, is a clear real-world instance. Clients call a Schedule RPC with a "lambda" (task type) and a scheduled time. The frontend writes the task to Edgestore, Dropbox's metadata store, with the scheduled time as its next trigger timestamp. A Store Consumer polls for due tasks (calibrated to every 2 seconds) and pushes them to SQS, with **one queue per lambda and priority** for isolation. Per-host controllers pull from SQS and hand tasks to executors; a Heartbeat and Status Controller handles claim, heartbeat and result calls. Tasks move through states (new, enqueued, claimed, processing, retriable failure, success, fatal failure), and each state change pushes the next trigger time forward, so a stalled task is picked up again. Guarantees: **at-least-once execution**, at most one active execution per task (enforced by the claimed state, with executors terminating after three missed heartbeats), and isolation between task types. Its SLA was that **95% of tasks start within 5 seconds** of their scheduled time, with 99.9% scheduling availability; it handled about 9,000 tasks per second against a design target of 10,000, for 100+ use cases.

Design choices worth thinking through:

- **Polling interval versus precision.** Polling every 2 seconds means tasks start up to ~2 seconds late plus queueing. That's fine for reminders; for sub-second precision, poll a short horizon ahead and hand near-due tasks to in-memory timing wheels in the workers.
- **Hot partitions.** "Everything due at midnight" lands in one time bucket. Shard buckets by hash as well as time, and add jitter at scheduling time where the business allows.
- **Isolation.** One task type with a slow handler or a retry storm shouldn't delay others. Separate queues, worker pools or quotas per type and priority, as ATF does.
- **Cancellation and rescheduling.** Users cancel orders and snooze reminders. Make cancel a state change checked at execution time, since a cancelled task may already be in the queue.
- **Payload versus reference.** Store an entity ID and re-read current state at execution time rather than a snapshot payload. "Cancel the order if still unpaid" must check whether it's still unpaid.
- **Observability.** Track schedule lag (actual start minus due time) as the headline SLI, plus backlog of overdue tasks, retry and dead-letter rates per type.

## 6. Managed schedulers

Cloud providers now offer schedulers that cover a lot of this:

- **Amazon EventBridge Scheduler**, launched in November 2022, supports one-time (`at()`), rate and cron schedules with per-schedule time zones and DST handling, and invokes a wide range of AWS targets. AWS's launch post describes scheduling "tens of millions of tasks," with a default quota of a million schedules per account. Failed deliveries are retried with exponential backoff, by default for up to 24 hours and 185 attempts, with an optional SQS dead-letter queue. Its **flexible time window** spreads invocations across a window to protect downstream services from stampedes.
- **Google Cloud Scheduler** and **Cloud Tasks** split recurring cron-style jobs from individually scheduled tasks with delivery to HTTP targets.
- **Azure** offers Logic Apps and Functions timer triggers and scheduled Service Bus messages.

They're a good default for moderate scale when your targets live in the same cloud. The trade-offs are per-schedule cost at very large volumes, limits on payload size and schedule counts, coarser observability, and coupling to one provider.

## 7. Workflow engines: timers inside code

Durable workflow engines (Temporal, Cadence, AWS Step Functions, Azure Durable Functions and others, covered in the sagas reading) take a different approach: the timer is part of a long-running function.

```
order = create_order()
workflow.sleep(30 minutes)      # durable timer
if not payment_received(order):
    cancel(order)
```

The engine persists the workflow's state and a timer record; when the timer fires, the workflow is resumed, possibly on a different machine, days later. This makes multi-step timed logic (wait for payment or cancel after 30 minutes; remind after 1 day, escalate after 3) read like straight-line code, with retries, timeouts and cancellation built in. The cost is operating (or paying for) the engine and learning its determinism rules. For simple, independent tasks, a scheduler is lighter; for chains of timed steps with branching, workflow engines are usually clearer.

## 8. Correctness: exactly-once effects from at-least-once timers

Every layer above fires timers **at least once** (or approximately once). Getting exactly-once *effects* is the application's job, using the same tools as for queues (see the exactly-once reading):

- **Idempotency keys** per task execution, recorded atomically with the effect (charge, email, state change). A second execution sees the key and does nothing.
- **Conditional state transitions.** "Cancel order if status is `pending_payment`" as a single conditional update means a duplicate or late execution is a no-op.
- **Fencing for long tasks.** If a task can be re-dispatched while the original is still running, use a lease with a fencing token so the stale worker's writes are rejected (the distributed locks reading covers this).
- **Clock discipline.** Schedulers compare `due_at` to `now`. Use one clock source (the database's, or well-synchronised hosts), store times in UTC, and keep time zone rules (IANA tzdata) up to date, since governments change DST rules with little notice.

## 9. An operations checklist

1. Pick the tool by delay and durability: in-process timers for request-scoped timeouts, delay queues for short deferrals, a durable scheduler or workflow engine for business timers, cron-like scheduling only for system jobs.
2. Make every scheduled handler idempotent, and assume duplicates and occasional misses.
3. Schedule in UTC unless business semantics are local; decide and test DST behaviour explicitly.
4. Configure missed-run and overlap behaviour deliberately (`startingDeadlineSeconds`, `concurrencyPolicy` or equivalents).
5. Add jitter or flexible windows to avoid top-of-the-hour stampedes.
6. Store references, not snapshots, and re-check state at execution time; support cancellation as a state checked at run time.
7. Isolate task types with separate queues, pools or quotas.
8. Monitor schedule lag, overdue backlog, retries and dead letters per task type; alert on lag, not just failures.
9. Cancel in-process timers when the work completes, and use your runtime's efficient timer facility rather than sleeping threads.
10. Test restarts: kill the scheduler and workers mid-run and verify tasks are neither lost nor double-applied.

## Key takeaways

- "Later" spans milliseconds to months; choose tools by delay and by whether the work must survive a restart.
- Heaps give O(log n) timers with awkward cancellation; hierarchical timing wheels give O(1) insert and cancel. Kafka's 2015 purgatory redesign raised a high-timeout microbenchmark from about 25,000 to about 105,000 requests per second.
- SQS delay queues and message timers max out at 15 minutes; visibility timeouts hide messages after receipt and make retry-with-delay easy.
- Cron's traps: which machine runs it, time zones and DST, missed runs, overlapping runs, top-of-the-hour stampedes, and per-user work crammed into one job. Kubernetes CronJob is explicitly "approximately once."
- Durable schedulers store tasks indexed by due time, poll and atomically claim due tasks, use heartbeats and sweepers, and give at-least-once execution. Dropbox's ATF started 95% of tasks within 5 seconds at about 9,000 tasks per second.
- Managed schedulers (EventBridge Scheduler with retries, DLQs and flexible windows) and workflow engines (durable timers in code) cover many needs without building your own.
- Exactly-once effects come from idempotency keys, conditional transitions and fencing, not from the scheduler.

## Discussion questions

1. List the delayed or scheduled work in your system. Which of it uses in-memory timers, queues, cron, a scheduler or a workflow engine? Is any of it in the wrong row of the table in section 1?
2. What happens to your nightly jobs on the day clocks change for daylight saving time? Have you tested it?
3. If your scheduler were down for an hour, which jobs should catch up and which should be skipped? Is that behaviour configured, or accidental?
4. Pick one scheduled task handler and walk through what happens if it runs twice, or runs after the thing it acts on has changed. Is it safe?
5. Do you have load spikes at the top of the hour or at midnight UTC? Which jobs cause them, and could jitter or flexible windows smooth them?

## Sources

- Arun Sai Krishnan, "Asynchronous Task Scheduling at Dropbox", Dropbox Tech, November 2020. https://dropbox.tech/infrastructure/asynchronous-task-scheduling-at-dropbox
- Yasuhiro Matsuda, "Apache Kafka, Purgatory, and Hierarchical Timing Wheels", Confluent Blog, October 2015. https://www.confluent.io/blog/apache-kafka-purgatory-hierarchical-timing-wheels/
- George Varghese and Anthony Lauck, "Hashed and Hierarchical Timing Wheels" (SOSP 1987; extended in IEEE/ACM Transactions on Networking, 1997).
- Amazon SQS Developer Guide, "Amazon SQS delay queues" and "message timers". https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-delay-queues.html
- Kubernetes documentation, "CronJob" (concurrency policy, starting deadline, time zones, approximately-once semantics). https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/
- AWS Compute Blog, "Introducing Amazon EventBridge Scheduler", November 2022. https://aws.amazon.com/blogs/compute/introducing-amazon-eventbridge-scheduler/
- Netty `HashedWheelTimer` documentation; Temporal documentation on durable timers; PostgreSQL documentation on `SELECT ... FOR UPDATE SKIP LOCKED`.
- Earlier readings on this site: job queues, exactly-once delivery, sagas and durable execution, distributed locks and leases, Kubernetes control plane.

*Verification note: Dropbox ATF's components, states, guarantees, SLA and scale; the Kafka purgatory problem, design and benchmark figures; SQS delay limits and the delay-versus-visibility distinction; Kubernetes CronJob's concurrency policies, starting deadline, timeZone field and approximately-once wording; and EventBridge Scheduler's schedule types, quotas, retry defaults and flexible windows were checked against the cited pages today. The Varghese and Lauck publication details, heap and Netty descriptions, RabbitMQ and Redis-based delay techniques, Google and Azure offerings, and workflow-engine behaviour are from memory rather than re-checked today. The table, design guidance and checklist are my synthesis.*
