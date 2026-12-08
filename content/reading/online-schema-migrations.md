---
title: "Online schema migrations: changing a busy database without downtime"
date: 2026-12-08
summary: How to change tables that are serving production traffic. Covers why DDL is risky (table rewrites, scans and locks), the Postgres lock queue and lock_timeout, which Postgres operations are cheap (and what changed in Postgres 11), safe recipes for indexes, constraints, NOT NULL, type changes and renames, batched backfills, MySQL online DDL and its limits, trigger-based copies (pt-online-schema-change) versus GitHub's binlog-based gh-ost, the expand-contract pattern for coordinating code and schema, migration tooling and linters, and a pre-flight checklist.
tags: databases, infrastructure
daily: true
---

Schema changes are the most ordinary kind of database work. A feature needs a column, a query needs an index, a constraint needs tightening. On a small table, `ALTER TABLE` finishes before you notice. On a table with hundreds of millions of rows serving thousands of queries a second, the same statement can lock the table for minutes, fill every connection pool, and turn a routine deploy into an outage. The cause isn't usually the work the statement does; it's the locks it needs, and how databases queue requests behind them. Over the years, teams have built a toolkit for this: knowing which operations are cheap, using lock timeouts, building indexes concurrently, adding constraints in two steps, backfilling in batches, and for MySQL, copying tables in the background with tools like GitHub's gh-ost. Above all, they've learned to change schema and code in small, compatible steps, the **expand-contract** pattern. This piece covers each of these, using Postgres and MySQL as the main examples.

## 1. Why DDL is risky

A schema change can be expensive in three ways:

1. **It rewrites the table.** Some changes require every row to be rewritten in a new format: changing a column's type in most cases, or (before Postgres 11) adding a column with a default. A rewrite of a 500 GB table takes as long as writing 500 GB, plus rebuilding every index.
2. **It scans the table.** Some changes don't rewrite rows but must read them all to check something: adding a `NOT NULL` constraint, a `CHECK` constraint or a foreign key has to verify existing data.
3. **It takes a strong lock.** Most `ALTER TABLE` forms need a lock that conflicts with ordinary reads and writes, and if the operation also rewrites or scans, that lock is held for the whole duration.

The dangerous combination is a strong lock held during a long rewrite or scan. But even a change that's instant once it starts can be dangerous because of how locks are queued.

## 2. The Postgres lock queue

Postgres has eight table-level lock modes. Ordinary `SELECT`s take **ACCESS SHARE**; `INSERT`, `UPDATE` and `DELETE` take **ROW EXCLUSIVE**. Many forms of `ALTER TABLE` take **ACCESS EXCLUSIVE**, which conflicts with every other mode, including plain reads.

Lock requests are granted in order. If a request can't be granted, it waits, and **later requests that conflict with the waiting one queue behind it**, even if they'd be compatible with the locks currently held. So:

1. A long-running query (a report, an analytics job, a forgotten transaction left open) holds ACCESS SHARE on `orders`.
2. A migration runs `ALTER TABLE orders ADD COLUMN note text`. This is metadata-only and would finish in milliseconds, but it needs ACCESS EXCLUSIVE, so it waits for the report.
3. Every new query on `orders`, including simple reads, needs a lock that conflicts with the waiting ACCESS EXCLUSIVE request, so they queue behind the ALTER.
4. For as long as the report runs, the table is effectively offline. Connection pools fill, requests time out, retries pile on.

<!--diagram:lock-queue-1208-->

The fix is simple and should be standard in every migration:

```sql
SET lock_timeout = '2s';
SET statement_timeout = '15min';  -- or whatever the operation needs
ALTER TABLE orders ADD COLUMN note text;
```

With `lock_timeout`, the ALTER gives up if it can't get its lock within two seconds, releasing the queue. The migration tool then **retries with backoff**, ideally a few times, before failing loudly. A short outage of two seconds is acceptable; thirty seconds isn't. It also helps to keep long-running transactions off the primary (`idle_in_transaction_session_timeout`, statement timeouts for application roles, analytics on replicas), since they're what make lock acquisition slow.

## 3. Which Postgres operations are cheap

Knowing the cost of each operation is most of the battle. As of recent Postgres versions:

**Cheap (metadata only, brief ACCESS EXCLUSIVE lock):**

