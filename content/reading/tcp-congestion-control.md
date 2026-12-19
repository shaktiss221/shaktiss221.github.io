---
title: "TCP congestion control: from Reno and CUBIC to BBR and L4S"
date: 2026-12-19
summary: How TCP decides how fast to send, and why it matters for backend latency and throughput. Covers the 1986 congestion collapse, congestion windows, ACK clocking and the bandwidth-delay product, slow start and initial windows, AIMD and Reno, CUBIC (RFC 9438), why loss-based control causes bufferbloat and struggles on lossy or high-BDP paths, BBR's model of bottleneck bandwidth and round-trip time with Google's published results, BBR's fairness problems and BBRv3, active queue management, ECN, DCTCP and L4S, congestion control in data centres and in QUIC, and the Linux settings and habits that help services.
tags: networking, infrastructure
daily: true
---

Every TCP connection your services open is running a small control algorithm that decides how much data may be in flight at once. Nobody tells it the capacity of the path, which changes constantly as other traffic comes and goes; it has to infer that from the acknowledgements it gets back. That algorithm, **congestion control**, decides whether a cross-region replication stream fills a 10 Gbps link or crawls at a fraction of it, whether a 200 KB API response takes one round trip or five, and whether a busy home router adds 20 ms of delay or a full second. For most of the internet's history the dominant algorithms treated **packet loss** as the signal to slow down. Google's **BBR**, published in 2016, took a different approach, modelling the path's bandwidth and delay directly, and the field has been rethinking its assumptions since. This reading walks through how congestion control works, why the main algorithms behave as they do, and what backend engineers can actually tune.

## 1. Why congestion control exists

In October 1986 the early internet suffered a series of **congestion collapses**. Van Jacobson's 1988 paper "Congestion Avoidance and Control" describes throughput between two sites a few hundred metres apart (Lawrence Berkeley Laboratory and UC Berkeley) falling from 32 kbps to 40 bps. Senders retransmitted lost packets as fast as they could, which created more congestion, which caused more losses. The network was busy, but almost none of the traffic was useful.

Jacobson's fixes, added to TCP in the late 1980s, established the principles still in use: a sender should keep an estimate of how much the network can absorb, increase it cautiously, cut it sharply when it detects congestion, and use returning acknowledgements to pace new transmissions. Every algorithm since is a variation on how to estimate capacity and what to treat as a congestion signal.

## 2. The basic machinery

