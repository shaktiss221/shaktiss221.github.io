---
title: "SSRF: when your server fetches what the attacker chooses"
date: 2027-01-02
summary: A deep dive on server-side request forgery. Covers what SSRF is and why cloud made it critical, where it hides (webhooks, link previews, document renderers, XML, OAuth discovery), what attackers reach (metadata services, internal APIs, localhost), the Capital One 2019 breach and the OCC's $80 million penalty, AWS IMDSv2's defences (PUT-initiated session tokens, X-Forwarded-For refusal, TTL 1) and its move to default, GCP and Azure header requirements, why deny lists and regexes fail (URL parser confusion, redirects, DNS rebinding, IPv6 and encodings), blind SSRF, OWASP Top 10 A10:2021, and layered defences.
tags: security, APIs, infrastructure
daily: true
---

Many applications have a feature that fetches a URL on a user's behalf: preview this link, import an image from this address, send webhooks to this endpoint, render this page to PDF. Each of these makes your server act as a browser for whoever supplies the URL. **Server-side request forgery (SSRF)** is what happens when that URL points somewhere the attacker couldn't reach directly but your server can: the cloud metadata service that hands out credentials, an internal admin API with no authentication, a Redis instance on localhost. SSRF used to be an obscure bug class. Cloud computing turned it into one of the most damaging, because every cloud VM has a metadata endpoint at a well-known address that returns temporary credentials for the machine's role. The 2019 Capital One breach, which exposed data on about 100 million people in the United States, combined a misconfigured web application firewall, an SSRF, the metadata service and an over-privileged role. SSRF entered the OWASP Top 10 in 2021 as the community survey's top concern. This reading explains how SSRF works, why naive defences fail, how cloud providers hardened metadata services, and how to build URL-fetching features safely.

## 1. What SSRF is

The vulnerable pattern is simple:

```
url = request.params["url"]
response = http.get(url)
return response.body
```

The server makes a request to a destination the attacker controls. What makes this dangerous is **where the server sits**. It's inside your network, behind firewalls, with access to:

- **Cloud instance metadata** at `169.254.169.254` (a link-local address reachable only from the machine itself), which returns instance details and, crucially, temporary credentials for the instance's IAM role.
- **Internal services** that trust the network: admin panels, service APIs without authentication, Kubernetes API servers, monitoring dashboards, Consul or etcd.
- **Localhost services**: Redis, Memcached, Elasticsearch, debug endpoints and sidecars listening on `127.0.0.1`, often with no authentication at all.
- **Other protocols**, if the HTTP client supports them: `file://` to read local files, `gopher://` (historically used to send arbitrary bytes to Redis or SMTP), `dict://`, `ftp://`.

SSRF comes in two flavours. In **basic** (reflected) SSRF, the response comes back to the attacker, who can read the metadata credentials directly. In **blind** SSRF, the attacker sees nothing, or only timing or error differences, but can still trigger side effects (a `POST` to an internal admin API), scan the internal network by timing, or exfiltrate data through DNS lookups to a domain they control.

## 2. Where SSRF hides

Anywhere the server turns user input into an outbound request:

- **Webhooks**: customers register endpoint URLs; your system calls them (the webhooks reading covers SSRF-safe delivery).
- **Link previews and unfurling**: chat and social apps fetch pages to show titles and images.
- **Import from URL**: avatars, images, CSV files, RSS feeds, calendar subscriptions.
- **Document and image processing**: HTML-to-PDF renderers (headless browsers following `<img>`, `<iframe>` and CSS `url()` references), SVG rasterizers, office document converters, ImageMagick's historical URL handling.
- **XML parsers** with external entities enabled (XXE often becomes SSRF).
- **Protocol discovery**: OAuth and OpenID Connect metadata URLs, JWKS URLs taken from tokens (`jku`, `x5u` headers), SAML metadata, federation endpoints.
- **Server-side integrations**: "test connection" buttons for databases or SMTP servers, proxy features, URL shorteners, web scrapers.
- **Headers trusted by proxies**: a `Host` header or `X-Forwarded-Host` used to build internal URLs.

A notable real-world example is **ProxyLogon** (CVE-2021-26855), an SSRF in Microsoft Exchange Server exploited at scale in early 2021 as the first step of a chain that led to remote code execution.

## 3. Case study: Capital One, 2019

<!--diagram:ssrf-paths-0102-->

Capital One disclosed in July 2019 that an attacker had obtained data from credit card applications and accounts: roughly 100 million people in the United States and about 6 million in Canada, including around 140,000 US Social Security numbers and 80,000 linked bank account numbers, according to the company's announcement.

**The chain**, as described in court filings and later analyses:

