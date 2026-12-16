---
title: "Shrinking certificate lifetimes: ACME, ARI and automating TLS for good"
date: 2026-12-16
summary: Why public TLS certificates are heading from 398 days to 47 and what teams need to change. Covers why certificates expire, why revocation never worked well (CRLs, OCSP, soft-fail, Let's Encrypt ending OCSP in 2025), the CA/Browser Forum SC-081 schedule and Let's Encrypt's 64-day, 45-day and 6-day plans, how ACME works (orders, authorizations, HTTP-01, DNS-01, TLS-ALPN-01, CAA), renewal timing with ARI, DNS validation safely and DNS-PERSIST-01, deploying and reloading certificates across fleets, inventory with Certificate Transparency, expiry and mass-revocation incidents, private PKI, and a migration checklist.
tags: security, infrastructure
daily: true
---

Expired certificates are among the most embarrassing outages in the industry: everything is healthy, and then at a precise second, clients start refusing to connect. Until recently they were also rare, because a public TLS certificate lasted over a year and renewal was a calendar reminder. That is ending. In April 2025 the CA/Browser Forum, the body whose rules every publicly trusted certificate authority must follow, voted to cut the maximum certificate lifetime in stages from 398 days to **47 days by March 2029**, and the first step to 200 days took effect in March 2026. Let's Encrypt is moving its default from 90 days to 64 days in February 2027 and to 45 days in 2028, and it now offers certificates that last 160 hours. At those lifetimes, anything manual breaks, and so does any automation that quietly assumed long lifetimes. This reading explains why the industry is doing this, how certificate automation actually works, and what to fix before the next deadline.

## 1. Why certificates expire at all

A TLS certificate binds a public key to a name (like `api.example.com`), signed by a certificate authority (CA) that browsers and operating systems trust. The CA checks, at issuance time, that the requester controls the name. The TLS 1.3 reading covers how the certificate is used in the handshake; here the question is how long that binding should be trusted.

Everything the CA checked can stop being true:

- The domain can change owners, but the old owner still holds a valid certificate for it.
- The private key can leak (a misconfigured backup, a compromised server, a bug like Heartbleed).
- The CA can discover it validated something incorrectly.
- The cryptography can age: algorithms such as SHA-1 had to be phased out, and a post-quantum transition is coming.

There are two ways to deal with that. You can **revoke** certificates that become untrustworthy, or you can keep lifetimes short so that bad certificates **expire** on their own. For two decades the web relied mostly on revocation. It didn't work well.

## 2. Why revocation never really worked

Two mechanisms exist for telling clients a certificate is revoked:

- **Certificate Revocation Lists (CRLs)**: the CA publishes a signed list of revoked serial numbers. Clients would have to download potentially large lists from every CA, frequently, to be current.
- **Online Certificate Status Protocol (OCSP)**: the client asks the CA's responder "is this serial still good?" during the connection.

Both have the same practical problem: if the check fails (the responder is slow, down or blocked by a captive portal), what should the browser do? Refusing to connect would make every CA outage a web outage, so browsers historically **soft-failed**: if the check didn't complete, they proceeded as if the certificate were fine. An attacker who can intercept traffic can usually also block the revocation check, so soft-fail revocation protects least in exactly the case it's meant for. OCSP also leaks privacy: the CA learns which sites each client visits.

Fixes were proposed. **OCSP stapling** has the server fetch its own OCSP response and attach it to the handshake, and the **Must-Staple** certificate extension tells clients to hard-fail without one. Uptake stayed low. Browsers moved to pushing compact revocation data themselves (Chrome's CRLSets and Firefox's CRLite are examples), which works better but covers only part of the problem.

In 2024 Let's Encrypt, the largest CA by volume, announced it would end OCSP. It stopped including OCSP URLs in new certificates, and on **6 August 2025** turned the service off, leaving CRLs as its only revocation mechanism. Its reasons were privacy (an OCSP responder sees which sites a client is checking) and simplicity. The scale was striking: at its peak in 2025 the OCSP service handled about **340 billion requests a month**, over 140,000 per second at the CDN.

The conclusion the industry reached is in the CA/Browser Forum ballot itself: revocation is unreliable and costly at scale, so **shorter lifetimes** are the dependable way to limit how long a bad certificate can be used.

## 3. The schedule

<!--diagram:cert-lifetimes-1216-->

### CA/Browser Forum ballot SC-081v3

Ballot SC-081v3 passed in April 2025. Certificate issuers voted 25 in favour, none against and 5 abstaining; all four certificate consumers that voted (Apple, Google, Microsoft and Mozilla) voted yes. It sets two schedules: the **maximum certificate validity**, and how long a CA may **reuse a domain validation** before it must check control of the domain again.

| Certificates issued on or after | Max validity | Domain validation reuse |
| --- | --- | --- |
| (before) | 398 days | 398 days |
| 15 March 2026 | 200 days | 200 days |
| 15 March 2027 | 100 days | 100 days |
| 15 March 2029 | 47 days | 10 days |

Some CAs set their own limits a day below these to leave margin (DigiCert, for example, uses 199, 99 and 46 days). The ballot's rationale lists the reasons from section 1: data goes stale, shorter periods limit the damage from misissuance, revocation is unreliable, and shorter lifetimes make it faster to move off deprecated cryptography.

The 10-day reuse limit in 2029 matters as much as the 47 days. It means a CA must re-verify domain control for almost every renewal, so the **validation** step has to be automated too, not just the request.

### Let's Encrypt's timeline

Let's Encrypt has been at 90 days since 2015 and is moving faster than the minimum:

- **13 May 2026**: the opt-in `tlsserver` profile switched to 45-day certificates.
- **10 February 2027**: the default `classic` profile moves to **64-day** certificates, and the authorization reuse period has already dropped from 30 days to 10.
- **16 February 2028**: the default moves to **45 days**, with authorization reuse of only **7 hours**.
- Throughout: an opt-in `shortlived` profile issues certificates valid for **160 hours** (just over six days), generally available since January 2026. These are also the only kind of certificate Let's Encrypt issues for **IP addresses**, since addresses change hands more often than domains.

Let's Encrypt's advice for the 2027 change is concrete: if your renewal is hard-coded to a fixed number of days before expiry, change it to renew at about **two-thirds of the lifetime**, and search your cron jobs, scripts and runbooks for values like 83, 80 or 60.

## 4. How ACME works

Nearly all of this automation runs on **ACME** (Automatic Certificate Management Environment), the protocol Let's Encrypt created and the IETF standardised as RFC 8555 in 2019. Most public CAs now support it. Knowing its moving parts helps when things go wrong.

1. **Account.** The client generates an account key pair and registers with the CA. Every later request is signed with this key.
2. **Order.** The client asks for a certificate covering a list of names (`example.com`, `www.example.com`).
3. **Authorizations and challenges.** For each name, the CA returns an authorization with one or more **challenges**, ways to prove control:
   - **HTTP-01**: serve a token at `http://<name>/.well-known/acme-challenge/<token>` on port 80. Easy for a single web server, harder behind load balancers (every node must serve the token) and impossible for names that aren't publicly reachable.
   - **DNS-01**: publish a TXT record at `_acme-challenge.<name>`. Works for internal hosts and is the **only** method for wildcard certificates, but requires the client to be able to change DNS.
   - **TLS-ALPN-01**: answer a special TLS handshake on port 443. Useful for TLS terminators that can't serve HTTP on port 80.
4. **Validation.** The CA checks the challenge from several network vantage points (multi-perspective validation, now required for public CAs) to make it harder to fool with a local network hijack.
5. **Finalize.** The client sends a certificate signing request (CSR) containing the public key. The CA issues the certificate.
6. **Download and install**, then **renew** before expiry by repeating the process.

Two related controls are worth setting up:

- **CAA records** (RFC 8659) in DNS list which CAs may issue for your domain, and can restrict issuance to a specific ACME account (`accounturi`) or validation method. Every public CA must check them. They turn "any CA, any account" into "only our CA, only our automation".
- **Rate limits.** CAs limit issuance per domain and per account. A renewal loop that fails and retries aggressively can lock you out for a while, so clients should back off on errors.

## 5. When to renew: ARI

With a 398-day certificate, "renew 30 days before expiry" was fine. With 47 days, a fixed offset is fragile, and with mass revocations it can be dangerous. **ACME Renewal Information (ARI)**, standardised as RFC 9773 in 2025, lets the CA tell each client **when** to renew.

The client asks the CA for a certificate's suggested renewal window. Normally that's around two-thirds of the way through the lifetime, spread out so that millions of clients don't renew in the same minute. If the CA has to revoke a batch of certificates (because of a validation bug, for example), it can move those certificates' windows into the past, and clients that check ARI will renew immediately, before the revocation takes effect.

Practical rules:

- Use an ACME client that supports ARI and turn it on.
- If you can't, renew at about **two-thirds** of the lifetime, plus some random jitter.
- Check renewal state **daily**, not just near expiry. A daily check is cheap and is what makes early renewal requests from the CA actually work.
- **Alert** when a certificate has less than about a third of its lifetime left and hasn't renewed. That leaves time to fix the automation before users notice.

## 6. Domain validation without opening holes

Validation is the hard part of automation, especially once reuse windows shrink to days or hours.

**HTTP-01 at scale.** Behind a load balancer, either every backend must serve the same challenge token, or the load balancer should route `/.well-known/acme-challenge/` to the one component running the ACME client. Make sure redirects to HTTPS don't break it (following a redirect is allowed, but the target must work), and that firewalls allow the CA's validation traffic from multiple locations.

**DNS-01 and credential risk.** DNS-01 needs an API credential that can modify DNS records, and a credential that can edit your whole zone is a very powerful secret to leave on web servers. Safer patterns:

- Use DNS providers' **scoped tokens** that can only edit `_acme-challenge` TXT records, if available.
- **Delegate** `_acme-challenge.example.com` with a CNAME to a separate, low-value zone used only for validation (the approach popularised by acme-dns). The ACME client only gets credentials for that zone.
- Run issuance **centrally** (a small certificate service) and distribute certificates to servers, so DNS credentials live in one place.

**DNS-PERSIST-01.** A new validation method being standardised through the CA/Browser Forum and the IETF, which Let's Encrypt expects to support in 2026, lets you publish a **persistent** TXT record once, authorising a specific ACME account, instead of updating DNS at every renewal. That removes the need for DNS write access during renewals and reduces reliance on authorization reuse. Watch for support in your CA and client.

## 7. Getting new certificates into service

Issuing a certificate is half the job. The other half is getting it loaded everywhere it's used, without downtime, every few weeks.

- **Reload, don't restart.** Most servers can reload certificates without dropping connections (NGINX `reload`, HAProxy's runtime API, Envoy's secret discovery service, Caddy and Traefik built in). Make reload part of the automation and test it; a renewed certificate on disk that the process never loaded is a classic outage.
- **Let platforms manage it** where you can. Cloud load balancers, CDNs and managed ingress (AWS Certificate Manager, Google-managed certificates, Cloudflare and others) issue, renew and deploy certificates themselves. For edge certificates this is usually the simplest and safest choice.
- **Kubernetes**: cert-manager runs ACME (and private CAs), stores certificates as Secrets, and renews them; ingress controllers and service meshes pick up changes. Watch for applications that read the certificate file once at startup and never again.
- **Fleets**: for many servers, a central issuer plus a secrets distribution system (Vault, a cloud secrets manager, or configuration management) is easier to monitor than an ACME client on every box. The secrets management reading covers distribution.
- **Rotate keys.** Generate a new private key at each renewal rather than reusing the old one. That's what makes short lifetimes limit the damage of a key leak.
- **Don't pin leaf certificates.** Mobile apps and API clients that pin a specific certificate or public key will break at each renewal. If you must pin, pin to a CA or intermediate key you control the rotation of, with backups, and know the CA's plans.
- **Watch for chain changes.** CAs rotate intermediates and roots. Serve the chain your CA provides, and keep clients' trust stores up to date (the mTLS reading tells the story of the 2021 DST Root CA X3 expiry).

## 8. Know what you have: inventory and monitoring

You can't automate certificates you don't know about. Most organisations find surprises: certificates bought years ago on a credit card, a partner-facing endpoint, a VPN appliance, an internal tool exposed for a demo.

- **Certificate Transparency (CT).** Every publicly trusted certificate must be logged in public, append-only CT logs. Search them (crt.sh and similar tools, or a CT monitoring service) for every certificate issued for your domains. That gives you an inventory, and it alerts you to certificates you didn't request.
- **Scan what you serve.** Synthetic checks that connect to each endpoint and read the certificate actually being served catch the "renewed on disk, not reloaded" case that issuance logs miss.
- **Track ownership.** Each certificate needs an owner and a renewal mechanism. "Unknown" is the category that causes outages.
- **Alert on fraction of lifetime**, not on fixed days. "30 days left" means nothing for a 47-day certificate.

## 9. What goes wrong: expiry and mass revocation

Expired-certificate outages have hit very large organisations, which is the best argument that "we'll remember" doesn't scale. Widely reported examples include a December 2018 outage at O2 and other mobile carriers, traced to an expired certificate in Ericsson network software, and a February 2020 Microsoft Teams outage caused by an expired authentication certificate. The pattern is always the same: a certificate renewed manually once a year or more, a process that depended on one person or one calendar, and no monitoring of what was actually being served.

**Mass revocation** is the other failure mode, and the reason ARI exists. When a CA finds that it issued certificates incorrectly, the rules require it to revoke them within days, sometimes 24 hours. Two well-known cases:

- In **March 2020** Let's Encrypt found a bug in how it rechecked CAA records and announced it would revoke about **3 million** certificates on short notice.
- In **July 2024** DigiCert found a problem with one of its domain validation methods and had to revoke tens of thousands of certificates within 24 hours. Some customers with critical systems that couldn't rotate certificates that quickly took legal action to delay it.

Both incidents taught the same lesson: if you **can** renew automatically at any moment, a mass revocation is a non-event. If you can't, it's an emergency. Shorter lifetimes force the first state, which is part of the point.

## 10. Internal and private PKI

The CA/Browser Forum rules apply to **publicly trusted** certificates. Internal certificates from your own CA (service-to-service mTLS, internal dashboards, devices) follow your own policy. Many organisations already use much shorter lifetimes internally: service mesh and SPIFFE workload certificates often last hours (see the mTLS and workload identity reading). The same principles apply: automated issuance, automatic reload, monitoring, and a plan for rotating the CA itself.

The public changes are a good prompt to look at internal certificates too. Long-lived internal certificates tend to be the forgotten ones: a five-year certificate on an internal API that nobody remembers until it expires.

## 11. A migration checklist

Before the March 2027 (100 days) and February 2027 (Let's Encrypt 64 days) changes:

1. **Inventory** every certificate: CT logs, load balancers, CDNs, Kubernetes secrets, appliances, mobile app pins. Assign an owner to each.
2. **Classify** each by how it renews: fully automated, automated issuance but manual deploy, or manual. Everything in the last two buckets is a future outage.
3. **Move edge certificates** to managed services where possible.
4. **Standardise on ACME** for the rest, with clients that support **ARI** and profiles.
5. **Remove fixed renewal offsets**: search for 30, 60, 80, 83 days in scripts and configs.
6. **Automate validation safely**: HTTP-01 routed to the issuer, or DNS-01 with scoped or delegated credentials; plan for DNS-PERSIST-01.
7. **Automate deployment and reload**, and verify with synthetic checks of the served certificate.
8. **Set CAA records** to your chosen CAs and accounts.
9. **Alert** on fraction of remaining lifetime and on renewal failures.
10. **Rehearse**: renew everything on demand in staging, as if a mass revocation had been announced. Time it.

## Key takeaways

- Certificates expire because what the CA verified can stop being true. Revocation was meant to handle that but soft-failed in browsers, leaked privacy, and cost a lot; Let's Encrypt shut down OCSP on 6 August 2025 after serving about 340 billion requests a month at peak.
- CA/Browser Forum ballot SC-081v3 cuts maximum validity from 398 days to 200 (15 March 2026), 100 (15 March 2027) and 47 days (15 March 2029), and domain validation reuse to 10 days in 2029.
- Let's Encrypt's default goes from 90 days to 64 days on 10 February 2027 and to 45 days on 16 February 2028, with 7-hour authorization reuse; an opt-in 160-hour profile is available, and IP address certificates come only in that form.
- ACME (RFC 8555) automates orders, authorizations and HTTP-01, DNS-01 or TLS-ALPN-01 challenges. CAA records restrict who can issue for your domains.
- Renew based on ARI (RFC 9773) or at two-thirds of the lifetime, check daily, and alert on fraction of lifetime left, never fixed day counts.
- Validation is the hard part: route HTTP-01 to the issuer, scope or delegate DNS-01 credentials, and watch for DNS-PERSIST-01.
- Deployment matters as much as issuance: reload without restarts, prefer managed edge certificates, rotate keys, avoid pinning leaves, and verify what is actually served.
- Inventory with CT logs and scanning. Automatic renewal turns mass revocations, like Let's Encrypt's in 2020 and DigiCert's in 2024, into non-events.

## Discussion questions

1. How many publicly trusted certificates does your organisation have? How would you find out today, and how many renew without a human?
2. Search your scripts and configs for fixed renewal offsets. What breaks when Let's Encrypt moves to 64-day certificates in February 2027?
3. Your CA announces that a batch of your certificates will be revoked in 24 hours. Walk through what happens, endpoint by endpoint. What would you change so it's a non-event?
4. Your DNS-01 automation uses an API token that can edit your entire DNS zone, stored on every web server. What could an attacker who compromises one server do, and how would you restructure it?
5. Which internal certificates in your systems have the longest lifetimes, and what would it take to bring them under the same automation as public ones?

## Sources

- CA/Browser Forum, "Ballot SC-081v3: Introduce Schedule of Reducing Validity and Data Reuse Periods", April 2025. https://cabforum.org/2025/04/11/ballot-sc081v3-introduce-schedule-of-reducing-validity-and-data-reuse-periods/
- DigiCert, "TLS/SSL certificate validity" FAQ (dated schedule and DigiCert's own limits). https://www.digicert.com/faq/tls-ssl-certificate-validity
- Let's Encrypt, "Decreasing Certificate Lifetimes to 45 Days", 2 December 2025. https://letsencrypt.org/2025/12/02/from-90-to-45.html
- Let's Encrypt, "64-day certificates" announcement, October 2026. https://letsencrypt.org/2026/10/07/64-day-certs.html
- Let's Encrypt, "6-day and IP address certificates are generally available", 15 January 2026. https://letsencrypt.org/2026/01/15/6day-and-ip-general-availability.html
- Let's Encrypt, "OCSP Service Has Reached End of Life", 6 August 2025, and "Ending OCSP Support in 2025", December 2024. https://letsencrypt.org/2025/08/06/ocsp-service-has-reached-end-of-life.html
- RFC 8555 (ACME), RFC 9773 (ACME Renewal Information), RFC 8659 (CAA), RFC 8737 (TLS-ALPN-01), RFC 6962 and RFC 9162 (Certificate Transparency), RFC 6960 (OCSP), RFC 7633 (TLS Feature / Must-Staple).
- Let's Encrypt incident report on CAA rechecking, March 2020; DigiCert incident reports on domain validation, July 2024.
- cert-manager, Caddy and acme-dns documentation.

*Verification note: the SC-081v3 schedule and vote, DigiCert's dated schedule, Let's Encrypt's 64-day, 45-day, authorization reuse, 160-hour and IP certificate details, and the OCSP shutdown date, reasons and request volumes were checked against the linked pages today. ACME, ARI, CAA and CT mechanics are from the RFCs as I know them. The 2018 O2/Ericsson and 2020 Microsoft Teams expiries and the 2020 Let's Encrypt and 2024 DigiCert mass revocations are from memory of widely reported incidents, so exact counts and timings should be checked against the original reports.*