**The congestion window.** A TCP sender may have at most `min(cwnd, rwnd)` bytes unacknowledged in flight, where `rwnd` is the receiver's advertised window (flow control: don't overwhelm the receiver) and `cwnd` is the **congestion window** (don't overwhelm the network). Congestion control is the logic that sets `cwnd`.

**ACK clocking.** Each acknowledgement frees up window space, so new data is sent as ACKs arrive. If the bottleneck link can deliver one packet per millisecond, ACKs come back at that rate and the sender naturally sends at that rate. That self-clocking is why a window, rather than a rate, works at all.

**The bandwidth-delay product (BDP).** To keep a path full, the amount in flight must equal the bottleneck bandwidth times the round-trip time. A 1 Gbps path with a 100 ms RTT needs about 12.5 MB in flight. With less, the link sits idle part of each round trip; with more, the excess waits in a queue somewhere. Long, fat paths (cross-region replication, backups, large object transfers) need very large windows, which is why both congestion control and socket buffer sizes matter there.

## 3. Slow start, AIMD and Reno

### Slow start

A new connection doesn't know the path's capacity. **Slow start** begins with a small window and roughly **doubles it every round trip** (one extra segment per ACK) until it sees loss or reaches a threshold (`ssthresh`). Despite the name, growth is exponential.

The starting point matters a lot for short transfers. RFC 6928 (2013), based on Google's experiments, raised the standard **initial window to 10 segments** (about 14 KB), up from 2 to 4. A response that fits in the initial window arrives in one round trip; a 200 KB response needs several round trips of slow start. That's one reason **connection reuse** matters so much for latency: a warm connection already has a large window, a new one starts over. Linux also shrinks the window back toward the initial value after a connection has been idle for a while (`tcp_slow_start_after_idle`, on by default), which can surprise services with bursty traffic over long-lived connections.

### Congestion avoidance: AIMD

After slow start, classic TCP (Reno and its refinement NewReno) uses **additive increase, multiplicative decrease (AIMD)**:

- Each round trip without loss, increase `cwnd` by about **one segment**.
- On loss, **halve** `cwnd`.

Chiu and Jain showed in 1989 that AIMD makes competing flows converge toward a fair share: flows above their share lose more when they all halve, and all gain equally when they increase. The window traces a sawtooth.

**Fast retransmit and fast recovery** handle single losses without stalling: three duplicate ACKs signal that one segment was lost while later ones arrived, so the sender retransmits immediately and halves the window instead of waiting for a timeout and restarting slow start. A full **retransmission timeout (RTO)** is the expensive case, resetting the window to one segment. Modern stacks add SACK (selective acknowledgements), RACK-TLP and tail loss probes to detect losses faster and avoid timeouts.

### Reno's limits

Adding one segment per round trip is far too slow on high-BDP paths. On a 10 Gbps, 100 ms path, regaining the window after one loss would take hours, and because growth is per round trip, flows with short RTTs grab bandwidth much faster than flows with long RTTs.

## 4. CUBIC: the default almost everywhere

**CUBIC**, published in 2008 by Ha, Rhee and Xu and standardised as **RFC 9438** in August 2023, is the default congestion control in Linux, Windows and Apple's stacks. It keeps the loss-based approach but changes how the window grows.

After a loss, CUBIC remembers the window size where the loss happened (`W_max`) and cuts the window by a factor `beta_cubic = 0.7` (to 70%, rather than Reno's 50%). It then grows the window as a **cubic function of time since the loss**: `W(t) = C·(t − K)³ + W_max`, with `C = 0.4` and `K` chosen so the curve reaches `W_max` again at time `K`.

The shape is the point:

- Growth is **fast** while far below `W_max`, **slows to a plateau** near `W_max` (where the last loss happened), then **accelerates** again to probe for more capacity if no loss occurs.
- Because growth depends on **elapsed time**, not round trips, flows with different RTTs get more similar shares than with Reno.
- A **Reno-friendly** region makes CUBIC grow at least as fast as Reno would on short-RTT, small-BDP paths, so it isn't worse than Reno where Reno does fine.

CUBIC works well on most paths and is what your Linux servers almost certainly run today.

## 5. The trouble with loss as a signal

Loss-based algorithms, Reno and CUBIC alike, increase the window until packets drop. That has two bad consequences, both shown in the diagram.

<!--diagram:bbr-operating-point-1219-->

**Deep buffers: bufferbloat.** Once the amount in flight exceeds the BDP, delivery rate can't increase; extra packets just wait in the bottleneck's queue, raising RTT. A loss-based sender keeps pushing until that queue overflows. Routers, cable modems and cellular base stations with large buffers can therefore add hundreds of milliseconds or even seconds of delay under load. Jim Gettys and Kathleen Nichols named and publicised this **bufferbloat** problem around 2011. Google's BBR announcement gives a last-mile example: on a 10 Mbps, 40 ms path with a 1,000-packet buffer, CUBIC's median RTT was **1,090 ms** versus **43 ms** for BBR.

**Shallow buffers and random loss.** On paths where packets are lost for reasons other than congestion (wireless links, or switches with small buffers that drop packets in short bursts), loss-based senders back off when the link isn't actually full. On long, high-bandwidth paths, a small loss rate is enough to keep throughput far below capacity. Google's synthetic example: on a 10 Gbps, 100 ms link with 1% random loss, CUBIC achieved about 3.3 Mbps while BBR achieved over 9,100 Mbps, a 2,700x difference. Google is clear that this illustrates the nature of the advantage, not its typical size.

Loss-based control therefore runs at the wrong point on the curve: at the cliff (full buffer) when buffers are deep, and below the knee when losses aren't caused by congestion.

## 6. BBR: model the path instead

**BBR** (Bottleneck Bandwidth and Round-trip propagation time), described by Neal Cardwell and colleagues at Google in ACM Queue in 2016, aims for the **knee** of the curve: as much data in flight as the BDP, and no more.

It continuously estimates two quantities:

- **BtlBw**, the bottleneck bandwidth: the **maximum delivery rate** measured over a recent window of round trips.
- **RTprop**, the round-trip propagation time: the **minimum RTT** observed over a recent window (about 10 seconds).

Their product is the estimated BDP. BBR then **paces** packets at roughly the estimated bottleneck bandwidth, rather than sending bursts as ACKs arrive, and caps data in flight at a small multiple of the BDP.

The catch is that you can't measure both at once: seeing maximum bandwidth requires filling the pipe (which builds a queue and hides the true RTprop), and seeing minimum RTT requires draining it. BBR cycles through phases:

- **Startup**: grow the sending rate exponentially, like slow start, until measured delivery rate stops increasing.
- **Drain**: briefly send slower to empty the queue Startup created.
- **ProbeBW**: the steady state, cycling the pacing rate slightly above and below the estimate (for example 1.25x then 0.75x) to discover newly available bandwidth and then drain any queue it caused.
- **ProbeRTT**: if RTprop hasn't been refreshed for about 10 seconds, cut in-flight data to a few packets for a short period to measure the empty-queue RTT.

### Results at Google

Google switched TCP traffic from google.com and YouTube to BBR and reported, in its 2017 announcement making BBR available on Google Cloud:

- **4% higher network throughput** for YouTube on average globally, and **more than 14%** in some countries.
- **33% lower round-trip time**.
- **11% higher mean time between rebuffers**, because BBR doesn't overreact to packet loss.

BBR has been in the Linux kernel since version 4.9 (2016) and is used by many CDNs and video services.

### BBR's problems and newer versions

BBR v1 had real issues, documented by researchers and by Google itself:

- **Unfairness with CUBIC**: depending on buffer depth, BBR flows could take far more than their share against CUBIC flows (in shallow buffers) or far less (in deep ones).
- **High retransmission rates** in shallow buffers, because v1 largely ignored loss.
- **Sensitivity to RTT differences** between competing BBR flows.

Google's later versions, BBRv2 and **BBRv3**, add loss and ECN as signals, bound how much loss BBR will tolerate, and adjust probing to coexist better with loss-based flows. BBRv3 is being specified in the IETF's congestion control working group as an Internet-Draft (draft-ietf-ccwg-bbr), and independent studies continue to examine how fairly it shares links with CUBIC. In practice, BBR is most attractive on **senders you control serving many clients over the internet** (CDNs, video, downloads, APIs to mobile clients) and for **long, lossy paths**.

## 7. Fixing the network side: AQM, ECN and L4S

Congestion control isn't only an end-host problem. Routers and switches can help.

**Active queue management (AQM)** drops or marks packets **before** buffers fill, keeping queues short. **CoDel** (RFC 8289) watches how long packets sit in the queue and starts dropping when that delay stays above a small target (5 ms by default) for a while. **FQ-CoDel** (RFC 8290) adds fair queuing across flows, so one bulk upload can't add latency to a video call. FQ-CoDel is the default queueing discipline in many Linux distributions and in some home routers, and it is one of the most effective fixes for bufferbloat.

**Explicit Congestion Notification (ECN)** (RFC 3168) lets a router **mark** packets instead of dropping them; the receiver echoes the mark and the sender slows down as if a loss had occurred, but without losing data or waiting for a retransmission.

**DCTCP** (RFC 8257), designed for data centres, uses ECN more precisely: switches mark packets once a queue exceeds a small threshold, and senders reduce their window **in proportion to the fraction of marked packets**, rather than halving. Queues stay very short while throughput stays high. It's widely used inside data centres, where operators control both switches and hosts.

**L4S** (Low Latency, Low Loss, Scalable throughput; RFC 9330 to 9332, 2023) brings the DCTCP idea to the internet: a separate queue with very shallow ECN marking for "scalable" congestion controls (such as TCP Prague), alongside a classic queue for everything else, so both can share a link with consistently low delay for L4S traffic. Deployment has started with some cable and mobile operators and in Apple's platforms; whether it becomes widespread is still open.

## 8. Inside the data centre

Data centre networks have very short RTTs (tens of microseconds), very high bandwidth and shallow switch buffers, and they suffer **incast**: one request fans out to many servers whose replies arrive at the same switch port at once, overflowing its buffer (the memcache and caching readings describe this pattern). Loss-based TCP with RTOs measured in milliseconds is a poor fit; a single timeout can cost hundreds of times the RTT.

Common responses:

- **DCTCP** and similar ECN-based schemes to keep queues short.
- **Delay-based** algorithms using precise hardware timestamps. Google has described such systems (for example Swift) for its internal networks.
- Application-level mitigations: limiting fan-out, adding small random delays to responses, and request hedging with care (see the resilience patterns reading).
- Lower minimum RTOs on internal traffic.

## 9. QUIC moves congestion control into user space

QUIC (see the HTTP/2 and HTTP/3 reading) runs over UDP and implements congestion control in the application or library rather than the kernel. RFC 9002 specifies a NewReno-style algorithm as the baseline, but implementations commonly use CUBIC or BBR. This has two effects: algorithms can be updated with a library release rather than a kernel upgrade, and different applications on the same host can use different algorithms. It also makes each QUIC implementation's congestion control quality a real differentiator, since there's no shared, battle-tested kernel implementation underneath.

## 10. What backend engineers can actually do

Most of the time the defaults are fine. When they aren't, these are the levers.

**Know what you're running.** On Linux, `sysctl net.ipv4.tcp_congestion_control` shows the default (usually `cubic`), and `ss -ti` shows per-connection details: algorithm, `cwnd`, RTT, retransmissions and delivery rate. It's the first tool to reach for when a transfer is slower than the link.

**Consider BBR for internet-facing senders.** Serving large responses or media to clients over the internet, especially mobile or long-distance, is where BBR helps most. Enable it with `net.ipv4.tcp_congestion_control=bbr` and use the **`fq`** queueing discipline (`net.core.default_qdisc=fq`), which provides efficient pacing (recent kernels can pace without it, but `fq` is the usual recommendation). Measure before and after: throughput, latency percentiles, retransmission rate. Inside a data centre, stick with what your network team recommends, often CUBIC or DCTCP.

**Reuse connections.** Every new connection pays for the handshake (plus TLS) and starts slow start from 10 segments. Connection pooling, HTTP/2 or HTTP/3 multiplexing, and keep-alive matter more for latency than most tuning. For long-lived connections with idle gaps, consider disabling `tcp_slow_start_after_idle` so a warm connection stays warm.

**Size buffers for the BDP.** For cross-region bulk transfers, make sure the maximum socket buffer sizes (`net.ipv4.tcp_rmem`, `tcp_wmem`, `net.core.rmem_max`, `wmem_max`) allow windows of at least the path's BDP. Linux autotunes buffers, but only up to those maxima. A 1 Gbps transfer over 150 ms needs about 19 MB.

**Watch for Nagle and delayed ACKs.** Nagle's algorithm holds back small writes until outstanding data is acknowledged, and receivers often delay ACKs by up to tens of milliseconds hoping to piggyback them. Together they can add a fixed delay to request/response protocols that write in small pieces. Setting `TCP_NODELAY` (most RPC frameworks and HTTP clients do) and writing complete messages in one call avoids it.

**Don't fight the network with parallel connections.** Opening many parallel connections to go faster grabs a bigger share at others' expense and multiplies slow-start bursts. Prefer one well-tuned connection (or the protocol's multiplexing) unless you've measured a real benefit.

**Remember queues are everywhere.** The same lesson as the diagram applies in your own systems: once you're at capacity, adding more work in flight only adds latency. That's the logic behind concurrency limits and load shedding in the resilience reading, and some adaptive concurrency limiters borrow directly from TCP congestion control ideas.

## Key takeaways

- Congestion control sets how much data a TCP sender keeps in flight. It was added after the 1986 congestion collapses, when useful throughput fell by roughly a thousand times.
- The window must match the bandwidth-delay product to fill a path; ACKs clock new transmissions. Slow start doubles the window each RTT from an initial 10 segments (RFC 6928), so short transfers and new connections are latency-bound, and connection reuse matters.
- Reno's AIMD (add one segment per RTT, halve on loss) converges to fairness but is far too slow on high-BDP paths and favours short-RTT flows.
- CUBIC (RFC 9438, August 2023; default in Linux, Windows and Apple stacks) grows the window as a cubic function of time since the last loss, cuts it to 70% on loss, and plateaus near the last loss point.
- Loss-based control fills buffers until they overflow, which causes bufferbloat with deep buffers (Google measured 1,090 ms median RTT for CUBIC versus 43 ms for BBR in one test) and underuses lossy or shallow-buffered paths.
- BBR models bottleneck bandwidth (maximum delivery rate) and propagation RTT (minimum RTT), paces at the estimated bandwidth and probes in cycles. Google reported 4% more YouTube throughput globally (over 14% in some countries), 33% lower RTT and 11% longer time between rebuffers. BBRv1 had fairness and retransmission problems; BBRv3 adds loss and ECN signals and is an IETF draft.
- Networks help with AQM (CoDel, FQ-CoDel), ECN, DCTCP in data centres and L4S on the internet. QUIC puts congestion control in user space.
- Practical levers: check with `ss -ti`, consider BBR with `fq` for internet-facing senders, reuse connections, size buffers to the BDP, set `TCP_NODELAY`, and avoid parallel-connection tricks.

## Discussion questions

1. Your nightly cross-region backup uses 2 Gbps of a 10 Gbps link with a 120 ms RTT. What would you check first, and which numbers from `ss -ti` would tell you whether congestion control, buffer sizes or the application is the limit?
2. Why does a 300 KB API response over a brand-new HTTPS connection take several round trips even on a fast link? What could you change in the client, server or protocol to reduce that?
3. You're considering switching your CDN-facing servers from CUBIC to BBR. What would you measure in an A/B test, and what risks would you watch for?
4. How is a service's concurrency limit like a congestion window? Which ideas from TCP (slow start, AIMD, delay as a signal) would you borrow for an adaptive limiter in front of a database?
5. Video calls on your office network become choppy whenever someone uploads a large file. Where is the queue, and what would fix it?

## Sources

- Van Jacobson, "Congestion Avoidance and Control", ACM SIGCOMM 1988.
- RFC 9438, "CUBIC for Fast and Long-Distance Networks", August 2023 (C = 0.4, beta_cubic = 0.7, Reno-friendly region, default status). https://www.rfc-editor.org/rfc/rfc9438.html
- Neal Cardwell, Yuchung Cheng, C. Stephen Gunn, Soheil Hassas Yeganeh, Van Jacobson, "BBR: Congestion-Based Congestion Control", ACM Queue, 2016.
- Google Cloud blog, "TCP BBR congestion control comes to GCP – your Internet just got faster", July 2017 (YouTube results and microbenchmarks). https://cloud.google.com/blog/products/networking/tcp-bbr-congestion-control-comes-to-gcp-your-internet-just-got-faster
- IETF CCWG, draft-ietf-ccwg-bbr (BBRv3), 2025. https://datatracker.ietf.org/doc/draft-ietf-ccwg-bbr/
- RFC 5681 (TCP congestion control), RFC 6928 (initial window 10), RFC 3168 (ECN), RFC 8257 (DCTCP), RFC 8289 (CoDel), RFC 8290 (FQ-CoDel), RFC 9002 (QUIC loss detection and congestion control), RFC 9330 to 9332 (L4S).
- Dah-Ming Chiu and Raj Jain, "Analysis of the Increase and Decrease Algorithms for Congestion Avoidance in Computer Networks", 1989.
- Jim Gettys and Kathleen Nichols, "Bufferbloat: Dark Buffers in the Internet", ACM Queue, 2011.
- Sangtae Ha, Injong Rhee, Lisong Xu, "CUBIC: A New TCP-Friendly High-Speed TCP Variant", ACM SIGOPS Operating Systems Review, 2008.

*Verification note: CUBIC's RFC details and default status, Google's BBR deployment results and microbenchmarks, and the existence and status of the BBRv3 IETF draft were checked against the linked sources today. Jacobson's 1986 collapse figures, BBR's internal phases and gains, the RFC numbers for initial window, ECN, DCTCP, CoDel, FQ-CoDel, QUIC and L4S, BBRv1's documented problems and the Linux settings are from memory of the papers and documentation. Check your kernel version's documentation before changing settings.*
