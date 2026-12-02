---
title: "Cell-based architecture: limiting the blast radius"
date: 2026-12-02
summary: How large services keep a single failure from taking down everyone. Covers blast radius and why redundancy alone doesn't contain it, bulkheads, cells (independent copies of the whole stack), the thin cell router and partition keys, cell sizing and placement, control planes vs data planes and static stability, shuffle sharding with AWS's Route 53 numbers, availability zones as cells and Slack's 2023 migration after a gray failure, cell-by-cell deployments, cross-cell problems, migrating tenants, costs, and when cells are worth it.
tags: infrastructure, distributed systems
daily: true
---

Most reliability engineering is about making failures less likely: redundancy, retries, health checks, careful deploys. Cell-based architecture is about something else: making sure that when a failure does happen, **it only affects some of your users.** The idea is simple. Instead of running one large copy of your service that serves everyone, run many smaller, fully independent copies ("cells"), each serving a fixed subset of customers, with a very thin routing layer in front. A bad deploy, a corrupted cache, a runaway tenant or a database that falls over then hurts one cell's customers, not all of them. AWS has built many of its services this way for years, and has written about it in the Builders' Library and a Well-Architected whitepaper. Slack moved its most critical services to a cellular design based on availability zones after a 2021 incident. Others, including DoorDash and Roblox, have described their own versions. This piece covers what cells are, how to design the router and partition key, how shuffle sharding pushes isolation further, how to deploy and operate cells, and what they cost.

## 1. Blast radius, and why redundancy doesn't contain it

The **blast radius** (AWS also says "scope of impact") of a failure is the share of users, requests or resources it affects. Redundancy doesn't shrink it, because many of the worst failures hit every replica at once:

- **Bad deploys and config changes** go to every server, unless you stage them. (The config changes reading covered several global outages caused this way.)
- **Poison requests:** an input that crashes the process will crash every replica the client retries against, one after another.
- **Noisy or abusive tenants** can exhaust a shared resource (a database, a connection pool, a cache) that everyone depends on.
- **Shared dependencies**, like a single database cluster or a global queue, fail for everyone together.
- **Scaling limits:** a system that gets bigger every year eventually hits limits nobody has tested, such as metadata that no longer fits in memory or a coordination service with too many clients.

A system with 100 identical replicas behind a load balancer is resilient to *one replica* failing, but for these failure modes, its blast radius is 100%.

The idea of compartments comes from ships. A **bulkhead** divides a hull into watertight sections, so a breach floods one compartment rather than sinking the ship. In software, bulkheads usually mean separate thread pools or connection pools per dependency (covered in the resilience patterns reading). Cells apply the same idea to the whole stack.

## 2. What a cell is

AWS's Well-Architected guidance defines a cell as "a complete workload, with everything needed to operate independently." Each cell:

- runs **all the components** needed to serve its share of requests: load balancers, application servers, caches, queues, databases;
- **does not share state** with other cells;
- serves a **subset of the traffic**, chosen by a **partition key** such as customer ID or resource ID.

If you have 10 cells and one fails completely, the other 9 keep serving 90% of customers. More importantly, you can design operations around cells: deploy to one cell first, test new features on one cell, move a troublesome customer to its own cell.

Cells are different from **shards** in a database, though related. Sharding splits *one component's data*; the layers above it are still shared. A cell splits *everything*. A sharded database behind a shared fleet of application servers still has a 100% blast radius for a bad application deploy; a cellular design doesn't.

Cells also differ from **regions**. Regions exist for geography, latency and disaster recovery, and each region is usually still one big system. A region can contain many cells, and cells can be scoped to an availability zone, a region, or be global, depending on the service.

<!--diagram:cell-router-1202-->

## 3. The cell router and the partition key

Something has to send each request to the right cell. AWS's guidance calls this the **cell router** and says it should be "the thinnest possible layer": it routes requests to the right cell, and does nothing else. The router is the one component shared by all cells, so it's the remaining source of a full outage. Every feature added to it increases the risk.

A good router:

- **Looks up the partition key** in a request (from a hostname, a path, a header or a token) and maps it to a cell, using a mapping table pushed to it by the control plane and **cached locally**.
- **Keeps working when the control plane is down.** If the service that manages cell assignments is unavailable, the router keeps routing with its last known map. It can't place new customers, but existing ones are unaffected.
- **Has no business logic** and no per-request calls to databases.
- Is **deployed carefully**, since its blast radius is everything. Some systems even replicate the router per cell, using DNS (one hostname per cell, such as `cell-4.api.example.com`) so that the only global layer is DNS itself.

