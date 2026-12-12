---
title: "DDoS defence: absorbing floods from the network edge to the origin"
date: 2026-12-12
summary: How denial-of-service attacks work and how backend systems survive them. Covers why DDoS is an economics problem, the four kinds of exhaustion (bandwidth, packets, state, application work), botnets from Mirai to Aisuru, IP spoofing and reflection-amplification (memcached's 51,200x), the GitHub 2018 memcached attack, network-layer defences (capacity, anycast, scrubbing, blackholing, Flowspec, SYN cookies, kernel-bypass filtering), application-layer defences (caching, rate limits, challenges, fingerprints, timeouts), hiding and locking down the origin, designing services to degrade gracefully, and an operational runbook.
tags: security, networking
daily: true
---

A distributed denial-of-service (DDoS) attack doesn't break into anything. It simply sends more than you can handle (more bits, more packets, more half-open connections, or more expensive requests) until legitimate users can't get through. That simplicity is what makes it hard. Attacks are cheap to launch from rented botnets or misconfigured servers on the internet, they arrive from millions of addresses at once, and the largest now exceed the total capacity of all but a handful of networks: in its Q3 2025 report Cloudflare described mitigating an attack peaking at **29.7 terabits per second**. No single company's data centre can absorb that, so defending against DDoS is mostly about **where** you absorb traffic and **how cheaply** you can tell attack traffic from real users. This reading walks through the main attack types and the defences that match each one, from the network edge down to your own application code.

## 1. Why DDoS is an economics problem

Every DDoS attack exploits an **asymmetry**: something that is cheap for the attacker and expensive for the defender.

- A compromised camera can send packets for free. Receiving those packets costs you link capacity.
- A spoofed 15-byte UDP request costs the attacker almost nothing; the 750 KB reply a misconfigured server sends to your address costs you a great deal.
- A TCP SYN packet costs the sender a few bytes; it costs a naive server a slot in its connection table.
- An HTTP request to a search endpoint costs the sender one round trip; it can cost your database a full-table scan.

Defence works by reversing those asymmetries: making attack traffic cheap to recognise and drop, spreading it across capacity that is shared and therefore cheap per customer, and making sure that the expensive work in your system is only done for requests that have passed cheaper checks.

It also helps to remember that attacks are usually **short and automated**. Cloudflare's Q3 2025 report says 89% of network-layer attacks and 71% of HTTP attacks ended in under ten minutes. A defence that relies on a human noticing, being paged, logging in and clicking "enable mitigation" will arrive after most attacks are over. Mitigation has to be on all the time, or triggered automatically.

## 2. Four things an attacker can exhaust

It's useful to classify attacks by the resource they target, because each needs a different defence.

1. **Bandwidth (bits per second).** Fill the pipes into your network so nothing else fits. Measured in Gbps or Tbps. Typical vectors are UDP floods and reflection-amplification. Defence: capacity upstream of you, because once your link is full, filtering on your own servers is too late.
2. **Packet rate (packets per second).** Overwhelm routers, firewalls, load balancers and kernels, which have per-packet costs regardless of packet size. Measured in Mpps or Bpps. Small-packet floods can knock over devices long before links fill. Cloudflare's record attack peaked at 14.1 billion packets per second.
3. **State.** Exhaust tables that remember things: TCP SYN backlogs, connection-tracking tables in stateful firewalls and NAT, TLS handshake slots, load-balancer connection limits. SYN floods and "slow" attacks such as Slowloris (holding many HTTP connections open by sending headers very slowly) live here.
4. **Application work (requests per second, or cost per request).** Send valid-looking requests that make your servers do real work: rendering pages, querying databases, calling downstream services. Measured in requests per second, but what matters is the cost of each request. A few thousand requests per second to an uncached search endpoint can hurt more than a million to a cached image.

The first three are usually called **network-layer** (layer 3/4) attacks and the last **application-layer** (layer 7) attacks. In Cloudflare's Q3 2025 data, network-layer attacks were 71% of the 8.3 million attacks it mitigated that quarter and HTTP attacks 29%. UDP floods were the most common network-layer vector, followed by DNS floods, SYN floods and ICMP floods.

## 3. Where attack traffic comes from: botnets

Most attacks come from **botnets**, large numbers of compromised devices controlled by one operator, increasingly rented out as "booter" or "stresser" services.

The turning point was **Mirai** in 2016. It scanned the internet for IoT devices such as cameras and DVRs with telnet open, logged in with a short list of factory-default usernames and passwords, and enlisted them. It was used against the security journalist Brian Krebs's site, the hosting provider OVH, and, on 21 October 2016, the DNS provider **Dyn**. The Dyn attack made many large sites that used Dyn as their only authoritative DNS provider unreachable for parts of a day. The sites themselves were fine; nobody could resolve their names. After Mirai's source code was published, variants multiplied, and they are still around: Cloudflare attributes about 2 in 100 network-layer attacks in Q3 2025 to Mirai variants.

The botnets have grown. Cloudflare estimates that **Aisuru**, the botnet behind its 2025 records, controls between 1 and 4 million infected hosts, and reports 1,304 hyper-volumetric attacks from it in Q3 2025 alone, routinely above 1 Tbps and 1 billion packets per second. Its record 29.7 Tbps attack was a "carpet-bombing" UDP flood that hit an average of about 15,000 destination ports per second, which defeats simple "block this port" rules and spreads load across many target addresses at once.

Botnets matter for defence in two ways. First, their traffic comes from **real, routable addresses**, often residential, so you can't block by "obviously fake source". Second, for HTTP attacks, many bots are known: Cloudflare says about 70% of HTTP DDoS attacks in that quarter came from botnets it already knew, which is why reputation and fingerprint data from a large network is so valuable.

## 4. Spoofing, reflection and amplification

The other big source of volume doesn't need compromised machines at all. It abuses **IP spoofing** and **UDP**.

UDP has no handshake. A server receives a datagram claiming to come from address X and sends its reply to X, with no proof that X asked. If an attacker can send packets with a forged source address (because their network doesn't check), they can send small requests to many public servers with the **victim's** address as the source. The servers all reply to the victim. That is **reflection**: the attack traffic comes from legitimate servers, not the attacker, which hides the attacker and makes blocking harder.

It becomes **amplification** when the reply is much larger than the request. The attacker's bandwidth is multiplied by the ratio. Classic examples include open DNS resolvers (a small query for a large record), NTP's old `monlist` command, SSDP, CLDAP and Chargen. The US-CERT/CISA alert on UDP amplification lists bandwidth amplification factors for many protocols, from single digits to hundreds.

The extreme case is **memcached**. In early 2018, attackers discovered tens of thousands of memcached servers exposed to the internet with UDP enabled, which was then the default. Cloudflare's "Memcrashed" analysis described a 15-byte request producing a 750 KB response, an amplification factor of about **51,200x**; in its own synthetic test, 15 bytes produced about 134 KB (around 10,000x). Cloudflare saw roughly 260 Gbps of memcached reflection traffic from 5,729 unique source addresses, and Shodan counted about 88,000 open memcached servers at the time.

### Case study: GitHub, 28 February 2018

Days later, GitHub took one of the largest attacks recorded up to then. Its incident report gives a clear picture of a volumetric attack and the response:

- At **17:21 UTC** monitoring flagged an anomaly in ingress and egress traffic. GitHub.com was fully unavailable from 17:21 to 17:26 and intermittently available until 17:30.
- The attack peaked at **1.35 Tbps** and **126.9 million packets per second**, reflected from memcached servers across more than a thousand autonomous systems and tens of thousands of endpoints. GitHub cites an amplification factor of up to 51,000x.
- At 17:26 GitHub **withdrew its BGP announcements** from its transit providers and announced its address space only via links to **Akamai**, its DDoS mitigation provider, which had far more edge capacity and filtered the memcached traffic with ACLs. Shortly after 18:00 a second spike of about 400 Gbps arrived and was absorbed.
- Total impact was about nine minutes, five of them fully down.

GitHub's follow-ups were to automate moving traffic to the mitigation provider from monitoring (so it wouldn't depend on a human), to track time to recovery, and to keep growing transit and peering capacity. The structure of the response (detect, move traffic via BGP to someone with more capacity, filter there) is the standard playbook for volumetric attacks.

### The root fix: stop spoofing

Reflection only works because some networks let customers send packets with source addresses they don't own. **BCP 38** (RFC 2827, from 2000) asks networks to filter outbound traffic whose source address isn't one of theirs. If everyone did it, reflection attacks would disappear. Not everyone does, so the fix is partial. Each network that deploys source address validation helps the whole internet but gets little direct benefit, which is a classic collective-action problem. Initiatives such as MANRS push operators to adopt it.

For your own systems, the lesson is the inverse: **don't run amplifiers**. Don't expose UDP services (memcached, DNS resolvers, NTP, SNMP) to the internet unless they are meant to be public, and when designing a UDP protocol, never let a response be much larger than an unauthenticated request. QUIC follows this rule: before a client's address is validated, a server may send at most three times the bytes it has received.

## 5. Network-layer defences

<!--diagram:ddos-layers-1212-->

### Capacity, and where it lives

The first defence against volumetric attacks is **capacity upstream of your bottleneck**. If your data centre has two 10 Gbps links, a 50 Gbps attack fills them regardless of what your servers do. You need the traffic dropped somewhere with more capacity: your transit provider, a scrubbing service, or a large anycast network.

That's why DDoS protection has consolidated into large providers (Cloudflare, Akamai, AWS Shield, Google Cloud Armor, Fastly, Imperva and others). Their networks have hundreds of Tbps of capacity shared across all customers. Attacks on any one customer are spikes on a very large base, and the cost of that capacity is shared.

### Anycast spreads the load

Large edge networks announce the same IP prefixes from many locations (**anycast**; see the DNS and load-balancing readings). Internet routing sends each packet to the nearest location. A botnet spread around the world therefore hits dozens or hundreds of sites at once, each taking a fraction of the total. An attack that would overwhelm any single site becomes manageable when divided by the number of locations. Anycast also means there is no single address whose links you can fill.

### Scrubbing and BGP diversion

If you run your own network, the traditional approach is an **on-demand scrubbing** service. During an attack you (or automation) change BGP announcements so your prefixes are announced by the scrubbing provider, as GitHub did. Traffic flows into their scrubbing centres, which drop attack traffic and forward the clean remainder to you over a tunnel or direct connection. The alternative is **always-on** routing through the provider, which costs latency and money all the time but removes the switch-over delay. Given how short most attacks are, always-on has become the norm for anything important.

### Blackholing and Flowspec: blunt and precise tools

Two BGP-based tools let you push filtering upstream to your providers:

- **Remote triggered blackhole (RTBH)** routing tells upstream networks to drop **all** traffic to a given address, usually signalled with a BGP community (RFC 7999 standardises a well-known BLACKHOLE community). It saves the rest of your network by sacrificing the target. It completes the attack for that address, so it's a last resort, useful when one unimportant IP is soaking up traffic meant for everyone.
- **BGP Flowspec** (RFC 8955, updating RFC 5575) distributes **filter rules** rather than routes: "drop UDP from source port 11211 to this prefix", "rate-limit DNS responses over 512 bytes". Routers that support it apply the rules in hardware. It's far more precise than blackholing, but a bad Flowspec rule can propagate quickly and do damage, so operators handle it carefully.

### Filtering packets cheaply

Inside a mitigation network, the goal is to drop attack packets with as little work as possible, ideally before they touch the kernel's networking stack. Common techniques:

- **Stateless filters** on known-bad patterns: UDP from amplification source ports (11211, 123, 19, 1900), malformed packets, protocols you don't serve at all. Most web properties need only TCP 80/443 and UDP 443 (for HTTP/3), so everything else can be dropped at the edge.
- **Fast packet processing** using eBPF/XDP on Linux or kernel-bypass frameworks, which can evaluate filters on each packet at line rate before allocating any kernel memory. Large providers generate these rules automatically from traffic sampling and push them across their fleets within seconds.
- **Rate limits per source** for protocols like ICMP and DNS.

### SYN floods and SYN cookies

A TCP server normally allocates state when it receives a SYN and waits for the client's ACK. A SYN flood sends millions of SYNs from spoofed addresses that never ACK, filling the backlog so real clients can't connect.

**SYN cookies**, proposed by Daniel J. Bernstein in 1996, remove that state. When the backlog is under pressure, the server encodes the essentials of the connection (a hash of addresses, ports, a timestamp and a secret, plus the MSS) into its initial sequence number and **forgets** the SYN. A real client's ACK carries that number back, plus one, and the server reconstructs the connection from it. Spoofed SYNs never come back, so they cost nothing but the SYN-ACK. Linux enables SYN cookies by default when the backlog overflows (`net.ipv4.tcp_syncookies`). Mitigation providers go further, answering handshakes at the edge on behalf of origins (SYN proxying) so only completed connections are forwarded.

Stateful middleboxes are a related weak point. A firewall or NAT that tracks every connection can have its table filled by a flood even if the servers behind it would cope. Be careful about putting stateful devices in front of internet-facing services, or make sure they are protected by stateless filtering upstream.

## 6. Application-layer defences

Layer 7 attacks are harder because each request can look exactly like a real user's. The attacker has completed a TCP and TLS handshake from a real IP, so spoofing and amplification tricks don't apply. The defences focus on **making requests cheap** and **telling bots from people**.

### Make the common path cheap

- **Cache aggressively at the edge.** Anything that can be served from a CDN cache costs your origin nothing. That includes semi-dynamic pages with short TTLs and stale-while-revalidate (see the HTTP caching reading). During an attack, you can often lengthen TTLs or serve stale content for anonymous users.
- **Know your expensive endpoints.** Search, login, password reset, checkout, report generation, GraphQL endpoints that accept arbitrary queries, anything that fans out to many backend calls. These are what a competent attacker targets, so they need tighter limits, caching of results, query cost limits (the GraphQL reading covers this), and sometimes a challenge before they run.
- **Bound everything.** Request body size, header size, number of headers, request duration, query complexity, pagination size. Unbounded inputs turn one request into a lot of work.

### Rate limit by the right key

Per-IP rate limiting is necessary but not sufficient: botnets have millions of IPs, and many real users share one IP behind carrier-grade NAT or a corporate proxy. Better keys combine several signals: IP or IP prefix, API key or session, account, a client fingerprint, and the path. Layered limits help: a generous global limit per IP, tighter limits on login per account and per IP, and per-tenant limits on APIs. The rate-limiting reading covers algorithms like token buckets and GCRA; for DDoS, the important thing is that limits are enforced at the **edge**, before requests reach your servers, and that they can be tightened quickly during an attack.

### Tell bots from people

- **Fingerprints.** TLS ClientHello fingerprints (JA3, and its successor JA4) and HTTP/2 settings fingerprints identify the client software. A request claiming to be Chrome whose TLS handshake looks like a Python library is suspicious. Cloudflare reports that about 20% of HTTP DDoS attacks in Q3 2025 were caught via fake or headless browsers or suspicious HTTP attributes.
- **Reputation.** Large providers see the same botnets attack many customers and share that knowledge across them.
- **Challenges.** JavaScript challenges, proof-of-work, and CAPTCHAs (ideally invisible, privacy-preserving ones such as Cloudflare Turnstile or Private Access Tokens) make each request cost the client something. They work for browsers but break API clients, so APIs rely more on authentication and per-key limits.
- **Behavioural signals.** Request patterns, mouse and timing signals, and session history, typically combined by a provider into a bot score you can write rules against.

### Protocol-level attacks

Some L7 attacks abuse the protocol itself rather than the application. **HTTP/2 Rapid Reset** (CVE-2023-44487) opened and immediately cancelled streams on one connection, generating huge request rates from relatively few connections; the HTTP/2 and HTTP/3 reading covers it. **Slowloris**-style attacks hold connections open by trickling headers or bodies. Defences are protocol hygiene: limits on concurrent streams and resets per connection, header and body read timeouts, idle timeouts, and per-client connection caps. A good reverse proxy in front of your application handles most of this; it's one reason not to expose application servers directly to the internet.

## 7. Protect the origin

All of this edge protection is useless if attackers can reach your servers directly. Once your origin IP address is known, a botnet can bypass the CDN entirely.

- **Keep the origin IP secret.** Don't serve production traffic from it directly; check that old DNS records, mail servers (MX records and email headers), subdomains like `dev.` or `ftp.`, TLS certificates scanned by internet-wide scanners, and historical DNS databases don't reveal it. If it has ever been public, change it when you move behind a provider.
- **Only accept traffic from the edge.** Use firewall allowlists of the provider's published IP ranges, or better, an authenticated connection such as mutual TLS from the edge to the origin ("authenticated origin pulls") or a tunnel that the origin opens outbound to the provider, so it has no open inbound ports at all.
- **Don't forget non-HTTP services.** SSH, VPN gateways, game servers, SMTP and APIs on custom ports need their own protection (a provider's network-layer service, or keeping them off the public internet).
- **Protect DNS.** If your authoritative DNS goes down, nothing else matters, as Dyn's customers found in 2016. Use a large anycast DNS provider and consider a second provider for critical domains, with reasonable TTLs so cached answers survive a short outage (the DNS reading has more on this).

