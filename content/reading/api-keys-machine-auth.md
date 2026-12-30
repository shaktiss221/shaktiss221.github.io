---
title: "API keys and machine authentication, done properly"
date: 2026-12-30
summary: How to design, store, scope, detect, rotate and eventually replace API keys. Covers why machine credentials differ from human ones, the spectrum from static keys to signed requests to short-lived tokens and workload identity, key format design (prefixes, IDs, entropy, checksums, GitHub's 2021 token formats), hashing keys at rest and constant-time checks, scopes and restrictions, leak detection with secret scanning and push protection (39 million leaked secrets on GitHub in 2024), rotation with overlap, request signing with AWS SigV4, SigV4a and RFC 9421, moving to OAuth client credentials and OIDC federation, two incidents, and a checklist.
tags: APIs, security
daily: true
---

The humble API key is the most common credential on the internet and one of the most frequently leaked. It's a long random string that a program sends with each request to prove which account it acts for. Unlike a person's password, it has no second factor, rarely expires, gets copied into config files, CI variables, laptops and chat messages, and is often shared by several systems. GitHub reported finding more than 39 million leaked secrets in repositories in 2024 alone. The good news is that a few design decisions, most of them cheap if made early, turn API keys from a liability into a manageable credential: a recognisable format, hashing at rest, narrow scopes, leak detection, painless rotation, and a path towards short-lived credentials that don't need to be stored at all. This reading walks through those decisions from both sides, as an API provider issuing keys and as a team holding them.

## 1. Why machine credentials are different

Human authentication has evolved towards passwords plus second factors, passkeys and short sessions (covered in the passkeys reading). Machine authentication can't lean on any of that:

- **No human in the loop.** A batch job at 03:00 can't tap a phone. Whatever the job presents must be enough on its own.
- **Long-lived by default.** Keys are created once and pasted into configuration. Nobody wants to update twenty deployments monthly.
- **Many copies.** The same key ends up in a secrets manager, a CI system, a developer's `.env` file, a Docker image layer, a log line and a support ticket.
- **Broad blast radius.** Keys often grant full account access because scoping was an afterthought.

So the design goal is different. Instead of making each authentication event strong, you make credentials **easy to recognise, narrow in power, cheap to revoke and rotate, and ideally short-lived**.

## 2. The spectrum of options

From simplest to strongest:

1. **Static bearer API keys.** The client sends the key in a header (`Authorization: Bearer ...`). Anyone who has the string can use it. Simple and universal; the rest of this reading is mostly about doing it well.
2. **Signed requests.** The client holds a secret but never sends it. Instead it computes a signature over the request (method, path, headers, body hash, timestamp) and sends the signature. A captured request can't be replayed after a short window or modified. AWS Signature Version 4 is the best-known example.
3. **Short-lived tokens from a long-lived credential.** The client uses a key, a private key, or a client secret once to obtain an access token valid for minutes to an hour (OAuth 2.0 client credentials). A leaked token expires quickly; the long-lived credential is used rarely and can be better protected.
4. **Identity without stored secrets.** The platform vouches for the workload: cloud instance roles, Kubernetes service account tokens, mTLS certificates issued to workloads (SPIFFE), or OIDC federation where a CI system's signed identity token is exchanged for cloud credentials. Nothing long-lived to leak.

Most APIs offered to external developers still use option 1 because it's the easiest to adopt, often with option 3 for larger integrations. Inside your own infrastructure, aim for option 4.

## 3. Designing the key format

If you issue keys, the format matters more than it seems.

<!--diagram:api-key-anatomy-1230-->

**Enough entropy.** At least 128 bits of cryptographically secure randomness in the secret part, encoded in base62 or base64url. Then brute force is irrelevant and you can use fast hashing at rest (section 4).

**A recognisable prefix.** Stripe popularised prefixes like `sk_live_` and `pk_test_` that say what a key is at a glance: secret or publishable, live or test. GitHub's April 2021 post on its new token formats explains the reasoning in detail. Each token type got a prefix, `gh` plus a letter and an underscore: `ghp_` for personal access tokens, `gho_` for OAuth tokens, `ghu_` user-to-server, `ghs_` server-to-server, `ghr_` refresh tokens. The underscore was chosen because it isn't a Base64 character, so random hashes are unlikely to match the pattern, and because double-clicking selects the whole token. GitHub expected the prefix alone to bring secret-scanning false positives down to about **0.5%**.

**A checksum.** GitHub's tokens end in a 6-character **CRC32 checksum** encoded in base62. A scanner can reject strings that look like tokens but aren't, without a database lookup, and typos fail fast with a clear error.

**A public key ID.** Embedding a non-secret identifier (or deriving one) lets you find the key's record directly, show "key ending in ...3kF9" or "key `7Hq2xK9m`" in dashboards and logs, and revoke a key by ID without ever handling the secret again.

**Separate test and live environments.** Distinct prefixes for test and live keys, with test keys unable to touch real money or data, prevent a whole class of mistakes and let scanners treat a leaked test key as lower severity.

**Publishable versus secret.** Some keys are meant to be embedded in browsers or mobile apps (they identify an account and can only do safe things, such as creating a payment token). Make them visibly different from secret keys and make sure the server enforces that they can do nothing dangerous.

## 4. Storing and checking keys

Treat API keys like passwords on the server side: **store a hash, not the key**.

- **Show the key once** at creation, then store only a hash plus metadata (owner, scopes, created, last used, expiry). If your database leaks, the keys don't.
- **Which hash?** Password hashing functions such as Argon2 or bcrypt are deliberately slow because human passwords are guessable. A 128-bit random key isn't guessable, so a fast cryptographic hash (SHA-256) or an HMAC with a server-side secret ("pepper") is appropriate and keeps per-request verification cheap. Use slow hashes only if keys can be low-entropy, which they shouldn't be.
- **Look up by ID, compare in constant time.** Parse the key ID from the presented key, fetch the record, hash the presented secret and compare with a constant-time function. Don't look up by the raw secret in an index that might be logged or timed.
- **Cache validated keys briefly.** Hashing and a database read on every request is fine at moderate scale; at high scale, cache the validation result (keyed by a hash, never the raw key) for seconds to a minute, and make revocation invalidate the cache.
- **Never log the secret.** Log the key ID. Scrub `Authorization` headers from request logs, error trackers and traces. Many leaks happen through logs, not repositories.

## 5. Scopes and restrictions

A key should be able to do as little as possible:

- **Scopes or permissions** per key: read-only versus write, specific resources, specific API areas. Stripe's restricted keys and GitHub's fine-grained personal access tokens are examples of moving from "full account" keys to scoped ones.
- **Resource restrictions:** this key can only touch these repositories, projects, buckets or tenants.
- **Network restrictions:** optional IP allowlists or VPC restrictions for server-to-server keys.
- **Expiry:** default expirations (90 days, a year) with reminders, plus the option of non-expiring keys only where justified.
- **Owner as a service account,** not a person. Keys tied to an employee's account break when they leave, and are hard to audit.
- **Per-key rate limits and quotas,** so one leaked or buggy key can't exhaust an account's capacity (see the rate limiting reading).
- **Last-used tracking** so you and your customers can find and delete keys nobody uses.

Expose all of this in a UI and API so customers can manage keys themselves, including listing keys by last use and revoking them instantly.

## 6. Detecting leaks

Assume keys will leak. The question is how fast you find out.

**Secret scanning.** GitHub scans public repositories (and private ones for customers who enable it) for patterns of known credential types. Through its **secret scanning partner program**, a provider registers its key patterns and an endpoint; when GitHub finds a match in a public repository, it notifies the provider, which can verify the key and revoke it or alert the customer, often within minutes. This is where prefixes and checksums pay off: they make patterns precise. GitHub's April 2025 post reports **more than 39 million leaked secrets found in 2024**, and says exposed secrets can be exploited within seconds, because attackers scan public commits continuously too.

**Push protection.** Better than finding a leak is preventing it. GitHub's push protection blocks pushes that contain recognised secrets, and it is on by default for public repositories; the same 2025 post says it blocks several secrets every minute. Pre-commit hooks and CI scanners (gitleaks, TruffleHog and similar) do the same inside your own pipelines.

**Beyond Git.** Keys leak through container images, CI logs, crash reports, chat, browser extensions and paste sites. Scan images and artefacts, scrub logs, and watch for usage anomalies: a key suddenly used from a new country, at a new rate, or against endpoints it never called.

**Canary tokens.** Plant fake credentials ("honeytokens") in places attackers look: config files, internal wikis, old repositories. Any use of them is an alarm with no false positives.

**Respond automatically.** When a provider learns a key leaked, the best practice is to revoke or quarantine it and notify the owner, rather than only email a warning. Customers grumble briefly; attackers get nothing.

## 7. Rotation without outages

Rotation is where key designs succeed or fail in practice. If rotating a key requires downtime or a coordinated change across many systems, it won't happen until there's an incident, when it will happen badly.

- **Allow two active keys per client.** Issue the new key, deploy it to all consumers, confirm traffic has moved (using last-used data), then revoke the old one. AWS IAM's limit of two access keys per user exists for exactly this pattern.
- **Centralise distribution.** Keys should come from a secrets manager at runtime, not be baked into images or config files, so rotation means updating one place (the secrets management reading covers this).
- **Automate it.** Scheduled rotation for keys you control, triggered by expiry policies; tooling that rotates all keys for a service on demand after an incident.
- **Practise.** The CircleCI security incident in January 2023, in which the company advised customers to rotate every secret stored in the platform, showed how painful mass rotation is for teams that had never done it. Teams with automated rotation finished in hours; others spent weeks.

## 8. Signed requests

Bearer keys have a fundamental weakness: whoever sees the request sees the credential. **Request signing** fixes that by sending proof of the secret, not the secret.

**AWS Signature Version 4** is the most widely deployed scheme. The client builds a **canonical request** (method, path, sorted query string, selected headers, a hash of the body), creates a string to sign that includes a timestamp and a "credential scope," and computes an HMAC with a **signing key derived from the secret** through a chain of HMACs over the date, region and service. AWS's documentation highlights three properties:

- **Identity:** only someone with the secret could produce the signature.
- **Integrity:** the request can't be modified in transit without invalidating the signature.
- **Replay protection:** in most cases, a request must reach AWS within **five minutes** of its timestamp.

Because the signing key is scoped to one service, one region and one day, a leaked derived key is far less useful than the secret itself. **SigV4a** extends this with asymmetric ECDSA signatures that can be verified in multiple regions, so AWS only needs to store public keys, which is used for multi-region features such as S3 Multi-Region Access Points.

For general HTTP APIs, **RFC 9421, HTTP Message Signatures** (2024), standardises how to sign selected components of an HTTP message, with either HMAC or public-key algorithms. Webhook signatures (covered in the webhooks reading) are a simpler cousin: an HMAC over the raw body plus a timestamp.

Signing has costs: clients need libraries (hand-rolled canonicalisation is a rich source of bugs), clocks must be roughly in sync, and debugging "signature does not match" errors frustrates developers. That's why most developer-facing APIs stick with bearer keys over TLS, and why signing shows up where the stakes or the scale justify it.

## 9. Moving beyond long-lived secrets

The strongest machine credential is one that doesn't exist long enough to leak usefully.

**OAuth 2.0 client credentials.** A service authenticates to an authorization server (with a client secret, or better, a signed JWT using a private key, `private_key_jwt`) and receives an access token valid for minutes to an hour. Resource servers validate the token without seeing the long-lived credential. Scopes live in the token. Revocation is mostly a matter of not issuing new tokens. The OAuth reading covers the details.

**Workload identity federation.** Instead of storing a cloud access key in CI, configure the cloud to trust the CI provider's identity tokens. GitHub Actions, GitLab CI and others issue a short-lived OIDC token per job describing the repository, branch and workflow; AWS, Google Cloud and Azure can exchange it for temporary credentials limited to a specific role, with conditions such as "only the `main` branch of this repository." Nothing long-lived is stored in CI at all.

**Platform identities.** Cloud instance and container roles, Kubernetes service accounts with projected tokens, and SPIFFE/mTLS identities (covered in the mTLS reading) give every workload a credential that the platform rotates automatically.

**Why this matters: a classic incident.** Uber disclosed in 2017 that attackers had obtained data on about 57 million riders and drivers in a 2016 breach, after finding cloud credentials in a private code repository the attackers had accessed. Long-lived keys in code are exactly the pattern that federation and platform identity remove. Each of these replacements turns "a secret someone might copy" into "an identity the platform vouches for, for the next hour."

## 10. A checklist

**If you issue API keys:**

1. Generate at least 128 bits of secure randomness; use a recognisable prefix with type and environment, a public key ID and a checksum.
2. Show keys once; store only a hash (SHA-256 or HMAC with a pepper); compare in constant time; never log secrets.
3. Support scopes, resource restrictions, expiry, per-key rate limits and last-used tracking; tie keys to service accounts.
4. Join secret scanning partner programmes and revoke or quarantine leaked keys automatically.
5. Allow at least two active keys per client so rotation needs no downtime.
6. Offer short-lived tokens (client credentials) or signed requests for high-value integrations, and OIDC federation where your platform can support it.

**If you hold API keys:**

1. Keep them in a secrets manager and inject them at runtime; never commit them or bake them into images.
2. Enable push protection and secret scanning on every repository; scan images and CI logs.
3. Use the narrowest scope the provider offers, one key per consuming service, owned by a service account.
4. Rotate on a schedule and rehearse mass rotation.
5. Replace long-lived cloud keys in CI and workloads with federation and platform identities.
6. Plant canary tokens and alert on anomalous key usage.

## Key takeaways

- Machine credentials have no second factor and too many copies, so design for recognisability, narrow power, fast revocation, easy rotation and short lifetimes.
- A good key format has a typed prefix, a public ID, at least 128 bits of secret and a checksum. GitHub's 2021 formats (`ghp_` and friends, with a CRC32 checksum) aimed to cut scanning false positives to about 0.5%.
- Store only hashes; high-entropy keys can use fast hashes. Look up by ID, compare in constant time, never log secrets.
- Scope keys narrowly, tie them to service accounts, track last use and set expiries.
- Leaks are routine (GitHub found more than 39 million in 2024): use secret scanning, push protection, partner revocation, canaries and anomaly detection.
- Rotation needs two active keys and centralised distribution; practise it before an incident forces you to.
- Signed requests (AWS SigV4 with scoped derived keys and a five-minute replay window, SigV4a, RFC 9421) avoid sending the secret at all.
- The end state is no long-lived secrets: OAuth client credentials, OIDC federation from CI, and platform workload identities.

## Discussion questions

1. Pick one API key your team holds. Where are all its copies right now, what can it do, and how long would it take to rotate it without an outage?
2. If you issue keys to customers, could a scanner recognise your keys from their format alone? What would adding a prefix and checksum to existing keys involve?
3. Are your API keys stored hashed? If your database were dumped tomorrow, which customer credentials would the attacker have?
4. Which long-lived cloud credentials live in your CI system today? What would it take to replace them with OIDC federation?
5. When a provider tells you one of your keys leaked, what happens next: who is notified, how fast is it revoked, and how do you check whether it was used?

## Sources

- Indigo K, "Behind GitHub's new authentication token formats", GitHub Blog, April 2021. https://github.blog/engineering/platform-security/behind-githubs-new-authentication-token-formats/
- GitHub Blog, "GitHub found 39M secret leaks in 2024. Here's what we're doing to help", April 2025. https://github.blog/security/application-security/next-evolution-github-advanced-security/
- GitHub Docs, "Secret scanning for partners" and push protection documentation. https://docs.github.com/en/code-security/concepts/secret-security/secret-scanning-for-partners
- AWS IAM User Guide, "AWS Signature Version 4 for API requests" (signing process, scoped keys, five-minute window, SigV4a). https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_sigv.html
- RFC 9421, "HTTP Message Signatures" (2024); RFC 6749 and RFC 7523 for OAuth client credentials and JWT client authentication.
- Stripe API documentation on API keys and restricted keys; GitHub Actions documentation on OpenID Connect.
- CircleCI security incident report, January 2023; Uber's 2017 disclosure of its 2016 data breach.
- OWASP cheat sheets on secrets management and REST security.
- Earlier readings on this site: secrets management, OAuth 2.0 and OpenID Connect, mTLS and workload identity, webhooks, rate limiting, password storage, software supply chain.

*Verification note: GitHub's token prefixes, underscore and checksum rationale and 0.5% false-positive estimate; GitHub's 2024 leak count, push protection statements and exploitation-speed remark; and AWS SigV4's protections, scoped signing key, five-minute window and SigV4a design were checked against the cited pages today. Stripe's key prefixes and restricted keys, AWS's two-access-key limit, RFC 9421's publication year, OIDC federation details, the CircleCI and Uber incident details, and hashing guidance are from memory and general practice rather than re-checked today. The checklists are my synthesis.*