### Choosing the partition key

The partition key has to match what AWS calls "the grain of the service": the natural unit that requests belong to, with minimal interaction across units. Common choices:

- **Customer, tenant or account ID** in B2B SaaS. Almost every request belongs to one tenant, and tenants rarely interact.
- **Resource ID** (a queue, a table, a volume) in infrastructure services.
- **Workspace or organization** in collaboration tools.
- **User ID** in some consumer services, though social features often cut across users.

A bad partition key shows up as lots of **cross-cell traffic**: requests that need data from several cells. Each such request widens the blast radius again (a failure in cell 3 now breaks requests routed to cell 1) and complicates consistency.

### Mapping keys to cells

The mapping can be:

- **A hash** of the key, modulo the number of cells. This is simple but makes adding cells hard, because most keys move. Consistent hashing (covered in an earlier reading) reduces this.
- **A lookup table** (key → cell) stored by the control plane. This is the most common choice in practice. It lets you place customers deliberately: big customers in their own cells, new customers in the newest cell, and specific customers moved for isolation or balance.
- **Ranges** of keys per cell, which work when keys are ordered.

## 4. Sizing and placing cells

Cell size is a trade-off:

- **Smaller cells** mean a smaller blast radius and cheaper testing at full scale, but more cells to operate, more overhead per cell (each needs its own load balancer, database and so on) and more chance a big customer doesn't fit.
- **Larger cells** are more efficient but bring back the blast radius and scaling problems cells are meant to solve.

A key principle is to **cap the size of a cell** and test it at that size. Instead of a single system that grows without limit, you have many copies of a system whose maximum size you've actually load tested. Growth means adding cells, which is a known operation, rather than discovering new limits in production.

**Placement** decides which customers go in which cell. Common policies are to fill the newest cell, to balance by load rather than customer count, to isolate the largest or noisiest customers, and to separate internal or test accounts into a "canary" cell that gets changes first.

## 5. Control planes, data planes and static stability

Cell-based systems lean heavily on the distinction between two planes, which AWS uses throughout its own designs:

- The **data plane** handles the actual requests: the router and the cells.
- The **control plane** does administration: creating and deleting cells, placing and moving customers, publishing the routing map, scaling.

Control planes are usually more complex, change more often and fail more often than data planes. A design is **statically stable** if the data plane keeps working when the control plane fails. In AWS's own words in the Builders' Library article "Static stability using Availability Zones", the idea is that the system keeps operating in its current state without needing to make changes during an impairment.

For cells, this means:

- The router uses a cached routing map and doesn't call the control plane per request.
- Each cell is provisioned with enough capacity in advance, rather than relying on autoscaling (a control-plane action) to survive a failure elsewhere.
- Moving customers between cells is a control-plane operation that can be paused if it misbehaves, without affecting live traffic.

## 6. Shuffle sharding

Cells divide customers into disjoint groups. **Shuffle sharding**, described by Colm MacCárthaigh of AWS, is a way to get much stronger isolation from the same number of servers.

Imagine 8 workers serving many customers.

- **No sharding:** every customer can be sent to every worker. A poison request that crashes workers, retried across the fleet, takes all 8 down. Blast radius: 100%.
- **Regular sharding:** split the 8 workers into 4 shards of 2, and assign each customer to one shard. A poison customer kills its shard, affecting 1 in 4 customers (25%).
- **Shuffle sharding:** give each customer its own random combination of 2 of the 8 workers. There are 28 possible pairs. A poison customer kills its 2 workers, but only customers with *exactly the same pair* lose both their workers: about 1 in 28, or 3.6%. Customers that share one worker with the bad customer still have their other worker, as long as clients retry on another worker. The Builders' Library article calls this 7 times better than regular sharding.

The numbers improve rapidly with scale. **Amazon Route 53** assigns each customer's hosted zone a shuffle shard of **4** out of **2,048** virtual name servers. That allows about **730 billion** different shuffle shards, and Route 53 assigns them so that **no two customer domains share more than 2** name servers. A DDoS attack against one customer's domain saturates its 4 name servers, but every other customer still has at least 2 name servers unaffected.