## 8. Design services to degrade, not die

Some attack traffic will always reach your services, either because it looks legitimate or because it arrives in the first seconds before mitigation adapts. The resilience patterns that help with overload in general help here too.

- **Load shedding.** When a service is saturated, reject excess requests quickly with 429 or 503 rather than queueing them until everything times out. Prioritise: logged-in users over anonymous, checkout over browsing, health checks and admin traffic over everything (the resilience patterns reading covers this in depth).
- **Be careful with autoscaling.** Scaling out absorbs some attacks, but it also turns an attack into a bill ("economic denial of service"), and it can't scale databases or third-party APIs behind you. Put upper bounds on autoscaling and alert on unusual growth.
- **Isolate.** Cells, bulkheads and separate pools for critical paths keep an attack on one endpoint or tenant from taking down the rest (see the cell-based architecture reading).
- **Have static fallbacks.** A static "we're experiencing high load" page served from the edge, a read-only mode, or disabling expensive features with a flag. Decide in advance which features you'd turn off.
- **Keep your status page and incident tools elsewhere.** If your status page, chat, or admin console runs on the same infrastructure being attacked, you'll lose them when you need them most.

## 9. Operations: before, during and after

### Before an attack

- **Know your baseline.** Normal traffic levels per endpoint, per region and per protocol, so detection can spot anomalies.
- **Choose always-on protection** for anything customer-facing, and make sure it covers all your public surfaces: web, APIs, DNS, and non-HTTP services.
- **Write the runbook**: who to call at your provider, how to tighten rate limits, how to enable "under attack" modes, which features to switch off, how to change DNS or BGP if needed, and who communicates with customers.
- **Test it.** Providers and specialist firms run authorised load and DDoS simulations. At minimum, test that rate limits and challenges actually work and that the origin rejects direct traffic.