1. Capital One ran a **web application firewall** (based on ModSecurity) on EC2. It was misconfigured in a way that let an outsider make it send requests to arbitrary destinations, an SSRF.
2. The attacker used it to query the **instance metadata service** and retrieve temporary credentials for the WAF instance's IAM role.
3. The role had **far more permission than a WAF needed**, including listing and reading many S3 buckets.
4. With those credentials, the attacker listed buckets and copied data out.

The attacker, a former AWS employee, was convicted in 2022 of wire fraud and unauthorized access. The **OCC** (the US bank regulator) announced an **$80 million civil money penalty** on 6 August 2020. Notably, the regulator's stated reasons weren't about the specific bug: it said the bank had failed to establish effective risk assessment processes **before migrating significant IT operations to the public cloud**, and had failed to correct the deficiencies in a timely way. Capital One also settled a consumer class action.

**Lessons:** every link in the chain was ordinary. A misconfiguration allowed the SSRF; the metadata service gave out credentials to any local HTTP request; the role broke least privilege; and there was no alerting on an unusual principal listing and copying buckets. Breaking any link would have contained it.

## 4. Hardening the metadata service

The original **IMDSv1** answered any HTTP `GET` from the instance. That's exactly what an SSRF can produce. In November 2019, a few months after the Capital One breach, AWS introduced **IMDSv2**, described by Colm MacCárthaigh in the AWS Security Blog post "Add defense in depth against open firewalls, reverse proxies, and SSRF vulnerabilities with enhancements to the EC2 Instance Metadata Service."

How IMDSv2 works:

1. Software first sends a **`PUT`** to `http://169.254.169.254/latest/api/token` with a header `X-aws-ec2-metadata-token-ttl-seconds` to start a session (up to six hours).
2. The response is a **session token**, which must be sent in an `X-aws-ec2-metadata-token` header on subsequent metadata requests.

Each part targets a specific failure mode, per the AWS post:

- **Open WAFs and SSRF:** most SSRF bugs let an attacker control a URL for a `GET`, not choose the method and set custom headers. Requiring a `PUT` to start a session defeats the vast majority of WAF misconfigurations, because third-party WAFs rarely pass `PUT` requests. AWS argued that a `PUT` plus a secret token is strictly more effective than requiring only a static header.
- **Open reverse proxies:** IMDSv2 **won't issue tokens to any request with an `X-Forwarded-For` header**, which most proxies add.
- **Open layer-3 firewalls and NAT:** token responses are sent with an IP packet **TTL of 1** by default (instead of a typical 64), so if an instance is misconfigured as a router, the token is dropped before it leaves the instance. This is configurable as the "hop limit"; containers on an instance may need it raised to 2, which reduces this protection.

For years IMDSv2 was opt-in, and much software only knew v1. AWS has steadily moved the default. Per a November 2023 AWS News Blog post: Amazon Linux 2023 used IMDSv2 by default from March 2023; console Quick Start launches became IMDSv2-only in November 2023; newly released instance types from mid-2024 use only IMDSv2 by default; and AWS planned account-level default controls for early 2024. You can also enforce IMDSv2 with IAM condition keys and organization-wide service control policies, and CloudWatch exposes a metric for IMDSv1 calls so you can find stragglers.

**Other clouds** took the header route from the start: Google Cloud's metadata server requires a `Metadata-Flavor: Google` header and rejects requests with `X-Forwarded-For`, and Azure's Instance Metadata Service requires `Metadata: true`. These stop the simplest SSRFs (where the attacker controls only the URL) but not bugs that let the attacker set headers.

**Kubernetes adds layers.** Pods share the node's network path to the metadata service unless blocked, so a compromised or SSRF-vulnerable pod can steal the node's credentials. Block pod access to `169.254.169.254` with network policies, and give pods their own identities (EKS Pod Identity or IRSA, GKE Workload Identity), so the node role can be minimal.

## 5. Why deny lists fail

The instinctive defence is to block "bad" destinations: `localhost`, `127.0.0.1`, `169.254.169.254`, `10.0.0.0/8`. It nearly always fails, because there are countless ways to express the same destination and the check usually happens on a string, not on what the client actually connects to. The OWASP guidance explicitly warns against relying on deny lists or regular expressions.

**Alternative encodings of an IP:** `127.1`, `2130706433` (decimal), `0x7f000001` (hex), `0177.0.0.1` (octal), `[::1]`, `[::ffff:127.0.0.1]` (IPv4-mapped IPv6), `0.0.0.0` (which reaches localhost on many systems), and for metadata `[fd00:ec2::254]` (the IPv6 IMDS address on Nitro instances).

**DNS names that resolve internally:** `metadata.google.internal`, any internal hostname, or an attacker's domain with an A record pointing at `127.0.0.1` or `169.254.169.254`. Public services exist that resolve arbitrary embedded IPs, which makes this trivial.