Two requirements make it work:

1. **Clients must be fault tolerant**: they must retry on another member of their shard when one fails. Without retries, sharing one worker with a bad customer still hurts.
2. **Assignment must be managed**, especially for stateful systems, to guarantee limits on overlap. Random assignment gives good odds; a managed assignment (like Route 53's) gives guarantees.

Shuffle sharding and cells combine well: cells limit the blast radius of deploys and shared state, while shuffle sharding within or across cells protects against per-customer problems like poison requests or noisy neighbors.

## 7. Availability zones as cells: Slack's migration

An **availability zone (AZ)** is a set of one or more data centers within a cloud region, with independent power and networking, connected to other AZs by low-latency links. Most cloud architectures already spread replicas across three AZs. Slack's 2023 engineering post describes how they turned that into a cellular design.

The trigger was a **gray failure** on **June 30, 2021**. A network link connecting one AZ to the other AZs in `us-east-1` began to fail intermittently. It was removed automatically, then put back into service after passing automated checks, and the same faults returned hours later before the link was permanently removed. During the problem, different components had different views of which backends were healthy: some could reach a server, others couldn't. This is the definition of a gray failure, and it's much harder to handle than a clean outage, because health checks pass while users see errors.

Slack's conclusion was that they needed to be able to **remove an entire AZ from service quickly**, whatever the cause, and that this required each AZ to act as a cell. Their design goals were:

- remove as much traffic as possible from an AZ **within 5 minutes**;
- do it **without user-visible errors**;
- drain and undrain **incrementally**, in steps as small as **1%**;
- make sure the drain mechanism **doesn't depend on anything in the AZ being drained**.

The key concept was **siloing**: a service is siloed if it only receives traffic from, and sends traffic to, servers in its own AZ. A siloed service behaves like N separate copies, one per AZ, so shifting traffic away from an AZ at the edge shifts it away from the whole stack in that AZ.

The drain mechanism used Envoy's weighted clusters and dynamic runtime configuration. Slack's control plane sends new weights to the edge Envoy load balancers. Setting an AZ's weight to zero sends new requests elsewhere while in-flight requests finish, and the change propagates in seconds. Moving the most critical user-facing services to this model took about a year and a half.

The lesson for other teams: you may already have the raw material for cells in your AZ layout. What's usually missing is siloing (services calling across AZs freely) and a tested, fast way to drain.

## 8. Operating cells

### Deploying cell by cell

Cells make **staged deployment** natural. A typical rollout goes to a canary cell with internal or low-risk customers, then one production cell, waits and watches metrics, then proceeds in waves. A bad change is caught when it affects a small fraction of customers. This is the progressive delivery idea applied to infrastructure, and it works for configuration, schema changes and dependency upgrades too, not just code.

### Observability per cell

Dashboards and alerts need a **cell dimension**. An error rate of 2% globally might be 20% in one cell and zero elsewhere, and the per-cell view is what tells you whether to drain, roll back or move a customer.

### Migrating customers between cells

Customers sometimes need to move: to rebalance load, to isolate a large customer, or to empty a cell for retirement. Migration means copying the customer's data to the new cell, keeping it in sync, then switching the routing entry and draining in-flight work. It's the hardest operational capability to build, and it's similar to the live data migrations covered in the Stripe DocDB reading. Teams that build cells without migration end up with permanently unbalanced cells.

### Cross-cell concerns

Some things don't fit in a cell:

- **Global data**, such as user accounts that can belong to several tenants, billing, or a global search index.
- **Cross-tenant features**, such as sharing between organizations or Slack Connect-style shared channels.
- **Analytics** across all customers.

Common approaches are to keep these in a small number of carefully hardened global services, replicate read-only data into every cell, or move cross-tenant flows to asynchronous messaging so a cell's failure delays them rather than breaking them. Each global service is a hole in the isolation, so it should be small and stable.

## 9. Costs and when cells are worth it

Cells aren't free:

- **Duplication:** each cell needs its own databases, caches and load balancers, so overhead is higher than one shared system, especially with many small cells. (AWS's guidance notes that a cell design doesn't necessarily mean doubling infrastructure, but there is overhead.)
- **Operational complexity:** more deployments, more dashboards, more databases to patch, and new tooling for routing, placement and migration.
- **Uneven load:** one cell can run hot while others are idle, unless placement and migration are good.
- **Cross-cell features** become harder to build.

Cells tend to pay off when:

- you're a **multi-tenant service** where one tenant's problems shouldn't affect others;
- your **availability target** is high enough that a single global outage is unacceptable;
- you're **large enough** that scaling one system further means entering untested territory;
- a **natural partition key** exists with little cross-partition traffic.

For a smaller service, cheaper steps get much of the benefit: staged deploys, per-tenant rate limits and quotas, bulkheads for dependencies, and running across AZs with a tested way to drain one. Many organizations start with "AZ as a cell", as Slack did, and only move to finer-grained cells later.

## Key takeaways

- **Blast radius** is the share of users a failure affects. Redundancy doesn't shrink it for bad deploys, poison requests, noisy tenants or shared dependencies.
- A **cell** is a complete, independent copy of the workload that **shares no state** with other cells and serves a subset of customers chosen by a **partition key**.
- The **cell router** must be the **thinnest possible layer**, using a locally cached map so it keeps working when the control plane is down.
- Choose a partition key that matches the **grain of the service**; cross-cell traffic erodes isolation.
- **Cap and test cell size**; grow by adding cells. Use **static stability**: the data plane survives control plane failures.
- **Shuffle sharding** gives each customer a random subset of workers. With 2 of 8 workers, blast radius drops from 25% to about **3.6%** (1/28). **Route 53** uses 4 of **2,048** name servers (about **730 billion** combinations, no two domains sharing more than 2). Clients must retry.
- **Slack** treated **AZs as cells** after a June 2021 **gray failure**, aiming to drain an AZ in **5 minutes** in **1%** steps with Envoy weights, and siloing services within each AZ.
- Operate cells with **cell-by-cell deploys**, **per-cell metrics** and a **customer migration** capability; keep global services small.
- Cells cost **duplication and complexity**; they suit large, multi-tenant, high-availability services with a natural partition key.

## Discussion questions

1. What's the natural partition key for the main service you work on? How much traffic would cross partitions?
2. Which of your services would cause a 100% outage with a single bad deploy today? What's the cheapest way to reduce that?
3. Could you drain one availability zone in five minutes right now? What would stop you?
4. Where does shuffle sharding make more sense than cells, and where do you need both?
5. Your largest customer generates 30% of the traffic. How would you place them in a cellular design?
6. Which features in your product cut across tenants, and how would you keep them from breaking cell isolation?

## Sources

- AWS Well-Architected, ["Reducing the Scope of Impact with Cell-Based Architecture"](https://docs.aws.amazon.com/wellarchitected/latest/reducing-scope-of-impact-with-cell-based-architecture/what-is-a-cell-based-architecture.html) (cells, cell router, control plane, partition key)
- Colm MacCárthaigh, ["Workload isolation using shuffle-sharding"](https://aws.amazon.com/builders-library/workload-isolation-using-shuffle-sharding), Amazon Builders' Library, December 2019
- Colm MacCárthaigh, ["Shuffle Sharding: Massive and Magical Fault Isolation"](https://aws.amazon.com/blogs/architecture/shuffle-sharding-massive-and-magical-fault-isolation), AWS Architecture Blog, April 2014
- Cooper Bethea, ["Slack's Migration to a Cellular Architecture"](https://slack.engineering/slacks-migration-to-a-cellular-architecture/), Slack Engineering, August 2023
- Becky Weiss and Mike Furr, "Static stability using Availability Zones", Amazon Builders' Library
- AWS Well-Architected Reliability Pillar, REL10: "Use bulkhead architectures to limit scope of impact"
- P. Huang et al., "Gray Failure: The Achilles' Heel of Cloud-Scale Systems", HotOS 2017
- Michael Nygard, *Release It!* (Pragmatic Bookshelf, 2nd ed. 2018), on bulkheads
- Peter Vosshall, "How AWS Minimizes the Blast Radius of Failures", AWS re:Invent 2018

*Note on verification: the AWS cell definitions and router principles, the shuffle-sharding examples and Route 53 numbers, and Slack's incident timeline, design goals, siloing and drain mechanism were read from the linked pages today. The static stability article, the Reliability Pillar entry, the gray failure paper, Nygard's book and the re:Invent talk are cited from memory and weren't re-fetched; DoorDash's and Roblox's cellular work is mentioned only in passing for the same reason.*
