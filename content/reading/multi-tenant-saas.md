---
title: "Multi-tenant SaaS: isolating customers who share everything"
date: 2026-12-18
summary: How SaaS systems serve thousands of customers from shared infrastructure without leaking data or letting one customer slow down the rest. Covers tenants versus users, why authentication is not isolation, silo, pool and bridge models and tier-based isolation, carrying tenant context safely, tenant_id schemas, Postgres row-level security and its pooling pitfalls, scoped cloud credentials, Salesforce's metadata-driven design, schema- and database-per-tenant trade-offs, sharding by tenant and whale tenants, noisy neighbours and fairness, cross-tenant leaks through caches, search and jobs, per-tenant keys, metering, and Atlassian's 2022 outage as a lesson in per-tenant restore.
tags: infrastructure, security, databases
daily: true
---

Almost every B2B product is multi-tenant: one running system serves many customer organisations, each of which believes it has its own private application. Sharing is what makes SaaS economical, since one deployment, one database cluster and one on-call rotation serve thousands of customers. It is also what makes SaaS risky. A missing `WHERE tenant_id = ?` shows one company's invoices to another. A single customer's bulk import slows everyone's dashboards. A cleanup script with the wrong IDs deletes hundreds of customers at once. This reading covers the main isolation models, the techniques that keep tenants apart in shared code and shared databases, the noisy-neighbour problem, the less obvious places where data leaks, and the operational work (per-tenant metering, migration and restore) that separates a SaaS platform from a single-customer application.

## 1. Tenants, users, and what isolation means

A **tenant** is the unit of ownership and billing: a company, a workspace, an organisation. **Users** belong to tenants. Most data belongs to exactly one tenant, and the core promise of a SaaS product is that tenants can't see or affect each other's data.

AWS's whitepaper on SaaS tenant isolation makes a point worth repeating: **authentication and authorization are not the same as isolation**. Checking that a user logged in and has the "admin" role says nothing about whether the code path they hit will only touch their own tenant's rows. Isolation is a property of the whole system: the database queries, caches, search indexes, background jobs, logs and exports. It has to be enforced as close to the data as possible, so that a bug in one handler can't cross the boundary.

Isolation has two sides:

- **Security isolation**: tenants can't read or modify each other's data.
- **Performance isolation**: one tenant's load can't degrade service for others (the noisy-neighbour problem).

Different architectures provide different amounts of each.

## 2. Isolation models: silo, pool and bridge

AWS's terminology has become the common vocabulary.

<!--diagram:tenancy-models-1218-->

**Silo.** Each tenant gets dedicated resources: its own database, its own compute, sometimes its own cloud account or VPC. It's still SaaS if onboarding, identity, metering and operations are shared, but the runtime is separate.