**Redirects:** the attacker supplies `https://attacker.example/` which passes validation and responds with `302 Location: http://169.254.169.254/...`. If the HTTP client follows redirects automatically, validation of the original URL is meaningless.

**DNS rebinding and TOCTOU:** the application resolves the hostname, checks the IP is public, then the HTTP library resolves it *again* to connect. An attacker's DNS server with a zero TTL answers with a public IP the first time and `127.0.0.1` the second. Any design that validates one resolution and connects using another is vulnerable.

**URL parser confusion:** Orange Tsai's Black Hat USA 2017 talk, "A New Era of SSRF: Exploiting URL Parser in Trending Programming Languages!", showed that different libraries parse the same URL differently. A URL like `http://expected.com@evil.com/` or one with unusual backslashes, encoded characters or multiple `@` and `#` signs can make a validation library see one host while the HTTP client connects to another. If validation and fetching use different parsers, there's room for disagreement.

**Protocol smuggling:** if the client supports `gopher://`, `file://` or others, an attacker can bypass HTTP-specific defences entirely. Even with HTTP only, CRLF injection in older clients allowed attackers to inject headers or whole requests.

## 6. Defending properly

Defence needs several layers, each assuming the others may fail. OWASP's A10:2021 entry groups its advice into network-layer and application-layer controls; this is an expanded version.

**Application layer**

1. **Avoid the feature if you can.** Can users upload a file instead of giving a URL? Can you fetch from a fixed set of partner domains?
2. **Use a positive allow list** where possible: allowed schemes (`https` only), ports (443), and destinations. For arbitrary public URLs (webhooks, link previews) where an allow list is impossible, enforce "public internet only" properly (below).
3. **Validate the resolved IP, and connect to that IP.** Resolve the hostname yourself, reject any address in private, loopback, link-local, multicast, reserved, unique-local IPv6 or IPv4-mapped ranges, then make the connection to *that exact IP* (with the original hostname for TLS SNI and the `Host` header). Better still, enforce the check at connection time in the HTTP client's dialer, so every connection including retries and redirects is checked. Libraries exist for this in most languages, and Stripe's open source **Smokescreen** egress proxy does it as a service.
4. **Disable redirects**, or re-validate every hop with the same connection-time check.
5. **Restrict protocols** to HTTP and HTTPS in the client configuration.
6. **Don't return raw responses.** For a link preview, return the extracted title and image, not the body. Normalize error messages so the attacker can't map internal ports from timing or error differences.
7. **Set timeouts and size limits** to stop slow-loris style resource exhaustion and enormous responses.
8. **Lock down renderers.** Headless browsers and document converters should run in sandboxes with no network access except through the egress proxy, and with `file://` disabled.

**Network layer**

1. **Isolate URL-fetching code.** Run fetchers in a separate service or network segment whose only route out is to the public internet, through an **egress proxy** that enforces the IP rules. Then even a bypass of the application check lands in a network with nothing valuable to reach.
2. **Deny by default internally.** Firewalls, security groups and Kubernetes network policies should allow only the flows each service needs; OWASP also suggests an owner and lifecycle for firewall rules and logging both accepted and blocked flows.
3. **Block metadata access** from anything that doesn't need it (most containers don't), and require IMDSv2 everywhere.
4. **Authenticate internal services.** "It's only reachable internally" isn't authentication. Zero trust and mTLS (see the mTLS reading) mean a request from the fetcher service is rejected by the admin API regardless of network path.

**Blast radius**

1. **Least privilege for instance roles.** The Capital One WAF role didn't need to read S3 buckets. IAM Access Analyzer and last-accessed data help trim roles to what's used.
2. **Scope credentials.** AWS supports condition keys that restrict where instance credentials can be used from, such as requiring requests to come from within the expected VPC, which makes exfiltrated credentials far less useful.
3. **Detect misuse.** Alert when instance role credentials are used from outside your network (GuardDuty has findings for exfiltrated instance credentials), and on unusual patterns like a WAF role listing every bucket.

## 7. Testing for SSRF

- **Inventory** every feature that fetches a URL, including indirect ones (renderers, parsers, discovery URLs). These are the entry points.
- **Use out-of-band detection.** Point candidate inputs at a domain you control and watch for DNS lookups and HTTP requests; tools like Burp Collaborator and interactsh automate this for blind SSRF.
- **Try the bypass catalogue**: alternative IP encodings, IPv6, redirects, DNS rebinding, parser confusion, other protocols.
- **Test from the network's point of view:** can the fetcher reach metadata? Internal services? Can pods reach the node's metadata endpoint?
- **Include SSRF in threat models** for new features that take URLs, and in code review checklists.

## 8. Why it matters more in cloud and microservice systems

SSRF's impact has grown with architecture trends:

