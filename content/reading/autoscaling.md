---
title: "Autoscaling: control loops, lag, and how it goes wrong"
date: 2027-01-01
summary: How autoscaling works and why it fails. Covers autoscaling as a feedback control loop, the lag between a spike and useful capacity, choosing signals (CPU, concurrency, queue depth, latency), the Kubernetes HPA formula, tolerance and stabilization, cluster autoscaling and Karpenter, warm pools and headroom, scheduled and predictive scaling (AWS's 14-day history and 48-hour forecast), scaling stateful and queue workers, scale-in safety, Slack's January 4 2021 outage where autoscaling and provisioning amplified a network problem, failure patterns, and a checklist.
tags: infrastructure, case study, observability
daily: true
---

Autoscaling promises that capacity follows demand automatically: add servers when traffic rises, remove them when it falls, pay only for what you use. It mostly delivers, and it also features in a surprising number of outage reports. On the first working Monday of 2021, Slack's autoscaler first removed web servers because CPU looked low, then tried to add about 1,200 of them in fifteen minutes, overwhelming the service that configures new instances, while the real problem was an overloaded network gateway. The lesson isn't that autoscaling is bad. It's that an autoscaler is a **feedback controller** acting on noisy, delayed signals, with slow actuators, inside a system that can fail in ways the controller doesn't understand. This reading covers how autoscalers work, where the delay comes from, which signals to scale on, Kubernetes' pod and node autoscalers, predictive and scheduled scaling, the Slack outage in detail, and a checklist for autoscaling that helps instead of hurts.

## 1. Autoscaling is a control loop

Every autoscaler runs the same loop:

1. **Measure** a signal: CPU utilization, requests per second per instance, in-flight requests, queue depth, latency.
2. **Compare** it with a target: "keep CPU near 60%," "keep 100 in-flight requests per pod," "keep queue age under 30 seconds."
3. **Decide** a new capacity, subject to limits, step sizes and cooldowns.
4. **Act**: launch or terminate instances, pods or containers.
5. Wait, then measure again.

Control theory has a lot to say about loops like this. A controller that reacts too strongly **oscillates** (scale up, overshoot, scale down, undershoot). One that reacts too weakly **lags**. Delay between acting and seeing the effect makes both worse: if new capacity takes five minutes to show up in the metric, a naive controller keeps adding capacity for those five minutes. Real autoscalers handle this with **tolerances** (don't act on small deviations), **stabilization windows** (don't scale down on a momentary dip), **cooldowns** and **warm-up periods** (don't count new instances until they're useful), and limits on how fast capacity can change.

Autoscaling also assumes that **adding capacity relieves the bottleneck**. That holds when the bottleneck is the thing you're scaling: CPU on stateless web servers, workers draining a queue. It fails when the bottleneck is a shared dependency (a database, a network gateway, a third-party API). Adding clients then adds load to the real bottleneck and makes things worse.

## 2. Where the lag comes from

<!--diagram:autoscaling-lag-0101-->

Between "load went up" and "new capacity is serving traffic" sit several delays:

- **Metric pipeline.** Metrics are scraped or pushed, aggregated and often averaged over a window. Cloud monitoring commonly works at one-minute resolution; Kubernetes' metrics-server refreshes resource metrics at intervals of tens of seconds.
- **Decision.** The autoscaler evaluates on a period (the Kubernetes HPA's default sync period is 15 seconds) and may require several consecutive breaches before acting.
- **Provisioning.** A cloud API call, placement, possibly a quota check. Pods may wait for a node; nodes take minutes to boot and join a cluster.
- **Start-up and warm-up.** Pulling a container image, starting the runtime, loading configuration, opening connection pools, warming caches, and for JVM services JIT compilation. A new instance is often slower than old ones for its first minutes.
- **Admission.** Readiness and health checks must pass, and load balancers may ramp traffic up slowly (slow start, covered in the load balancing reading).

End to end, this ranges from seconds (adding a pod to a node with room) to many minutes (a new VM with a large image and a cold cache). For traffic that doubles in a minute, reactive autoscaling alone can't keep up. Something else must absorb the gap: **headroom** (running below full utilization), **buffers** (queues), **load shedding**, or **prediction**.

## 3. Choosing what to scale on

The signal matters more than the algorithm.

- **CPU utilization.** The default everywhere, and fine for CPU-bound stateless services. It misleads when work is I/O-bound: a service waiting on a slow database has *low* CPU while it's drowning. Slack's outage turned on exactly this.
- **Requests per second per instance.** Good when cost per request is stable and you've load-tested to know capacity per instance. AWS target tracking supports this directly with load balancer request counts.
- **Concurrency (in-flight requests or busy workers).** Little's law says concurrency equals throughput times latency, so concurrency rises both when traffic rises and when latency rises. That makes it a sensitive signal for saturation, and it's what Knative and many serverless platforms scale on. But it also rises when a *dependency* slows down, which can trigger scale-up that doesn't help (section 8).
- **Queue depth or age.** For workers, scale on the backlog per worker or the age of the oldest message (see the job queues reading). KEDA (Kubernetes Event-Driven Autoscaling) scales on Kafka lag, SQS depth and dozens of other sources, including scaling to zero.
- **Latency.** The signal users feel, but a poor direct scaling input, because latency can rise for reasons more capacity won't fix.
- **Custom business metrics:** active sessions, concurrent streams, players per game server.

Good practice: scale on a **leading, capacity-relevant** signal (requests, concurrency, queue backlog), use CPU as a backstop, and **never scale in on a single signal** that can drop for the wrong reasons. Whatever you choose, load-test to find the value at which an instance actually saturates, and set targets comfortably below it.

## 4. Kubernetes: pods, then nodes

Kubernetes splits autoscaling into layers.

**Horizontal Pod Autoscaler (HPA).** The core formula, from the Kubernetes documentation:

`desiredReplicas = ceil(currentReplicas × currentMetricValue / desiredMetricValue)`

If 10 pods average 90% CPU against a 60% target, the HPA wants `ceil(10 × 90/60) = 15`. Details that matter:

- **Tolerance:** by default, no action if the ratio is within 0.1 of 1.0 (configurable), to avoid flapping.
- **Sync period:** 15 seconds by default.
- **Unready and starting pods:** for CPU, pods that aren't ready yet, or whose latest metric predates readiness, are set aside (an initial readiness delay of 30 seconds by default), so start-up CPU spikes don't trigger more scaling. Pods with missing metrics are treated conservatively: assumed to be at 100% of target when scaling down and 0% when scaling up, damping the decision.
- **Multiple metrics:** the HPA computes a desired count for each and takes the largest.
- **`behavior`:** the `autoscaling/v2` API lets you set scale-up and scale-down policies separately (for example, "add at most 100% or 4 pods per 15 seconds," "remove at most 10% per minute") and stabilization windows. Scale-down uses a five-minute stabilization window by default: the HPA picks the highest recommendation from the last five minutes, so a brief dip doesn't remove pods.

**Vertical Pod Autoscaler (VPA)** adjusts CPU and memory requests based on observed usage. It's useful for right-sizing, but historically required restarting pods to apply changes (in-place resizing is arriving in newer Kubernetes versions). Don't let VPA and HPA both act on CPU for the same workload.

**Node autoscaling.** More pods need somewhere to run. The **Cluster Autoscaler** adds nodes when pods are unschedulable and removes underused nodes whose pods can move elsewhere, working through node groups (cloud autoscaling groups). **Karpenter** (started at AWS, now a Kubernetes SIG project) skips node groups and launches right-sized instances directly for pending pods, and consolidates workloads onto fewer or cheaper nodes. Either way, node scaling is the slow layer, so pod scaling that depends on new nodes inherits minutes of delay.

**Overprovisioning trick.** Run low-priority "placeholder" pods that reserve spare capacity. When real pods need room, the scheduler evicts the placeholders immediately, real pods start in seconds, and the evicted placeholders become pending and trigger node scale-up in the background. It's headroom you can size explicitly.

## 5. Headroom, warm pools and fast starts

Because reactive scaling lags, every reliable setup keeps some headroom:

- **Target utilization below saturation.** If an instance saturates at 80% CPU, target 50–60%. The gap absorbs spikes while new capacity arrives. The right gap depends on how fast your traffic can rise compared with how fast you can add capacity.
- **Minimum capacity.** Set minimums to survive the loss of an availability zone at peak (N+1 across zones), not just the quietest hour.
- **Warm pools.** AWS EC2 Auto Scaling warm pools keep pre-initialized instances stopped or running, so scale-out skips most of the boot. Similar ideas exist elsewhere: pre-pulled images, pre-warmed Lambda (provisioned concurrency), standby pods.
- **Faster starts.** Smaller images, lazy-loaded or pre-pulled image layers, snapshotting runtimes (AWS Lambda SnapStart, CRaC for the JVM), ahead-of-time compilation, and readiness checks that reflect real readiness.
- **Shed load gracefully.** When capacity can't catch up, reject some work quickly (429 or 503 with Retry-After) rather than letting every request time out. The resilience patterns reading covers load shedding and adaptive concurrency limits.

## 6. Scheduled and predictive scaling

Much traffic is predictable: daily cycles, weekday peaks, the top of the hour, a marketing email at 9:00, a sports event, the first Monday after the holidays.

**Scheduled scaling** raises minimum capacity at known times ("at 08:45 on weekdays, min 40"). It's crude but effective, and it's what you want before a launch or a known event.

**Predictive scaling** learns the pattern. Netflix described **Scryer** in 2013, a predictive autoscaler that forecast demand from historical patterns and scaled ahead of it, combined with reactive scaling for surprises. AWS EC2 Auto Scaling's predictive scaling, per its documentation:

- needs at least **24 hours** of history and analyzes up to the past **14 days**;
- produces an hourly forecast for the next **48 hours**, refreshed every **6 hours**;
- starts in **forecast-only** mode so you can compare forecasts with reality before letting it act;
- can launch capacity ahead of each hour with a scheduling buffer;
- **doesn't scale in**, so it should be combined with dynamic (target tracking) policies; when several policies are active, the group uses the **maximum** of their desired capacities.

Prediction handles the regular shape; reactive scaling handles surprises; headroom handles the gap between them. Prediction also has a blind spot: anything that didn't happen in the training window, such as the first day back after a holiday, when Slack's traffic pattern and cold client caches produced an unusual surge.

## 7. Stateful services, workers and scaling in

**Stateless web tiers** are the easy case. Other workloads need care:

- **Queue workers** scale on backlog and can usually tolerate lag, since the queue is the buffer. Cap maximum workers to protect downstream databases.
- **Stateful services** (databases, caches, Kafka brokers) scale slowly because adding a node means moving data, and moving data consumes the very resources under pressure. Scale them ahead of need, deliberately, not reactively. Autoscaling a cache cluster during a spike can cause a wave of misses that lands on the database.
- **Long-lived connections** (WebSockets, gRPC streams) don't rebalance when instances are added. New capacity sits idle while old instances stay hot, unless clients reconnect periodically or the server sheds connections (see the realtime WebSockets reading).
- **Connection limits downstream.** Every new app instance opens database connections. Scaling the web tier from 50 to 500 instances can exhaust database connections even if queries are cheap (see the connection pooling reading).

**Scaling in safely** is its own discipline:

- Drain before terminating: stop accepting new work, finish in-flight requests, deregister from load balancers, respect termination grace periods and lifecycle hooks.
- Scale in slowly and conservatively (stabilization windows, small steps). Scaling out too much costs money; scaling in too much costs availability.
- Protect instances doing long work (scale-in protection, pod disruption budgets).
- Never scale in when the signal might be lying, for example when CPU drops because requests are stuck waiting on a dependency.

## 8. Case study: Slack, January 4, 2021

Slack's engineering post-mortem is one of the clearest accounts of autoscaling interacting with a failure it couldn't see. All times are Pacific, from Slack's write-up.

**Background.** Slack's traffic was low over the holidays. On the first working Monday, traffic rose sharply, and client caches were cold, so clients made more requests than usual as they started up. Slack's own serving systems scaled, but traffic between VPCs passed through **AWS Transit Gateways (TGWs)**, and one became overloaded and began dropping packets. The TGWs didn't scale up fast enough for the surge.

**What the autoscaler saw.** Slack's web tier scaled on two signals: **CPU utilization** and **Apache worker thread utilization**. Packet loss made calls from the web tier to its backends much slower. Threads spent longer waiting, so:

- CPU utilization **dropped**, and the autoscaler **scaled the web tier in**, removing servers (engineers' SSH sessions were cut as their instances were deprovisioned). Downscaling was then disabled.
- Thread utilization **rose** as requests piled up waiting, and the autoscaler triggered a huge **scale-out**: between 7:01 and 7:15 it tried to add **1,200 servers** to the web tier.

**The provisioning bottleneck.** New instances are configured by an internal provision-service, which was degraded by the same network problems. It then hit the Linux **open files limit** and an **AWS quota limit**. Many new instances were left partly provisioned and not serving, and these broken instances counted against the autoscaling groups' size limits, so the groups were "full" of instances that didn't help.

**Timeline highlights.** At 6:57, 99% of messages were sending successfully, against a normal rate above 99.999%. At 7:00, a scheduled mini-peak combined with the network degradation saturated the web tier and Slack became unavailable. Dashboards and alerting were also unavailable, because they sat on the far side of the same network path. Provision-service was working again at around 8:15. By 9:15 enough healthy hosts were serving for Slack to be degraded rather than down, helped by load balancer panic mode, retries and circuit breaking. AWS manually increased TGW capacity across all availability zones, and by 10:40 network, error rates and latency were back to normal.

**Action items** included AWS reviewing TGW scaling for large packet-per-second increases, Slack requesting preemptive TGW upscaling before future holidays, moving dashboards and alerting into the same VPC as their databases to remove the TGW dependency, regularly load testing provision-service, and re-evaluating health checking and autoscaling configuration so it can't overload provision-service.

**Lessons for autoscaling:**

1. **The bottleneck wasn't the thing being scaled.** More web servers couldn't fix packet loss in a gateway; they added load to every shared dependency, including the provisioning system.
2. **Signals pointed in opposite directions for the same reason.** CPU fell and threads rose because of waiting. Scaling in on CPU during a dependency failure removed capacity exactly when it was needed.
3. **The actuator had its own capacity limit.** Autoscaling assumes provisioning is reliable and unlimited. Provision-service had never been tested at that rate, and its failure turned into broken instances occupying group capacity.
4. **Cloud infrastructure scales too, and it lags too.** Managed gateways and load balancers autoscale internally, and a sudden surge can outrun them. For known events, ask the provider to pre-scale (AWS offers pre-warming for some services).
5. **Observability must not share the failure domain.** Losing dashboards during the incident slowed diagnosis.

## 9. Failure patterns to recognise

- **Scaling in on a lying signal:** CPU drops because work is blocked, not because demand fell.
- **Scaling out into a dependency failure:** more instances mean more connections, retries and load on an already struggling database or API (a retry storm with more clients). Cap maximum capacity and scale rate; use circuit breakers.
- **Health-check replacement loops:** instances fail health checks because a dependency is down, get replaced, and replacements fail too, churning capacity and hammering provisioning. Health checks should reflect the instance's own health; load balancer **panic thresholds** (route to all hosts when too many look unhealthy) help, as they did for Slack.
- **Thundering herd on scale-out:** every new instance warms its cache from the database at once, or every pod pulls a large image from one registry.
- **Flapping:** oscillation from tight thresholds, short windows and slow warm-up. Fix with tolerance, stabilization and proper warm-up accounting.
- **Hitting invisible limits:** account quotas, IP addresses in a subnet, instance type capacity in a zone, API rate limits on the cloud control plane, open files on an internal service. Know your limits and alert before reaching them.
- **Max capacity as a silent ceiling:** the autoscaler quietly stops at max while latency rises. Alert when a group is at max.
- **Cold-start spikes in serverless:** scaling from zero adds latency for the first requests; keep a minimum or use provisioned concurrency for latency-sensitive paths.

## 10. A checklist

1. Load-test to know the saturation point per instance, then set targets with headroom for your fastest realistic ramp.
2. Scale on a capacity-relevant signal (requests, concurrency, backlog) with CPU as a backstop; don't scale in on a signal that drops when dependencies are slow.
3. Scale out fast and in slowly: stabilization windows, step limits, drain on termination.
4. Measure your end-to-end scale-up time (metric to serving) and reduce it: smaller images, warm pools, placeholder pods, fast readiness.
5. Use scheduled scaling for known events and predictive scaling for regular cycles; keep reactive scaling for surprises.
6. Set maximums that protect downstream dependencies, and alert when at max.
7. Treat provisioning systems, quotas and cloud control planes as dependencies with capacity limits; load-test them at the rates your autoscaler might request.
8. Keep health checks local, and configure panic thresholds so dependency failures don't cause mass replacement.
9. Pre-scale managed infrastructure (gateways, load balancers, databases) before big known events.
10. Keep monitoring and alerting outside the failure domains it watches.

## Key takeaways

- An autoscaler is a feedback controller with delayed signals and slow actuators; tolerance, stabilization, warm-up and rate limits keep it stable.
- Scaling only helps when the bottleneck is what you scale. Adding clients to a failing shared dependency makes things worse.
- End-to-end scale-up takes seconds to many minutes; headroom, buffers, load shedding and prediction cover the gap.
- CPU lies for I/O-bound work. Prefer requests, concurrency or backlog, and be especially careful what you scale in on.
- Kubernetes HPA uses `ceil(current × metric/target)` with a 0.1 tolerance, a 15-second sync and a five-minute scale-down stabilization window by default; node scaling (Cluster Autoscaler, Karpenter) is the slow layer.
- Predictive scaling (Netflix Scryer; AWS with 14 days of history and 48-hour forecasts) handles regular patterns but not first-time events.
- Slack's January 2021 outage showed autoscaling scaling in on low CPU, then requesting 1,200 servers, overwhelming provisioning, while the real fault was an overloaded Transit Gateway.

## Discussion questions

1. What does your main service autoscale on? Describe a failure in which that signal would move in the wrong direction.
2. How long does it take, end to end, from a traffic spike to a new instance serving requests in your system? Which step dominates?
3. If your autoscaler asked for ten times normal capacity in fifteen minutes, which limit would you hit first: quota, provisioning, subnet IPs, image registry, database connections?
4. Which of your traffic peaks are predictable enough for scheduled or predictive scaling, and which are not?
5. In the Slack incident, what single change would have reduced the impact most, and why?

## Sources

- Slack Engineering, "Slack's Outage on January 4th 2021" (timeline, TGW root cause, CPU and thread signals, 1,200 servers, provision-service limits, action items). https://slack.engineering/slacks-outage-on-january-4th-2021/
- Lorin Hochstein, "Slack's Jan 2021 outage: a tale of saturation," Surfing Complexity blog, 2021.
- Kubernetes documentation, "Horizontal Pod Autoscaling" (algorithm, tolerance, sync period, readiness handling, behavior). https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/
- AWS documentation, "How predictive scaling works," Amazon EC2 Auto Scaling User Guide. https://docs.aws.amazon.com/autoscaling/ec2/userguide/predictive-scaling-policy-overview.html
- AWS documentation on target tracking, warm pools and lifecycle hooks; Karpenter, Cluster Autoscaler and KEDA project documentation.
- Netflix Tech Blog, Scryer predictive autoscaling posts, 2013.
- Google SRE book, chapters on handling overload and addressing cascading failures.
- Earlier readings on this site: load balancing, resilience patterns, job queues, connection pooling, realtime WebSockets, cell-based architecture, GC and tail latency.

*Verification note: the Slack timeline, signals, 1,200-server figure, provisioning limits and action items; the HPA formula, 0.1 tolerance, 15-second sync period, readiness handling and missing-metric handling; and AWS predictive scaling's 24-hour minimum, 14-day history, 48-hour forecast, 6-hour refresh, forecast-only mode, no scale-in and maximum-of-policies rule were checked against the cited pages today. The HPA five-minute scale-down stabilization default, the conservative assumptions for missing metrics, the Scryer details, Karpenter's history, warm pools, SnapStart/CRaC, and metric resolutions are from memory rather than re-checked today. The failure patterns and checklist are my synthesis.*