### During an attack

1. **Confirm it's an attack**, not a viral launch, a retry storm from your own clients, or a bad deploy. Look at sources, paths, user agents and fingerprints.
2. **Classify it**: volumetric, packet rate, state, or application. That decides the response.
3. **Apply the cheapest effective filter at the outermost layer**: provider-side rules, tighter edge rate limits, challenges on targeted paths, longer cache TTLs.
4. **Shed and degrade** inside if needed.
5. **Watch for adaptation.** Attackers change vectors when one stops working; a second wave on a different path or protocol is common, as in GitHub's second 400 Gbps spike.

### After

Write it up like any incident: timeline, what detected it, how long mitigation took, what reached the origin and why. Then turn manual steps into automation. Treat ransom demands ("pay or we'll attack") with scepticism; many are bluffs, and paying funds the next one. Report them to your provider and to law enforcement.

## Key takeaways

- DDoS exploits asymmetries: cheap to send, expensive to receive or process. Defence reverses them by dropping attack traffic early and cheaply and doing expensive work only for requests that have passed cheap checks.
- Classify attacks by what they exhaust: bandwidth, packet rate, state, or application work. Each needs a different defence at a different layer.
- Botnets (Mirai in 2016, Aisuru with an estimated 1 to 4 million hosts in 2025) and reflection-amplification (memcached's ~51,200x) supply the volume. Records reached 29.7 Tbps and 14.1 Bpps in 2025, far beyond what any single site can absorb.
- Volumetric attacks must be stopped upstream: large anycast networks, scrubbing via BGP diversion (GitHub, 2018), Flowspec rules, and as a last resort blackholing. SYN cookies and stateless edge filtering handle floods of packets and handshakes.
- Application-layer attacks need caching, bounded inputs, edge rate limits keyed on more than IP, fingerprints and reputation, challenges where clients are browsers, and protocol hygiene against attacks like Rapid Reset and Slowloris.
- Edge protection only works if the origin is hidden and accepts traffic only from the edge, and if DNS and non-HTTP services are protected too.
- Most attacks last minutes, so mitigation must be always on and automated. Inside, shed load, bound autoscaling, isolate critical paths, and plan which features to switch off.

## Discussion questions

1. List every public entry point to your production systems (hostnames, IPs, ports, protocols). Which of them sit behind DDoS protection, and which could an attacker reach directly?
2. Which three endpoints in your product would be the most expensive to flood, and what would each cost per request in database and downstream calls? How would you protect each without hurting real users?
3. Your API's customers are servers, not browsers, so challenges are out. A botnet sends valid-looking requests with stolen or free-tier API keys. What signals and limits would you use?
4. Autoscaling absorbed an attack last night and the cloud bill tripled. How would you set autoscaling limits and alerts so that you stay up without writing a blank cheque?
5. If your authoritative DNS provider were attacked like Dyn in 2016, what would happen to your users in the first hour, given your current TTLs? What would you change?

## Sources

- Cloudflare, "DDoS threat report for 2025 Q3", December 2025 (29.7 Tbps and 14.1 Bpps records, Aisuru size, attack counts, durations, vectors, HTTP attack sources). https://blog.cloudflare.com/ddos-threat-report-2025-q3/
- GitHub Engineering, "February 28th DDoS Incident Report", March 2018. https://github.blog/news-insights/company-news/ddos-incident-report/
- Cloudflare, "Memcrashed - Major amplification attacks from UDP port 11211", February 2018. https://blog.cloudflare.com/memcrashed-major-amplification-attacks-from-port-11211/
- US-CERT/CISA Alert TA14-017A, "UDP-Based Amplification Attacks" (amplification factors by protocol).
- Brian Krebs, KrebsOnSecurity coverage of Mirai and the Dyn attack, September-October 2016; Antonakakis et al., "Understanding the Mirai Botnet", USENIX Security 2017.
- RFC 2827 / BCP 38, "Network Ingress Filtering"; RFC 7999, "BLACKHOLE Community"; RFC 8955, "Dissemination of Flow Specification Rules"; RFC 4987, "TCP SYN Flooding Attacks and Common Mitigations"; RFC 9000 section 8 (QUIC anti-amplification limit).
- D. J. Bernstein, "SYN cookies" (cr.yp.to/syncookies.html), 1996.
- Cloudflare Learning Center articles on DDoS, SYN floods and memcached attacks; AWS Shield and Google Cloud Armor documentation; AWS whitepaper "AWS Best Practices for DDoS Resiliency".
- MANRS (Mutually Agreed Norms for Routing Security) anti-spoofing guidance.

*Verification note: the Cloudflare Q3 2025 statistics, the GitHub 2018 timeline and figures, and the memcached amplification measurements were checked against the original posts today. The Mirai and Dyn history, the RFC numbers, SYN cookie mechanics, QUIC's three-times anti-amplification limit, JA3/JA4 and the CISA amplification table are from memory and standard references. The CISA page could not be fetched today, so no per-protocol factors other than memcached are quoted.*