- `ADD COLUMN` without a default, or with a **non-volatile default** (Postgres 11 and later). Before Postgres 11, adding a column with a non-null default rewrote the table. Postgres 11 stores the default in the catalog (`attmissingval`) and returns it for existing rows when they're read, so no rewrite is needed. Defaults from **volatile** functions like `random()` or `clock_timestamp()` still rewrite the table; `now()` is evaluated once and is fine.
- `DROP COLUMN` (the column is marked dropped; space is reclaimed later as rows are rewritten).
- `ALTER COLUMN ... DROP NOT NULL`, `SET DEFAULT`, `DROP DEFAULT`.
- Renaming a column or table (cheap for the database, but it breaks every query using the old name; see section 6).
- Increasing the length limit of a `varchar(n)`, or changing `varchar(n)` to `text`.

**Expensive unless done carefully:**

- **`CREATE INDEX`** blocks writes for the whole build. Use `CREATE INDEX CONCURRENTLY`, which builds without blocking writes, at the cost of taking longer and doing two table scans. It can't run inside a transaction block, and if it fails it leaves an **invalid index** behind that must be dropped and retried. Use `DROP INDEX CONCURRENTLY` and (Postgres 12+) `REINDEX CONCURRENTLY` similarly.
- **Adding a foreign key or CHECK constraint** scans the table under a lock. Split it in two:
  ```sql
  ALTER TABLE orders ADD CONSTRAINT orders_customer_fk
    FOREIGN KEY (customer_id) REFERENCES customers (id) NOT VALID;  -- instant; enforced for new rows
  ALTER TABLE orders VALIDATE CONSTRAINT orders_customer_fk;          -- scans, but with a weaker lock
  ```
  `VALIDATE` takes a lock that allows normal reads and writes to continue.
- **`SET NOT NULL`** scans the table under ACCESS EXCLUSIVE. Since Postgres 12, it skips the scan if a validated `CHECK (col IS NOT NULL)` constraint already exists, so the safe recipe is: add the check `NOT VALID`, validate it, set `NOT NULL`, then drop the check.
- **Unique constraints:** build a unique index concurrently, then `ADD CONSTRAINT ... UNIQUE USING INDEX`.
- **Changing a column's type** usually rewrites the table and all its indexes (exceptions include some binary-compatible changes, such as `varchar` to `text`). The safe approach is a new column (section 5).
- **`VACUUM FULL`** and `CLUSTER` rewrite the table under ACCESS EXCLUSIVE. Tools like `pg_repack` and `pg_squeeze` do the same job online.

A good habit is to test any migration on a production-sized copy with `lock_timeout` set, and to check `pg_locks` and the duration while it runs.

## 4. Backfills

Many changes need existing rows updated: populating a new column, fixing data before adding a constraint. A single `UPDATE orders SET status_v2 = ...` on a large table is a bad idea. It runs as one long transaction, locks every row it touches (blocking concurrent updates to them), generates a huge burst of WAL that replicas must replay (causing replication lag), creates a dead copy of every row that vacuum must clean up, and can't be paused or resumed.

Instead, backfill in **batches**:

```sql
UPDATE orders SET status_v2 = compute(status)
WHERE id >= $1 AND id < $1 + 10000 AND status_v2 IS NULL;
```

- Walk the primary key in ranges, committing each batch separately.
- Keep batches small enough to finish in well under a second.
- **Throttle** on replication lag and database load: sleep between batches, slow down when lag grows, pause entirely if needed.
- Make the backfill **idempotent and resumable** (the `IS NULL` condition above), so it can be stopped and restarted.
- Run it as a background job, not inside the deploy, and monitor progress.

The same principles (small batches, throttling on lag, resumability) are what the MySQL tools in the next section automate.

## 5. MySQL: online DDL and copy-based tools

MySQL's InnoDB supports **online DDL** for many operations: `ALGORITHM=INSTANT` for adding columns (since MySQL 8.0.12, and at any position since 8.0.29), and `ALGORITHM=INPLACE, LOCK=NONE` for building indexes and many other changes while allowing concurrent writes. But it has well-known limits for large tables:

- Changes are applied to the primary first and then **replicated as a single statement**. A two-hour `INPLACE` index build on the primary becomes a two-hour build on each replica, during which replication is stalled, producing hours of replica lag.
- They can't be throttled or paused, and they still need a brief metadata lock at the start and end, which can queue behind long transactions just like in Postgres.
- Some changes (like many column type changes) require a full table copy that blocks writes.

So large MySQL shops copy tables themselves.

### Trigger-based copies: pt-online-schema-change

Percona's **pt-online-schema-change** (and similar tools like Facebook's OSC and SoundCloud's LHM) works like this:

1. Create a new, empty table with the desired schema (the "shadow" or "ghost" table).
2. Add **triggers** on the original table so every `INSERT`, `UPDATE` and `DELETE` is also applied to the new table.
3. Copy existing rows in chunks, throttling on load and replica lag.
4. When the copy finishes, atomically **rename** the tables so the new one takes the original's place.