- Strengths: strong isolation that's easy to explain to auditors, no noisy neighbours, simple per-tenant cost tracking, small blast radius.
- Weaknesses: cost (idle resources aren't shared), cloud account and service limits, slower onboarding, and operational sprawl: thousands of stacks to deploy, upgrade and monitor.

**Pool.** Tenants share compute and storage, and isolation is enforced logically, for example with a `tenant_id` on every row.

- Strengths: cost efficiency, one deployment, fast onboarding (a new tenant is a row, not a stack), easier to operate and evolve.
- Weaknesses: noisy neighbours, harder per-tenant cost attribution, a shared blast radius, and sometimes customer or regulator pushback.

**Bridge.** A mix, chosen per layer: for example, a shared (pooled) application tier with a separate (siloed) database per tenant.

**Tier-based isolation.** Different customer tiers get different models: standard customers in the pool, premium or regulated customers in a silo. AWS recommends that silo tenants still run the same product version as the pool, so operations stay centralised, and warns that too many silo tenants pull the business back into running a fleet of single-tenant deployments.

Most mature products end up here: pool by default, with a path to dedicated infrastructure for customers who need it and pay for it.

## 3. Tenant context: knowing who you're serving

Every request, job and event must carry a trustworthy answer to "which tenant is this for?".

- **Resolve the tenant at the edge**, from something the server controls or verifies: the authenticated session or token (a `tenant_id` claim in a signed JWT), or the subdomain cross-checked against the user's memberships. **Never trust a tenant ID supplied in the request body or a header** without checking it against the authenticated identity. That's the multi-tenant version of the broken object-level authorization bug in the authorization reading.
- **Propagate it explicitly.** Put tenant context in the request context object your framework passes around, in outgoing RPC metadata, and in every message and job payload. A background job that runs "for all tenants" by accident is a common source of cross-tenant bugs.
- **Make it hard to forget.** Data access layers should require a tenant context to construct a query (a repository that takes the tenant at construction, or a default scope that's always applied), rather than relying on each developer to add the filter.
- **Log and trace it.** Include tenant ID in structured logs, trace attributes and metrics labels (carefully, since thousands of tenants can be a cardinality problem; see the observability reading). Most incidents start with "which tenants are affected?".

## 4. Isolating data in a shared database

In the pool model, the most common design is a `tenant_id` column on every tenant-owned table.

### Schema conventions

- Put `tenant_id` on **every** tenant-owned table, including child tables, even when it could be derived through a join. Redundancy here buys safety and query speed.
- Make `tenant_id` the **leading column** of primary keys and indexes, such as `(tenant_id, id)`. Every query filters by tenant first, and it keeps each tenant's rows clustered, which also makes moving a tenant to another shard later much easier.
- Include `tenant_id` in **foreign keys**, such as `(tenant_id, project_id)` referencing `projects(tenant_id, id)`, so a row can't reference another tenant's row even through a bug.
- Make uniqueness **per tenant**: `UNIQUE (tenant_id, email)`, not `UNIQUE (email)`, unless the value really is global.

### Row-level security in Postgres

Application filters fail when someone forgets one. **Row-level security (RLS)** moves the filter into the database:

```sql
ALTER TABLE invoices ENABLE ROW LEVEL SECURITY;
ALTER TABLE invoices FORCE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation ON invoices
  USING (tenant_id = current_setting('app.tenant_id')::uuid)
  WITH CHECK (tenant_id = current_setting('app.tenant_id')::uuid);
```

The application sets `app.tenant_id` at the start of each transaction, and Postgres adds the condition to every query on the table, including ones that forgot it. The `WITH CHECK` clause stops inserts and updates from writing rows for another tenant. AWS's isolation whitepaper uses exactly this approach for pooled Aurora PostgreSQL, because IAM can't scope access to individual rows.

The pitfalls are mostly operational:

- **Table owners and superusers bypass RLS** by default, and so do roles with `BYPASSRLS`. Run the application as a separate role that doesn't own the tables, or use `FORCE ROW LEVEL SECURITY`.
- **Connection pooling.** With transaction-mode poolers such as PgBouncer (see the connection pooling reading), a session-level `SET` can leak to the next transaction that reuses the connection. Use `SET LOCAL` (or `set_config(..., true)`) inside each transaction so the setting disappears at commit.
- **Unset context.** Decide what happens when the setting is missing. A policy that errors (or matches nothing) is safer than one that matches everything.
- **Performance.** The policy predicate must be able to use indexes, which is another reason to lead indexes with `tenant_id`. Avoid policies that call expensive functions per row.
- **Admin and cross-tenant jobs** need a deliberate, audited way to bypass RLS, not a shared superuser connection string.

### Other stores

- **DynamoDB**: put the tenant ID at the start of the partition key and use IAM conditions on the leading key, so credentials scoped to a tenant can only touch that tenant's items.
- **Object storage**: prefix keys with the tenant ID and scope credentials to the prefix.
- **Scoped credentials at runtime**: the AWS whitepaper describes services requesting tenant-scoped credentials from a "token vending machine" that fills IAM policy templates with the tenant ID. Shared compute then accesses storage with credentials that physically can't reach other tenants' data, even if the code is wrong.

### A different extreme: Salesforce's metadata-driven design

Salesforce takes pooling further than most. Custom objects and fields that customers define aren't real tables. They're **metadata** rows (in what Salesforce calls the Universal Data Dictionary), and record data lives in a single shared wide table with generic, variable-length string "flex" columns, plus pivot tables that implement indexes, uniqueness and relationships. Everything is **partitioned by organisation ID**, so queries prune to one tenant's partition. Its query optimiser keeps statistics per tenant, group and user, because data distributions differ wildly between customers. And **governor limits** cap the CPU time, memory, queries and DML each customer's code can use per transaction, which is how one customer's custom code is prevented from hurting everyone else. It's an extreme design, but it shows how far a pooled system can go when tenant isolation is built into the platform.

## 5. Schema per tenant, database per tenant, and sharding by tenant

Between "all tenants in one table" and "a full stack per tenant" are intermediate options for the data layer.

**Schema per tenant.** Each tenant gets its own Postgres schema with identical tables. Isolation is clearer, and per-tenant backup and deletion are easier. But thousands of schemas mean a huge system catalog, migrations that must run thousands of times (and can fail halfway across the fleet), and connection pools that can't share prepared statements. It tends to work for hundreds of tenants, not hundreds of thousands.

**Database per tenant.** Stronger still, and natural with SQLite-per-tenant or serverless databases (see the SQLite reading). The same migration and fleet-management issues apply, and cross-tenant reporting needs a separate pipeline.

**Sharding by tenant.** For large pooled systems, the standard approach is to shard on `tenant_id`, keeping all of one tenant's data on one shard so most queries hit a single shard and cross-tenant joins never happen. Notion, Figma and many others shard this way (the Figma reading covers the mechanics). It requires:

- a **directory** mapping tenants to shards, so tenants can be moved;
- tooling to **move a tenant** between shards online, which is much easier if every table has `tenant_id` leading its keys;
- a plan for **whale tenants** whose data or traffic is too big for one shard. They usually get a dedicated shard, which is tier-based isolation again, or a second-level sharding key within the tenant.

## 6. Noisy neighbours

In the pool, tenants compete for CPU, database connections, I/O, queue capacity and rate limits of downstream APIs. Usage across tenants is typically extremely skewed: a handful of large or misbehaving tenants generate a large share of the load. Defences work at several layers.

- **Per-tenant rate limits and quotas** at the API edge, sized by plan (see the rate limiting and API design readings). Return clear 429s with retry hints.
- **Fair scheduling of background work.** A single FIFO job queue lets one tenant's bulk import delay everyone's emails. Use per-tenant queues or fair-share scheduling (round-robin across tenants, weighted by plan), and cap concurrency per tenant. The job queues reading covers fairness.
- **Database guardrails.** Statement timeouts, per-tenant connection or concurrency limits, and query cost checks. Salesforce's governor limits are the extreme version.
- **Separate pools for expensive work.** Route exports, reports and imports to separate workers or read replicas so they can't starve interactive traffic.
- **Shuffle sharding and cells.** Assign each tenant to a small random subset of workers, or to a cell, so a poison tenant can only affect the few tenants that share its subset (see the cell-based architecture reading).
- **Detect and act.** Per-tenant metrics for request rate, error rate, latency, database time and queue depth, with the ability to throttle or move a tenant quickly.

## 7. Where cross-tenant leaks actually happen

Teams usually get the main database right. Leaks come from the places around it.

- **Caches.** A cache key like `dashboard:summary` instead of `tenant:42:dashboard:summary` serves one tenant's data to another. Every cache key for tenant data must include the tenant, and HTTP caches must not store tenant-specific responses as shared (see the HTTP caching reading on `Vary` and `private`).
- **Search indexes.** A search query that forgets the tenant filter returns other tenants' documents. Use per-tenant indexes or aliases with filters, or enforce the filter in a wrapper the application can't bypass.
- **Background jobs and batch scripts.** Code that iterates over "all records" and does something tenant-specific, or a job whose tenant context was lost in serialisation.
- **Analytics and exports.** Data warehouse tables, CSV exports and BI dashboards often drop the isolation the application enforces.
- **Logs and error trackers.** Logs may contain tenant data and are often visible to everyone in engineering, and sometimes to support tools shared across tenants.
- **File storage.** Predictable object keys without tenant prefixes, or signed URLs that never expire.
- **AI features.** Shared embeddings indexes, prompt caches or fine-tuned models trained on several tenants' data can leak content across tenants unless they're partitioned the same way as the database.

A useful practice is a **cross-tenant test suite**: create two tenants with the same data shapes, run every API and job as tenant A, and assert that nothing from tenant B ever appears.

## 8. Encryption, residency and compliance

- **Per-tenant encryption keys.** Envelope encryption with a data key per tenant (see the secrets management reading) limits the impact of a key compromise, and lets you offer **bring-your-own-key**, where the customer controls the key in their own KMS and can revoke access. Destroying a tenant's key also makes their data unreadable, which helps with deletion guarantees (crypto-shredding, covered in the event sourcing reading).
- **Data residency.** Customers may require that data stays in a region. That usually means regional deployments or cells, with the tenant directory recording each tenant's home region.
- **Audit logs.** Record who accessed which tenant's data, especially support and admin access. Many customers will ask.

## 9. Operating per tenant: metering, lifecycle and restore

Several operations that are trivial in a single-customer system become hard in a pooled one.

- **Metering and cost attribution.** Track usage (requests, storage, compute time, jobs) per tenant, both for usage-based billing and to know which customers are profitable. In the pool this needs instrumentation; in the silo it falls out of cloud billing.
- **Onboarding and offboarding.** Creating a tenant should be automated end to end. Deleting a tenant must remove data from every store, including caches, search, backups (eventually) and analytics.
- **Per-tenant export and restore.** Customers will ask for their data, and sometimes for their data as of last Tuesday.

### Case study: Atlassian's April 2022 outage

On 5 April 2022, a maintenance script intended to remove a deprecated app from customer sites was given **site IDs instead of app IDs**. The deletion API accepted either kind of ID without confirming which was meant, and in 23 minutes the script **permanently deleted 883 sites belonging to 775 customers**. Some customers were down for up to **14 days**: the first sites came back on 8 April and the last on 18 April.

The restore took so long because of multi-tenancy. Atlassian's backups were fine; it restored data to five minutes before deletion for most customers. But each data store held data for many tenants, and the restore tooling was built for a single site or for whole-infrastructure failures, not for extracting hundreds of specific tenants from shared backups while every other tenant stayed live. Their first approach took about 48 hours per batch and required new site IDs (breaking third-party integrations); a second approach reused the original IDs and took about 12 hours per site.

Atlassian's follow-up actions read like a multi-tenant operations checklist: make **soft deletes universal**, with retention periods and tested rollback; **automate multi-site restoration** and run disaster-recovery exercises at that scale; build tooling and playbooks for large incidents; and keep customer contact information **outside** the product, since affected customers couldn't even log in to file tickets.

The general lessons:

- **Destructive operations should be soft, staged and confirmed.** APIs that delete tenant data should require an explicit type and confirmation, and tooling should start with a small batch.
- **Per-tenant restore is a feature.** Design backups and tooling so you can restore one tenant, or a thousand, without touching the rest, and practise it.
- **Keep tenant data addressable.** Leading every key and table with `tenant_id` makes extracting, moving and restoring one tenant possible.

## 10. Choosing and evolving

A pragmatic path for most products:

1. **Start pooled**, with `tenant_id` on every table, leading every key and index, and enforced by RLS or a data access layer that can't be bypassed.
2. **Build tenant context into the framework**: resolved from verified identity, propagated through jobs and RPCs, present in logs and metrics.
3. **Add per-tenant limits and fair queues** before your first large customer arrives, not after.
4. **Design for moving tenants**: a tenant directory, tooling to copy one tenant's data elsewhere, and per-tenant export and restore.
5. **Offer silo or dedicated tiers** for customers who need them, running the same code and deployed by the same pipeline.
6. **Test for leaks** continuously with a cross-tenant suite, and review caches, search, jobs and analytics for tenant scoping.

## Key takeaways

- A tenant is the unit of ownership and billing; isolation covers both security (no cross-tenant data access) and performance (no noisy neighbours). Authentication and authorization alone are not isolation.
- Silo gives each tenant dedicated resources, pool shares everything with logical isolation, bridge mixes them per layer, and tier-based isolation offers silo to premium or regulated customers. Most products pool by default.
- Resolve tenant context from verified identity, never from client-supplied IDs, and propagate it through every request, job, message, log and metric.
- In shared databases, lead keys, indexes and foreign keys with `tenant_id`, and enforce isolation in the database with Postgres RLS (watch table owners, BYPASSRLS, pooled connections and unset context) or with tenant-scoped credentials.
- Salesforce shows how far pooling can go: metadata-defined objects in shared flex-column tables, organisation-ID partitioning, per-tenant optimiser statistics and governor limits.
- Schema- or database-per-tenant helps isolation but complicates migrations at scale; sharding by tenant needs a directory, online tenant moves and a plan for whales.
- Contain noisy neighbours with per-tenant rate limits, fair job scheduling, database guardrails, separate pools for heavy work, and shuffle sharding or cells.
- Leaks usually happen around the database: cache keys, search, jobs, exports, logs, files and AI features. Test with two tenants.
- Plan per-tenant metering, deletion, export and restore. Atlassian's 2022 outage, in which 883 sites were deleted by a script and some took 14 days to restore, shows why soft deletes and multi-tenant restore tooling matter.

## Discussion questions

1. Where in your system is the tenant determined for a request, and could a client influence it? Trace one request and one background job end to end.
2. If you enabled Postgres row-level security on your main tables tomorrow, what would break? Think about the application role, migrations, admin tools and your connection pooler.
3. Your largest customer runs a nightly bulk import that slows every other customer's dashboards. List three fixes at different layers and the cost of each.
4. Find three places outside the primary database where tenant data lives (caches, search, logs, exports). How is tenant scoping enforced in each?
5. A support engineer accidentally deletes one customer's workspace. How long would it take you to restore just that customer to an hour ago, without affecting anyone else? What would you need to build to make it under an hour?

## Sources

- AWS, "SaaS Tenant Isolation Strategies: Isolating Resources in a Multi-Tenant Environment" whitepaper, 2020 (silo, pool, bridge, tier-based isolation, tenant context, token vending machine, DynamoDB and RLS examples). https://docs.aws.amazon.com/pdfs/whitepapers/latest/saas-tenant-isolation-strategies/saas-tenant-isolation-strategies.pdf
- AWS Well-Architected SaaS Lens, 2023, and "SaaS Storage Strategies" whitepaper.
- Salesforce Architects, "Platform Multitenant Architecture" (metadata-driven design, Universal Data Dictionary, MT_Data flex columns, pivot tables, OrgID partitioning, per-tenant optimiser statistics, governor limits). https://architect.salesforce.com/fundamentals/platform-multitenant-architecture
- Atlassian, "Post-Incident Review on the Atlassian April 2022 outage". https://www.atlassian.com/blog/how-we-build/post-incident-review-april-2022-outage
- PostgreSQL documentation, "Row Security Policies", `CREATE POLICY`, and `SET LOCAL`.
- Notion, "Herding elephants: lessons learned from sharding Postgres at Notion", 2021; Figma, "How Figma's databases team lived to tell the scale", 2024.
- Earlier readings on this site: authorization, rate limiting, job queues, cell-based architecture, connection pooling, HTTP caching, SQLite in production, event sourcing.

*Verification note: the AWS isolation models and implementation patterns, Salesforce's architecture details, and the Atlassian incident facts and figures were checked against the linked sources today. Postgres RLS behaviour (owners, FORCE, BYPASSRLS, SET LOCAL with poolers), sharding practices and the leak and noisy-neighbour patterns are general practice from documentation and experience, not claims about any one company.*