- **Metadata credentials** turn a read-only fetch bug into cloud account access.
- **Microservices** mean many internal HTTP APIs, some assuming that the network is trusted.
- **Service meshes and sidecars** expose admin ports on localhost (Envoy's admin interface, for example) that should never be reachable from application-controlled requests.
- **Serverless and containers** may expose credentials through environment variables or local endpoints (ECS task metadata at `169.254.170.2`, for example), which `file://` or localhost SSRF can reach.
- **Integrations everywhere**: webhooks, OAuth, import features and AI agents that browse URLs on users' behalf all create new fetch surfaces. An LLM tool that fetches URLs is an SSRF surface like any other, and needs the same egress controls.

OWASP's 2021 data showed a relatively low incidence rate (2.72%) but above-average testing coverage and high exploit and impact ratings, and it was the top item in the community survey. That combination, uncommon but severe, is typical of SSRF.

## Key takeaways

- SSRF makes your server fetch a URL the attacker chooses, reaching metadata services, internal APIs and localhost services the attacker can't reach directly.
- It hides in webhooks, link previews, imports, document renderers, XML parsers and discovery URLs; inventory these features.
- Capital One 2019: a misconfigured WAF, SSRF to IMDSv1, an over-privileged role and S3 access. The OCC's $80 million penalty cited weak risk assessment before moving to the cloud.
- IMDSv2 requires a `PUT`-initiated session token, refuses requests with `X-Forwarded-For`, and sends tokens with TTL 1; AWS has moved it towards the default since 2023. GCP and Azure require metadata headers.
- Deny lists and regexes fail against encodings, internal DNS, redirects, DNS rebinding and parser confusion.
- Defend in layers: allow lists or connection-time IP checks, no redirects, HTTP(S) only, no raw responses, isolated fetchers behind an egress proxy, deny-by-default networks, authenticated internal services, IMDSv2, least-privilege roles and credential-misuse detection.

## Discussion questions

1. List every feature in your product that fetches a URL supplied or influenced by a user. Which of them could reach your cloud metadata service today?
2. Are all your instances and node groups enforcing IMDSv2? How would you find any that aren't, and which software might break?
3. If an attacker obtained your web tier's instance credentials, what could they do? What's the smallest change that would shrink that?
4. Your webhook system validates that the hostname resolves to a public IP before sending. Describe how DNS rebinding could bypass it, and how you'd fix the design.
5. Which internal services do you rely on network location to protect? What would it take to require authentication for them?

## Sources

- AWS Security Blog, Colm MacCárthaigh, "Add defense in depth against open firewalls, reverse proxies, and SSRF vulnerabilities with enhancements to the EC2 Instance Metadata Service," 19 November 2019. https://aws.amazon.com/blogs/security/defense-in-depth-open-firewalls-reverse-proxies-ssrf-vulnerabilities-ec2-instance-metadata-service/
- AWS News Blog, Jeff Barr, "Amazon EC2 Instance Metadata Service IMDSv2 by default," November 2023. https://aws.amazon.com/blogs/aws/amazon-ec2-instance-metadata-service-imdsv2-by-default
- OCC News Release 2020-101, "OCC Assesses $80 Million Civil Money Penalty Against Capital One," 6 August 2020. https://www.occ.treas.gov/news-issuances/news-releases/2020/nr-occ-2020-101.html
- OWASP Top 10:2021, A10 Server-Side Request Forgery. https://top10.owasp.org/2021/A10_2021-Server-Side_Request_Forgery_(SSRF)/
- OWASP Server-Side Request Forgery Prevention Cheat Sheet.
- Orange Tsai, "A New Era of SSRF: Exploiting URL Parser in Trending Programming Languages!", Black Hat USA 2017.
- Capital One's July 2019 cyber incident announcement; US Department of Justice releases on the case.
- Microsoft Security Response Center guidance on Exchange Server vulnerabilities (CVE-2021-26855), March 2021.
- Google Cloud and Azure documentation on their instance metadata services; Stripe's Smokescreen project.
- Earlier readings on this site: webhooks, mTLS and workload identity, secrets management, API keys and machine authentication, browser security model, Log4Shell.

*Verification note: the IMDSv2 mechanism and its defences (PUT, token headers, six-hour sessions, X-Forwarded-For refusal, TTL 1) and the post's author and date; the 2023 to 2024 IMDSv2 default changes; the OCC penalty date, amount and stated reasons; and OWASP A10's incidence rate, CWE mapping, survey ranking and prevention advice were checked against the cited pages today. The Capital One victim counts, the WAF and S3 details and the 2022 conviction, ProxyLogon, Orange Tsai's talk title, GCP and Azure header names, IPv6 and ECS metadata addresses, GuardDuty findings and Smokescreen are from memory rather than re-checked today. The layered defence list is my synthesis of OWASP guidance and common practice.*