This works well for many teams, but at GitHub's scale it caused problems. In the 2016 post announcing gh-ost, Shlomi Noach described them: triggers run synchronously inside every write to the table, adding overhead and lock contention; the triggers **can't be paused**, because removing them would lose changes, so "throttling" only slowed the row copy while the extra write load continued; dropping triggers from a busy table at the end could stall for seconds to a minute; and running several migrations at once was impractical. Some migrations had to be run off-peak or at weekends, and some caused outages.

### Binlog-based copies: gh-ost

GitHub's **gh-ost** keeps the ghost-table design but replaces triggers with the **binary log**:

1. Create the ghost table and alter it.
2. Copy existing rows in chunks, as before.
3. Instead of triggers, **read the replication stream** (row-based binlog events, often from a replica) to find changes to the original table, and apply them to the ghost table.
4. Row copy and binlog application are serialized through one connection, so the primary sees a modest, steady load.
5. When the ghost table has caught up, perform a short **cut-over** that swaps the tables.

Because nothing runs inside the application's writes, gh-ost can be **truly paused**: throttling stops all of its writes, and it simply catches up from the binlog later. It throttles on load (for example, the number of running threads), replica lag, a custom query, a flag file or a command; settings can be changed while a migration runs; and the cut-over can be **postponed** until an engineer is ready. It also has a `--test-on-replica` mode that runs a full migration on a replica and leaves both tables for comparison. GitHub reported running thousands of test migrations on replicas, with checksums comparing original and ghost tables, before trusting it on primaries, and then using it for all production migrations, often several a day.

The trade-offs: gh-ost needs row-based binlogs, doesn't support some cases (like foreign keys, which are rare in large MySQL shops), and a copy-based migration of a huge table still takes hours and needs disk space for a second copy. Vitess, PlanetScale and similar platforms build on the same ideas, offering managed online DDL with revertible migrations.

In Postgres, the equivalent of a full table copy is rarely needed because so many operations can be done in place, but tools like `pg_repack` and logical-replication-based approaches exist for the cases that need one.

## 6. Expand and contract: coordinating schema and code

Even a perfectly executed migration can break the application. During a rolling deploy, **old and new versions of the code run at the same time**, and the schema must work with both. And deploys can be rolled back, so the schema must also work with the old code after the new code has run.

The standard solution is **expand-contract** (also called parallel change). Every incompatible change is split into compatible steps:

1. **Expand:** add the new structure alongside the old. New column, new table, new index. Old code ignores it.
2. **Migrate code to write both:** deploy code that writes to both old and new, still reading the old.
3. **Backfill** existing data into the new structure.
4. **Switch reads** to the new structure (behind a feature flag, so it can be switched back).
5. **Stop writing the old structure.**
6. **Contract:** remove the old column or table, once nothing reads it and you're confident you won't roll back.

Renaming a column with this pattern looks like: add `customer_ref`; write both `customer_id` and `customer_ref`; backfill; read `customer_ref`; stop writing `customer_id`; drop `customer_id`. That's several deploys for a "rename", which is the price of zero downtime. Changing a column's type follows the same steps with a new column of the new type. Splitting a table follows them with a new table.

Some rules that fall out of this:

- **Never rename or drop a column in the same deploy as the code change** that stops using it. ORMs that cache column lists (Rails, for example) may fail even if the code doesn't reference the column; Rails' `ignored_columns` exists for this reason.
- **New columns must be nullable or have defaults**, so old code that doesn't know about them can still insert rows.
- **Run schema migrations separately from code deploys**, often before them, so a failed migration doesn't block a deploy and vice versa.
- **Keep contract steps for later**, after the rollback window has passed.

The progressive delivery reading covered this pattern from the deployment side.

## 7. Tooling and process

Teams that do many migrations safely tend to build guardrails:

