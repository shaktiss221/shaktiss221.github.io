---
title: "Inside the Kubernetes control plane: watches, reconcile loops and how it falls over"
date: 2026-12-10
summary: How Kubernetes turns a YAML file into running containers, and what that design teaches about building control planes in general. Covers desired versus actual state, etcd revisions and watches, the API server request path, optimistic concurrency and server-side apply, the watch cache and consistent reads from cache, informers and work queues, level-triggered reconciliation, owner references and finalizers, the scheduler's filter and score cycle, kubelets and node leases, API Priority and Fairness, the OpenAI December 2024 outage, scaling limits, and a checklist for writing controllers that don't hurt the cluster.
tags: infrastructure, distributed systems
daily: true
---

Most backend engineers use Kubernetes every day and treat it as a black box: you `kubectl apply` a Deployment and, a few seconds later, pods are running. Behind that is one of the most widely copied designs in infrastructure: a **declarative control plane** built from a strongly consistent store, a single API front door, and dozens of independent **control loops** that each watch for changes and nudge the world toward what was asked for. Understanding that design pays off twice. It explains the behaviour you see in production (why a pod is stuck in `Terminating`, why your operator hammers the API server, why a cluster can keep serving traffic with its control plane down but can't heal), and it gives you a pattern you can reuse when you build your own control planes for databases, tenants, or feature rollouts. This reading walks through the pieces in the order a request touches them, then looks at how the whole thing fails, using OpenAI's December 2024 outage as the case study.

## 1. Desired state, actual state, and the loop between them

There are two ways to tell a system what to do.

An **imperative** API takes commands: "start three containers on these machines". The caller is responsible for what happens when a machine dies halfway, when a command is retried, or when two callers send conflicting commands.

A **declarative** API takes goals: "there should be three replicas of this container". The system stores the goal, compares it with reality, and keeps acting until they match. If a machine dies an hour later, the difference reappears and the system acts again. No caller has to be around.

Kubernetes is declarative all the way down. Every object has, by convention, a **spec** (what you want, written by users or higher-level controllers) and a **status** (what is true, written by the controller responsible for it). The job of the control plane is to drive status toward spec, forever.

The architecture that does this has a small number of moving parts, shown in the diagram:

<!--diagram:k8s-control-loop-1210-->

- **etcd** stores every object and is the only durable state.
- **kube-apiserver** is the only component that talks to etcd. It authenticates, authorises, validates and stores requests, and serves **watches** so others learn about changes.
- **Controllers** (most of them bundled in kube-controller-manager, plus any operators you install) each own one kind of object. They watch the objects they care about and create, update or delete other objects to make status match spec.
- **kube-scheduler** is a controller with a narrow job: for every pod without a node, pick a node and record the choice.
- **kubelet** runs on every node, watches for pods bound to its node, starts and stops containers, and reports status.

Notice what is missing: there is no orchestrator that calls components in order. The Deployment controller does not call the scheduler, and the scheduler does not call the kubelet. Each component only reads and writes objects through the API server. They coordinate through **shared state**, not messages. That is what makes the system robust to any single component restarting, and it is also why an overloaded API server hurts everything at once.

## 2. etcd: one consistent store with a history

etcd is a key-value store replicated with **Raft** (see the Raft reading for how that works). Every write goes through the leader and is committed once a majority of members have it on disk, so etcd survives the loss of a minority of members and never serves two different values for the same key at the same revision.

Two etcd features shape the whole of Kubernetes:

- **Revisions.** etcd keeps a single, cluster-wide, monotonically increasing **revision** counter. Every write increments it and every key records the revision at which it was last modified. Kubernetes exposes this to clients as an object's **resourceVersion**. You should treat resourceVersion as an opaque string, but under the hood it is the etcd revision, which is why it is comparable within one cluster.
- **Watch.** A client can ask etcd for every change to a key prefix **starting at a given revision**. Because etcd keeps a history of recent revisions (multi-version concurrency control, compacted periodically), a client that was briefly disconnected can resume exactly where it left off and not miss anything. If it asks for a revision that has already been compacted away, it gets an error and has to start over from a fresh read.

etcd is deliberately small. It holds the whole dataset in a single B+tree file (bbolt) that is memory-mapped, it has a storage quota (the default backend quota is 2 GB, and the etcd docs suggest not going above 8 GB), and every write needs an fsync on a majority of members. That means etcd performance is mostly about **disk latency** and **dataset size**. Large clusters typically put etcd on dedicated fast SSDs, run regular defragmentation after compaction, and sometimes store high-churn `Event` objects in a separate etcd cluster so they don't crowd out everything else.

The lesson for your own designs: a control plane wants a small, strongly consistent store with a change feed and a revision number. etcd, ZooKeeper, Consul, FoundationDB, or a Postgres table with a sequence and logical decoding can all play this role. Do not put bulk data in it.

## 3. The API server: the only door

Every read and write, from `kubectl`, from controllers, from kubelets, goes through kube-apiserver. A write passes through a pipeline:

1. **Authentication**: who is this? (client certificates, service-account tokens, OIDC).
2. **Authorization**: may they do this verb on this resource in this namespace? (usually RBAC, sometimes webhooks).
3. **Mutating admission**: built-in plugins and **mutating webhooks** may change the object, for example injecting a sidecar or default resource limits.
4. **Schema validation** of the object.
5. **Validating admission**: built-in plugins, **validating webhooks**, and since recent releases **ValidatingAdmissionPolicy** written in CEL, which runs in-process. Any of them can reject the request.
6. **Storage**: the object is serialised and written to etcd with a compare-and-swap on its resourceVersion.

Webhooks deserve a warning. They are remote calls in the write path of every matching request. A slow webhook slows every pod creation; a webhook whose backend is down will, if its `failurePolicy` is `Fail`, block those writes entirely. A classic self-inflicted outage is a webhook that matches pods in the namespace where the webhook's own pods run: the webhook's pods die, they can't be recreated because the webhook is down, and the cluster is stuck until someone deletes the webhook configuration. Scope webhooks narrowly with selectors, set short timeouts, and exclude system namespaces.

### Optimistic concurrency

Two controllers might update the same object at once. Kubernetes uses **optimistic concurrency**: an update must carry the resourceVersion the client read. If the object has changed since, etcd's compare-and-swap fails and the API server returns **409 Conflict**. The client is expected to re-read and retry. There are no locks to leak and no long-held transactions, which is exactly what you want when hundreds of independent loops write to the same store. Controllers see conflicts all the time and treat them as normal.

### Server-side apply and field ownership

Optimistic concurrency stops lost updates, but it doesn't say who owns which part of an object. If a Horizontal Pod Autoscaler sets `replicas: 7` and someone later re-applies a YAML file that says `replicas: 3`, who should win? **Server-side apply** (GA since 1.22) tracks a **field manager** for every field. Applying a field that another manager owns is a conflict unless you force it. That turns implicit fights between tools into explicit, inspectable ownership, and it is the right default for controllers that only want to manage a few fields of an object others also touch.

### The watch cache

If every watch and list went straight to etcd, etcd would melt. Instead, the API server keeps a **watch cache** per resource type: it holds one etcd watch per type, keeps the current objects plus a sliding window of recent changes in memory, and fans those changes out to every client watch. A thousand kubelets watching pods cost etcd one watch, not a thousand.

Reads are trickier. A plain `LIST` in Kubernetes defaults to being **strongly consistent**: it must reflect every write committed before it. Historically the API server served those by doing a quorum read from etcd, which for a large resource means reading and deserialising every object, then filtering by label or field selector in the API server's memory. A kubelet that wants "pods on my node" still caused the server to process every pod in the cluster. Clients could pass `resourceVersion=0` to read from the cache instead, but then they accepted possibly stale data.

Kubernetes 1.31 promoted **consistent reads from cache** to beta. The API server asks etcd for its current revision (using etcd's progress notifications), waits until its watch cache has caught up to at least that revision, and then answers from memory. Same guarantee, without the quorum read and the full deserialisation. It is a nice example of a general trick: if you have a cache fed by an ordered change stream, you can serve consistent reads by waiting until the cache reaches the store's latest position.

### LIST is the expensive verb

A watch is cheap once established. A LIST of a big resource is not: the server builds the whole response in memory before sending it. Kubernetes' own blog post on API streaming describes a synthetic test where the API server ran out of memory while serving only 16 informers listing a large resource at once. The usual triggers are many clients relisting at the same time, for example after an API server restart or a network blip. Two mitigations exist: **pagination** (`limit` and `continue`) for ordinary lists, and **streaming lists** (the WatchList feature, introduced as alpha in 1.27), where an informer opens a watch with `sendInitialEvents=true`, receives the current objects as a stream of ADDED events, and gets a bookmark marking the end of the initial state. The server never has to hold the full list in memory.

## 4. Informers: how clients watch without drowning

Controllers almost never call LIST and GET in a loop. They use an **informer** (in Go, from client-go; other languages have equivalents), which implements the **list-then-watch** pattern:

1. **List** all objects of a type, remembering the resourceVersion of the list.
2. **Watch** from that resourceVersion, applying each ADDED, MODIFIED and DELETED event to a local in-memory **cache** (an indexed store).
3. If the watch breaks, **resume** from the last resourceVersion seen. If the server says that version is too old (**410 Gone**, because the history was compacted), **relist** from scratch.
4. Periodic **bookmark** events from the server carry a fresh resourceVersion even when nothing changed, so a quiet watch can still resume from a recent point instead of falling off the end of the history.

The controller then reads from its local cache, which costs nothing, and only writes go to the API server. **Shared informers** let all controllers in one process share a single watch and cache per resource type, which is why kube-controller-manager can run dozens of controllers without opening dozens of watches for pods.

Events from the informer do not trigger work directly. They push a **key** (usually `namespace/name`) onto a **work queue**. The work queue has three properties worth copying in any event-driven system:

- **Deduplication.** If the same key is added ten times before a worker picks it up, it is processed once.
- **No concurrent processing of the same key.** A key being processed is not handed to a second worker; if it is re-added meanwhile, it is processed again afterwards.
- **Rate-limited retries.** A failed key is re-queued with per-item exponential backoff, plus an overall rate limit, so a broken object doesn't spin a worker at 100% and hammer the API server.

Informers can also **resync**: periodically re-enqueue every object in the cache even if nothing changed. That is a safety net for controllers whose logic depends on things outside Kubernetes. Resync replays the local cache, not the server, so it doesn't add API load. It just gives the reconcile loop another chance.

## 5. Reconciliation: level-triggered, idempotent, restartable

A controller's worker pops a key and calls **Reconcile(key)**. A good reconcile function looks the same in almost every controller:

1. **Observe.** Read the object from the cache. If it's gone, clean up anything that belongs to it and stop.
2. **Diff.** Compute what should exist given the spec, and compare it with what does exist (also read from caches).
3. **Act.** Create, update or delete child objects, or call an external API, to close the gap. Do the minimum.
4. **Record.** Write `status` (with `observedGeneration` and conditions) so humans and other controllers can see progress.

The crucial property is that reconcile is **level-triggered**, not edge-triggered. It doesn't ask "what event just happened?" but "given everything I can see now, what should I do?". Kubernetes inherited this idea from Google's Borg and Omega experience, and the reason is resilience: watches drop events, controllers crash, leaders change. An edge-triggered controller that misses the "pod deleted" event never recovers. A level-triggered controller that misses it just notices, on its next reconcile, that it has two pods when it wanted three.

Level-triggered logic only works if reconcile is **idempotent**. Running it twice in a row must not create two of anything. In practice that means deterministic names for child objects, creating with "already exists" treated as success, and checking state before calling external systems (or using idempotency keys when you can't).

### How a Deployment becomes containers

The chain of controllers for an ordinary Deployment shows the pattern composing:

- The **Deployment controller** sees a Deployment and ensures a **ReplicaSet** exists for the current pod template (and scales old ReplicaSets down during a rolling update).
- The **ReplicaSet controller** sees a ReplicaSet wanting 3 replicas with 1 matching pod and creates 2 **Pod** objects with no node assigned.
- The **scheduler** sees unscheduled pods and writes a **binding** for each.
- The **kubelet** on each chosen node sees a pod bound to it, pulls images, starts containers, and updates pod status.
- The **EndpointSlice controller** sees ready pods matching a Service and updates endpoints, which kube-proxy and CoreDNS watch to route traffic.

No component knows about the others. Delete one pod and only the ReplicaSet controller notices and creates a replacement.

### Owner references, garbage collection and finalizers

Children record their parent in **ownerReferences**. The **garbage collector** controller deletes objects whose owners are gone, so deleting a Deployment cascades to its ReplicaSets and pods without the Deployment controller doing it.

**Finalizers** let a controller block deletion until it has cleaned up something outside Kubernetes, such as a cloud load balancer or a database. Deleting an object with finalizers only sets `deletionTimestamp`. The responsible controller sees that, does its cleanup, and removes its finalizer, and only then does the object disappear. When the controller is gone or buggy, the object sits in `Terminating` forever, which is the most common reason people find themselves editing finalizers by hand. Removing a finalizer by hand skips the cleanup, so check what it was protecting first.

### One active instance: leader election

Most controllers must not run twice at once, or two instances would fight. Controllers run several replicas for availability and use **leader election** on a `Lease` object: the leader renews the lease every few seconds, and if it stops, another replica takes over after the lease expires. The distributed locks reading covers why this is a lease rather than a lock and why a paused former leader can still issue a stale write; Kubernetes controllers mostly get away with it because their actions are idempotent and protected by resourceVersion checks.

## 6. The scheduler

The scheduler is a controller whose reconcile is "find a node for this pod". It keeps an active queue of pending pods, ordered by priority, and runs a **scheduling cycle** for one pod at a time:

1. **Filter.** Remove nodes that can't run the pod: not enough free CPU or memory requests, taints the pod doesn't tolerate, node selectors and required affinity that don't match, ports in use, volume topology.
2. **Score.** Rank the remaining feasible nodes with weighted plugins: spread pods across zones and nodes (topology spread), prefer nodes that already have the image, balance resource use, honour preferred affinity.
3. **Reserve and bind.** Pick the best, update the scheduler's own cache as if the pod were already there ("assume"), and asynchronously write the binding through the API server. Assuming lets the next cycle start immediately instead of waiting for the write to round-trip.

All of this is built on the **scheduling framework**, a set of extension points (PreFilter, Filter, PostFilter, PreScore, Score, Reserve, Permit, PreBind, Bind) where plugins live. The built-in behaviour is itself a set of plugins, so custom scheduling (gang scheduling for ML jobs, bin-packing for cost) is usually a plugin or a second scheduler rather than a fork.

Two details matter at scale:

- **Scoring a subset.** In a 5,000-node cluster, scoring every feasible node for every pod is wasteful. The scheduler stops filtering once it has found "enough" feasible nodes, controlled by `percentageOfNodesToScore`; by default it uses an adaptive percentage that shrinks as the cluster grows. You trade a slightly less optimal placement for much higher throughput.
- **Preemption.** If no node fits a high-priority pod, the PostFilter step looks for lower-priority pods to evict to make room. Priority classes are therefore a real operational tool, and a missing one can make critical system pods wait behind batch jobs.

The scheduler only decides placement based on **requests**, not actual usage. A node full of pods with tiny requests and large real usage looks empty to the scheduler. Getting requests roughly right is the single biggest lever on both reliability and cost.

## 7. Kubelets, node health and the data plane

Each kubelet watches pods bound to its node (a filtered watch, which is why consistent reads from cache helped so much). It talks to the container runtime through the CRI, mounts volumes, runs probes, and writes pod status back.

Node health uses two signals. The kubelet updates its **Node status** when something changes or periodically, and renews a small **Lease** object in the `kube-node-lease` namespace every few seconds. Leases are cheap to write, which keeps heartbeat traffic off the large Node objects. The **node lifecycle controller** watches those leases; if one isn't renewed for a grace period, the node is marked `NotReady` or `Unknown` and tainted, and pods on it become eligible for eviction after their toleration period (300 seconds by default for the standard not-ready and unreachable taints). That delay is deliberate: a short network blip should not trigger a cluster-wide rescheduling storm.

Here is the architectural point that matters most for outages. Once pods are running, the **data plane** (containers, the node's networking rules, the kernel) does not need the control plane to keep serving traffic. If the API server disappears, running pods keep running, kube-proxy keeps its last rules, and requests keep flowing. What stops is **change**: no new pods, no rescheduling of failed ones, no scaling, no endpoint updates. AWS calls this property **static stability**, and it's covered in the cell-based architecture reading.

The catch is any data-plane path that **quietly depends on the control plane**. Cluster DNS is the usual one: CoreDNS answers service names from data it watches through the API server. If CoreDNS restarts while the API server is down, or its caches expire and it can't refresh, service discovery fails for everything, even though the pods themselves are healthy. Admission webhooks for pod creation, secrets fetched at start-up, and autoscalers are other examples. Keep a list of them for your clusters.

## 8. Protecting the API server

Because every component shares the API server, one misbehaving client can starve the rest. Kubernetes has layers of defence:

- **Client-side rate limits.** client-go applies a default QPS and burst limit per client, and well-behaved controllers read from informer caches instead of the server.
- **Pagination and streaming lists** to bound memory for large reads (section 3).
- **API Priority and Fairness (APF)**, GA since Kubernetes 1.29. Each request is classified by a **FlowSchema** (based on user, group, verb and resource) into a **priority level** with a share of the server's concurrency. Within a priority level, requests are split into **flows** (for example per user or per namespace), and **shuffle sharding** assigns each flow to a few queues so one noisy flow can't fill every queue. Expensive requests occupy more than one **seat**: a LIST that touches many objects counts as more work than a GET. The default configuration puts leader election and node heartbeats in high-priority levels with guaranteed capacity, and lumps unknown workloads into lower ones. The same shuffle-sharding idea appears in the cell-based architecture reading.

APF protects CPU and concurrency well. As the API streaming post itself points out, it protects **memory** less well, because a single large LIST can allocate a lot regardless of how many seats it holds. That is why the streaming and consistent-cache work matters.

When you write a controller or a DaemonSet that talks to the API server, assume you are a guest:

- Use **shared informers** and read from the cache. Never poll with LIST.
- Use **field and label selectors** to watch only what you need, especially from per-node agents.
- **Rate-limit and back off** on errors; a retry storm from a DaemonSet on 5,000 nodes is a denial-of-service attack.
- Avoid **per-node work that scales with cluster size**. A DaemonSet that lists all pods from every node creates load proportional to nodes times pods, which is quadratic.
- Give your service account its own **FlowSchema** so its traffic can be throttled without affecting system components.

## 9. Case study: OpenAI, 11 December 2024

On 11 December 2024 OpenAI's API, ChatGPT and Sora were badly degraded or unavailable for about four hours, from 3:16 PM to 7:38 PM Pacific time. OpenAI's public write-up is short and very instructive, because the trigger was an attempt to improve observability.

**What happened.** A new telemetry service was deployed to collect detailed Kubernetes control-plane metrics. Its configuration caused **every node** in each cluster to run resource-intensive Kubernetes API operations whose cost **grew with cluster size**. That is the per-node, cluster-sized pattern from section 8. In clusters with thousands of nodes, the combined load overwhelmed the API servers, and the control plane in most large clusters went down.

**Why the data plane fell too.** The workloads themselves did not need the control plane, but **DNS-based service discovery did**. Node-level DNS caching hid the problem for about **20 minutes**; then cached records expired, services began failing to find each other, and the flood of cache misses added more load. The delay also meant the rollout to all clusters (applied between 2:51 and 3:20 PM) was nearly finished before the impact was obvious.

**Why it took hours.** OpenAI detected the problem within minutes. Fixing it meant deleting the telemetry service, and deleting anything requires the API server, which was overloaded. Engineers had to reduce load first: scaling clusters down, **blocking network access to the Kubernetes admin APIs** to stop new expensive requests, and scaling up the API servers. Only then could they remove the service. Recovery was slowed further when many services tried to download resources at once as clusters came back, a thundering herd at start-up.

**Why testing missed it.** The load only became dangerous in the largest clusters, and staging didn't reproduce that scale. Pre-deployment checks watched CPU and memory of the new service, not the **API server load** it created.

**What they changed.** Phased rollouts for infrastructure changes with control-plane health monitoring; fault-injection tests, including running the data plane without the control plane for longer; **break-glass access** to the API servers under any load; decoupling service discovery from Kubernetes DNS; and rate-limiting cluster start-up plus regular exercises replacing whole clusters.

Read against the earlier sections, each lesson maps onto the architecture:

- The API server is a **shared dependency**. Load tests for anything that talks to it must measure API server cost, at production cluster size.
- Per-node agents must avoid work that grows with cluster size and should use filtered informers.
- The data plane is only statically stable if you **audit hidden dependencies** like DNS.
- You need a **way in** when the front door is jammed: break-glass credentials in a high-priority FlowSchema, out-of-band access, or the ability to shed load at the network.
- Configuration and infrastructure changes deserve the same staged rollout as code (see the config-changes and progressive-delivery readings).

## 10. Scale limits and operating notes

The upstream "considerations for large clusters" page describes the envelope Kubernetes is tested for: up to **5,000 nodes**, no more than **110 pods per node**, no more than **150,000 total pods**, and no more than **300,000 total containers**. Managed providers publish their own, sometimes higher, limits for their tuned control planes. Most organisations hit other limits first: the number of objects of a given type, the size of a single object (etcd's default request size limit is about 1.5 MiB, which is why huge ConfigMaps and CRDs fail), and API request rates from their own controllers.

Operational habits that pay off:

- **Watch the control plane like a production service.** API server request latency by verb and resource, APF rejected and queued requests, inflight requests, etcd fsync and commit latency, database size, and leader changes.
- **Count your clients.** Know which service accounts generate the most API load (APF metrics and audit logs both help). New operators are the usual suspects.
- **Treat CRDs as schema.** Every CRD adds a resource to watch and store. Objects that change every few seconds (metrics, heartbeats) belong somewhere else.
- **Keep webhooks boring.** Narrow selectors, short timeouts, high availability, and system namespaces excluded.
- **Plan for whole-cluster loss.** Many teams now run several smaller clusters instead of one huge one, both to stay well inside the limits and to make a control-plane failure a partial outage (the cell idea again).

## 11. Using the pattern outside Kubernetes

The control-plane pattern works well beyond container scheduling. Database-as-a-service platforms, tenant provisioning, DNS and certificate management, and feature-flag rollouts all fit "store desired state, run loops that converge". If you build one, borrow the parts that made Kubernetes work:

- One **strongly consistent store** with a revision number and a change feed; small objects only.
- One **API layer** that validates, authorises and versions writes, with optimistic concurrency on a version field.
- **Spec and status** separated, with `observedGeneration` so you can tell whether status reflects the latest spec.
- **Informer-style caches**: list once, watch from a revision, resume, relist when told the history is gone.
- **Work queues** with deduplication, per-key serialisation and backoff.
- **Level-triggered, idempotent reconcile** functions, plus periodic resync as a safety net.
- **Ownership and finalizers** for cleanup, and leases for single-active controllers.
- **Fairness and priority** at the API layer before you need them.
- A data plane that keeps working when the control plane doesn't, with its hidden dependencies written down.

## Key takeaways

- Kubernetes is a declarative system: objects carry a spec and a status, and independent controllers continuously drive status toward spec. Components coordinate through shared state in the API server, never by calling each other.
- etcd's revisions and watch stream are the foundation: resourceVersion is the revision, watches resume from it, and a compacted history means a 410 and a relist.
- The API server is the single front door. It runs authn, authz, admission (watch out for webhooks), validation and optimistic concurrency, and serves watches from a cache. Since 1.31, consistent reads can be served from that cache too.
- Informers (list, then watch, cache locally) plus work queues (dedupe, per-key serialisation, backoff) make controllers cheap for the API server. LIST is the expensive verb.
- Reconcile is level-triggered and idempotent, so missed events, crashes and leader changes heal themselves. Owner references, garbage collection, finalizers and lease-based leader election complete the toolkit.
- The scheduler filters and scores nodes using requests, not usage, and samples nodes at scale.
- The data plane is statically stable only if nothing in it, especially DNS, depends on the control plane. OpenAI's December 2024 outage combined a per-node agent with cluster-sized API load and a hidden DNS dependency, and recovery needed access to the very API servers that were overloaded.

## Discussion questions

1. Your team is writing an operator that provisions a managed database for each `Database` custom resource. Sketch its reconcile function. Where do you need idempotency keys, what goes in status, and what does the finalizer protect?
2. A DaemonSet on every node needs to know about Services in the cluster. How would you design its API usage so that load doesn't grow with nodes times services? What would you measure in a load test?
3. Why does Kubernetes default LIST to strongly consistent reads, when most controllers are happy with an eventually consistent cache? What could go wrong if the kubelet read a stale pod list after a restart?
4. If your production cluster's API server became unavailable right now, what would keep working and what would break within 5 minutes, 30 minutes and 4 hours? Which dependencies would you have to look up to answer that?
5. Where else in your systems could a "desired state plus reconcile loop" replace an imperative workflow or a cron job, and what would you need for the consistent store and change feed?

## Sources

- OpenAI status page, public incident write-up for the 11 December 2024 outage. https://status.openai.com/incidents/ctrsv3lwd797/write-up
- Kubernetes blog, "Kubernetes 1.31: Consistent Reads from Cache (beta)", 15 August 2024, and KEP-2340. https://kubernetes.io/blog/2024/08/15/consistent-read-from-cache-beta/
- Kubernetes blog, "Enhancing Kubernetes API Server Efficiency with API Streaming", 17 December 2024, and KEP-3157. https://kubernetes.io/blog/2024/12/17/kube-apiserver-api-streaming/
- Kubernetes documentation: "Considerations for large clusters", "API Priority and Fairness", "Controllers", "Garbage Collection", "Finalizers", "Server-Side Apply", "Scheduling Framework", "Node heartbeats", "Leases", "Dynamic Admission Control". https://kubernetes.io/docs/
- KEP-1040, "Priority and Fairness for API Server Requests".
- etcd documentation: data model, revisions and watch, system limits and quotas, maintenance (compaction and defragmentation). https://etcd.io/docs/
- client-go: informers, reflectors and work queues (k8s.io/client-go/tools/cache and util/workqueue); Kubebuilder book on controllers and reconcile.
- Brendan Burns, Brian Grant, David Oppenheimer, Eric Brewer, John Wilkes, "Borg, Omega, and Kubernetes", ACM Queue, 2016.
- Abhishek Verma et al., "Large-scale cluster management at Google with Borg", EuroSys 2015.
- AWS Builders' Library, "Static stability using Availability Zones".

*Verification note: the OpenAI incident timeline, cause, remediation and follow-ups were checked against OpenAI's write-up today, as were the problem statements and the 1.31 beta status of consistent reads from cache and the API streaming post's 16-informer test. The other version numbers (WatchList alpha in 1.27, APF GA in 1.29, server-side apply GA in 1.22), the scale limits (5,000 nodes, 110 pods per node, 150,000 pods, 300,000 containers), etcd's 2 GB default and 8 GB suggested quota and ~1.5 MiB request limit, the 300-second default eviction toleration, and the descriptions of client-go internals and scheduler extension points come from memory of the docs. They are well established but should be confirmed against the docs for your Kubernetes version.*