- **Migration linters** catch dangerous operations in code review: `strong_migrations` for Rails, `squawk` for Postgres SQL, and similar checks in Django and other frameworks flag things like non-concurrent index creation, adding a NOT NULL column without a default, changing column types, or missing `lock_timeout`.
- **Declarative schema tools** (Atlas, Skeema, pgroll, Vitess's schema management) compute the safe sequence of operations from a desired schema, and some (pgroll, Reshape) implement expand-contract automatically by serving old and new schema versions through views during the transition.
- **Separate migration pipelines** run migrations as their own reviewed, monitored jobs, with chatops visibility, rather than as a side effect of application startup. Running migrations on app start is a common cause of incidents when many instances try to run them at once.
- **Observability during migrations:** lock waits, replication lag, query latency and error rates, with a clear way to cancel.

## 8. A pre-flight checklist

Before running a schema change on a large, busy table:

1. **Does it rewrite or scan the table?** Check the documentation for your exact database version; test on a production-sized copy.
2. **What lock does it take, and for how long?** Set `lock_timeout` (or MySQL's `lock_wait_timeout`) and retry with backoff.
3. **Are there long-running transactions** on the primary that would block it? Check first.
4. **Is it compatible with the currently running code and the previous version** (for rollback)? If not, split it with expand-contract.
5. **Indexes and constraints:** `CONCURRENTLY`, `NOT VALID` + `VALIDATE`, unique index first.
6. **Backfills:** batched, throttled on lag, resumable, run in the background.
7. **Replication:** will replicas lag? For MySQL, would a copy-based tool be safer than online DDL?
8. **Disk space:** copy-based migrations and index builds need room.
9. **Monitoring and abort plan:** who's watching, and how do you stop it safely?
10. **Contract later:** schedule the cleanup step, and make sure it actually happens.

## Key takeaways

- DDL is risky when it **rewrites** or **scans** a table while holding a **strong lock**. Most `ALTER TABLE` forms in Postgres take **ACCESS EXCLUSIVE**, which blocks reads.
- The **lock queue** makes even instant DDL dangerous: it waits behind long queries, and everything else waits behind it. Always set **`lock_timeout`** and retry.
- Since **Postgres 11**, `ADD COLUMN` with a non-volatile default is metadata-only; volatile defaults still rewrite.
- Use **`CREATE INDEX CONCURRENTLY`**, **`NOT VALID` + `VALIDATE`** for constraints, the **CHECK-then-`SET NOT NULL`** recipe (Postgres 12+), and unique indexes before unique constraints. Change types via a new column.
- **Backfill in small, throttled, resumable batches**, never one giant `UPDATE`.
- MySQL **online DDL** helps but replicates as one long statement and can't be throttled. **pt-online-schema-change** copies via triggers; **gh-ost** (GitHub, 2016) copies via the **binlog**, so it can be truly paused, throttled and tested on replicas.
- Coordinate code and schema with **expand-contract**: expand, dual-write, backfill, switch reads, stop old writes, contract later.
- Add **linters**, separate migration pipelines and monitoring so safe migrations are the default.

## Discussion questions

1. Which tables in your system would cause an outage if they were locked for 30 seconds? Do your migrations set `lock_timeout` today?
2. Walk through renaming a heavily used column in your main service with zero downtime. How many deploys does it take?
3. Your backfill of 400 million rows is causing replica lag of several minutes. What do you change?
4. When would you choose gh-ost over MySQL's native online DDL, and vice versa?
5. Do your migrations run on application startup? What could go wrong with 50 instances starting at once?
6. Which dangerous operations would a migration linter have caught in your last three incidents or near misses?

## Sources

- Shlomi Noach, ["gh-ost: GitHub's online schema migration tool for MySQL"](https://github.blog/2016-08-01-gh-ost-github-s-online-migration-tool-for-mysql), GitHub Blog, August 2016, and the [gh-ost repository and triggerless design doc](https://github.com/github/gh-ost)
- Brandur Leach, ["A Missing Link in Postgres 11: Fast Column Creation with Defaults"](https://www.brandur.org/postgres-default)
- Jeremy Schneider, ["Column and Table Redefinition with Minimal Locking"](https://ardentperf.com/2018/11/08/column-and-table-redefinition-with-minimal-locking/), 2018
- PostgreSQL documentation: [Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html), `ALTER TABLE`, `CREATE INDEX` (building indexes concurrently), `lock_timeout` and `statement_timeout`
- Xata, ["Schema changes and the Postgres lock queue"](https://xata.io/blog/migrations-and-exclusive-locks); pgroll documentation
- MySQL 8.0 Reference Manual: InnoDB online DDL operations (`ALGORITHM=INSTANT/INPLACE`)
- Percona Toolkit documentation: pt-online-schema-change
- Andrew Kane, `strong_migrations`; `squawk` Postgres migration linter; Braintree/PayPal engineering posts on safe Postgres migrations
- Martin Fowler, "ParallelChange" (expand and contract)

*Note on verification: gh-ost's motivation, design, throttling, testing and usage at GitHub; Postgres 11's fast defaults (attmissingval, volatile-default limitation); and the minimal-locking guidance including lock_timeout were read from the linked pages today. The Postgres lock modes and queue behavior, NOT VALID/VALIDATE, the Postgres 12 SET NOT NULL optimization, CONCURRENTLY details, MySQL INSTANT/INPLACE version details and replication behavior, pt-online-schema-change internals, and tooling (strong_migrations, squawk, pgroll, Atlas, Skeema) come from documentation as I know it and weren't re-fetched.*
