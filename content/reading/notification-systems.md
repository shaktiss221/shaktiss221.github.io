---
title: "Designing a notification system: push, fan-out and deciding not to send"
date: 2026-12-24
summary: How production notification systems work, from a product event to a buzz on someone's phone. Covers the pipeline (events, fan-out, decision, routing, senders, feedback), how APNs, FCM and Web Push actually behave (HTTP/2, payload limits, priorities, collapse IDs, storage, token auth, the FCM HTTP v1 migration), the device token registry and its lifecycle, fan-out for large audiences and per-tenant fairness, the decision engine (preferences, presence, dedupe, rate limits, quiet hours, digests, expiry), payload content and privacy, retries and error handling per provider response, the in-app inbox as source of truth, end-to-end tracing (Slack's notification tracing and 2026 preferences rebuild), email and SMS specifics, and a build checklist.
tags: messaging, APIs, infrastructure
daily: true
---

Notifications look like the simplest feature in a product: something happens, you tell the user. In practice they are a distributed system with three hard parts. First, **fan-out**: one event, such as an `@channel` message in a large workspace, can mean hundreds of thousands of recipients within seconds. Second, **the decision**: for each recipient, should this notification be sent at all, now or later, on which device, and merged with what? Third, **the last mile** runs through Apple's and Google's push services, which are best-effort, reorder and drop messages, and change their APIs on their own schedule. Get any of it wrong and users either miss things that matter or turn notifications off entirely. Slack has written that notification problems were one of its top three drivers of customer support tickets, with the lowest satisfaction scores and the longest resolution times of any category. This reading walks through how a good notification system is built, stage by stage, and what the platform services actually promise.

## 1. The shape of the system

Almost every mature notification system has the same stages, whatever it's called internally:

1. **Trigger.** A product event happens: a message is posted, an order ships, a price crosses a threshold. The producing service emits an event with an idempotency key, ideally through an outbox so the notification can't fire for a transaction that rolled back.
2. **Fan-out.** Work out who could be notified: the channel's members, the document's collaborators, the followers of an account. This is where one event becomes many jobs.
3. **Decide.** For each recipient, apply preferences, mutes, presence, deduplication, rate limits, quiet hours and batching rules. Most candidate notifications should die here.
4. **Render and route.** Build the content (localised, with a deep link) and choose the channels: in-app inbox, mobile push, web push, email, SMS.
5. **Send.** Thin, rate-limited clients talk to APNs, FCM, Web Push services, an email provider or an SMS gateway.
6. **Feedback.** Provider responses (invalid tokens, throttling), delivery and open events, unsubscribes and dismissals flow back to the token registry, the decision logic and analytics.

<!--diagram:notification-pipeline-1224-->

Two principles hold the whole thing together. **Every stage is asynchronous and idempotent**: each step can be retried without the user getting two buzzes. And **the in-app state is the source of truth**: a push is a hint that something changed, not the record of it. If a push is lost, the user should still see the item when they open the app.

## 2. The platform push services

You don't connect to phones directly. iOS devices keep one persistent connection to Apple Push Notification service (APNs), Android devices with Google Play services keep one to Firebase Cloud Messaging (FCM), and browsers keep one to their vendor's push service. Your server hands a message to the platform service, which delivers it when it can. Understanding exactly what each one promises explains a lot of "why didn't I get that?" bugs.

### APNs

Apple's documentation describes the provider API in detail:

- **Transport.** HTTP/2 over TLS 1.2 or later, to `api.push.apple.com` (or the sandbox host for development builds). One request per notification, `POST /3/device/<device_token>`. You can open multiple connections and many concurrent streams per connection; Apple asks you to reuse connections "for many hours to days," resolve DNS freshly before each new connection, and spread bursts across connections. The old binary protocol stopped working on 31 March 2021.
- **Authentication.** Either a provider certificate (which expires and must be rotated) or **token-based authentication**: a JWT signed with a key from your developer account, sent as `authorization: bearer`. Token auth supports every push type and doesn't expire yearly like certificates, so most teams use it. The JWT itself must be regenerated periodically (Apple's guidance is roughly hourly), and APNs rejects tokens that are refreshed too often.
- **Payload.** JSON, uncompressed, **at most 4 KB (4096 bytes)**, or 5 KB for VoIP pushes. That's small: a notification carries a title, body, badge count and a few IDs, not the content itself.
- **Headers that matter.** `apns-push-type` (alert, background, voip, liveactivity and others) must match the payload. `apns-priority` is 10 to send immediately, 5 to send based on the device's power state, or 1 to prioritise power over everything and never wake the device; background pushes must use 5. `apns-expiration` says how long APNs should keep trying (0 means try once and don't store). `apns-collapse-id`, up to 64 bytes, makes a new notification replace an earlier one with the same ID on the device. `apns-id` is a UUID you set for tracing.
- **Delivery semantics.** Apple calls APNs "a best-effort service" that "may reorder notifications you send to the same device token." If the device is offline, APNs stores notifications for up to 30 days depending on expiration, but **stores only one notification per app** per device: if you send five while the phone is off, it usually gets the latest. Low-priority pushes may be batched, throttled or not delivered at all depending on how the user uses your app and the device's power state.
- **Responses.** Each request gets a status. 200 means APNs accepted it (not that it was shown). A 410 with reason `Unregistered` means the token is no longer valid for your app, typically because the app was uninstalled, and you must stop sending to it. 429 means you're sending too many to one token; 5xx means retry with backoff.

### FCM

FCM serves Android and can also relay to iOS and the web. The main things to know:

- **HTTP v1 API.** Google deprecated the legacy HTTP and XMPP APIs on 20 June 2023, and shutdown began on 22 July 2024. The v1 API uses short-lived OAuth 2.0 access tokens from a service account instead of a long-lived server key; Google's migration guide notes that a leaked token is usable for only about an hour. Messages are project-scoped and sent to a `token` or a `topic`, with platform-specific blocks (`android`, `apns`, `webpush`) so one request can carry per-platform settings.
- **Notification versus data messages.** A *notification* message is displayed by the system when the app is in the background. A *data* message is handed to your app's code, which decides what to show. Data messages give control (for example, decrypting content or checking local state first) but depend on the app being allowed to run, which Android increasingly restricts for apps the user rarely opens.
- **Priority, TTL and collapse.** High priority wakes the device promptly and is meant for messages the user will see; Android may deprioritise apps that send high-priority messages that don't result in a visible notification. A TTL bounds how long FCM keeps trying, and a collapse key works like APNs's collapse ID for "the latest one is enough" messages such as a score update.
- **Errors.** `UNREGISTERED` (and HTTP 404) means the token is dead; delete it. `QUOTA_EXCEEDED` and 429 mean back off. Invalid-argument errors mean your payload is wrong and retrying won't help.

### Web Push

Browsers use an IETF standard rather than a vendor API:

- The browser subscribes through the Push API and gives your site a **subscription**: an endpoint URL on its vendor's push service plus public keys.
- Your server POSTs to that endpoint using the **Web Push protocol (RFC 8030)**, with headers for `TTL` (how long to keep it), `Urgency` (very-low, low, normal, high, so the device can save battery) and `Topic` (a replacement key, like a collapse ID).
- The payload is **end-to-end encrypted (RFC 8291)** to the browser's keys, so the push service can't read it. Your server identifies itself with **VAPID (RFC 8292)**, a signed JWT, so the push service can contact you and rate-limit per sender.
- A 404 or 410 from the endpoint means the subscription expired or was revoked; delete it.

Safari joined the standard in 2022-2023, including for web apps added to the iOS home screen, so Web Push is now a real channel on every major platform, with the caveat that users must explicitly grant permission and browsers increasingly hide permission prompts from sites that ask too early.

### What all three have in common

Each service accepts your message quickly, gives you no guarantee of display, may drop older messages in favour of newer ones, and tells you synchronously when a token is dead. That shapes the rest of the design: keep payloads small, make the latest notification self-sufficient, use collapse keys for state that supersedes itself, and treat token invalidation responses as data to act on immediately.

## 3. The device token registry

Every send needs an address: an APNs device token, an FCM registration token or a Web Push subscription. These live in a **device registry** keyed by user, and it's more subtle than a table of strings.

- **One user, many devices, many apps.** A user may have a phone, a tablet, two browsers and a desktop app, possibly with several of your apps (main app, companion app). Store tokens per (user, app, platform, device), with the app version, OS, locale, time zone and last-seen time.
- **Tokens change.** Apps should register on every launch and send the current token; the platform can rotate tokens, and reinstalling or restoring a device produces a new one. Upsert by device ID so an old token doesn't linger beside the new one.
- **Logout and account switching.** When a user logs out, delete or detach that device's token immediately. Otherwise the next person to log in on a shared device receives the previous user's notifications, which is both a bug and a privacy incident.
- **Environment mismatch.** Development builds use APNs's sandbox; production builds use production. Sending a sandbox token to production returns an error. Tag tokens with their environment.
- **Pruning.** Delete tokens on `Unregistered`/`UNREGISTERED`/410 responses, and expire tokens from devices not seen for months. A registry full of dead tokens wastes send capacity, inflates "sent" metrics and can trigger provider throttling.

The token registry is also personal data: it says which devices a person owns and when they were last active. Treat it with the same access controls as other user data.

## 4. Fan-out at scale

Fan-out turns one event into per-recipient work. The cases that break naive designs are large audiences and bursty, multi-tenant traffic.

**Resolve recipients in chunks.** An `@channel` in a channel with 100,000 members should not be one job that loops over 100,000 users. Split the membership into pages (say, 500 to 1,000 users each) and enqueue a job per page. Each job is small, retryable and parallel, and a failure only redoes one page.

**Separate queues by priority.** One-time passcodes, security alerts and incoming calls must not wait behind a marketing campaign to five million users. Use separate queues, or at least separate priority lanes, with their own capacity. A login code that arrives after two minutes is a failed login.

**Fairness between tenants.** In a B2B product, one large customer's announcement shouldn't delay everyone else's notifications. Partition queues by tenant or use weighted fair scheduling, and cap the share any single tenant can consume (the same ideas as in the multi-tenant SaaS and rate-limiting readings).

**Idempotency end to end.** Jobs will be retried: a worker crashes after sending but before acknowledging, or a queue redelivers. Give every candidate notification a deterministic ID such as `hash(event_id, recipient_id, channel)` and record it before or atomically with sending. A retry finds the record and skips. Pass the same ID to APNs as `apns-id` so it also shows up in provider-side debugging.

**Pre-compute or cache what the decision needs.** Each recipient's preferences, mute state, time zone and devices are read for every notification. For large fan-outs, batch-load them per page instead of one query per recipient, and cache hot data such as channel-level mute lists.

**Mind the downstream.** A big fan-out produces a burst toward APNs and FCM. Spread it across connections, respect per-provider concurrency limits, and let the queue absorb the burst rather than opening thousands of new connections.

## 5. The decision engine: when not to send

Fan-out produces candidates; the decision stage turns them into the few notifications a user actually wants. This is where product quality is decided, and it's mostly logic about **not** sending.

**Preferences.** Users need control at sensible granularity: per channel or project, per notification type, per delivery channel. Slack's March 2026 write-up on rebuilding its notification preferences describes the failure mode of an organically grown model: desktop and mobile had separate preference systems, "what" a user was notified about was tightly coupled to "how" they were notified, and settings didn't sync reliably. The rebuild separated the two (channel options became All new posts, Mentions, or Mute; push became a separate, unified toggle across desktop and mobile). Notably, they mapped the old "Off" setting to "Mentions with push disabled" **at read time** rather than migrating millions of rows, so they could roll back safely. Settings engagement rose about 5x after launch.

**Presence and device awareness.** If the user is actively using your desktop app, don't also buzz their phone. Many messaging products delay mobile push by a short interval when the user is active elsewhere and cancel it if the item is read in the meantime. This requires presence data the decision engine can query quickly and a delayed-job mechanism that can be cancelled.

**Deduplication and collapsing.** Ten likes on a photo in a minute should be one notification ("Alex and 9 others liked your photo"), not ten. Use collapse keys so a newer notification replaces the older one on the device, and keep a short-lived per-user, per-object window on the server to merge events before sending.

**Rate limits and budgets.** Put a ceiling on how many notifications of each class a user can receive per hour or day. When the budget is exhausted, drop low-value notifications or fold them into a digest. This protects users from bugs too: a loop that generates a notification per row will hit the cap instead of sending thousands of pushes.

**Quiet hours and time zones.** Respect the device's do-not-disturb, and for non-urgent notifications, hold them until the user's local morning. That needs the user's time zone, ideally from the device rather than the account's sign-up location.

**Digests.** Some activity is better as a summary: a daily email of unread mentions, a weekly report. A digest is a scheduled job that reads a per-user queue of suppressed or low-priority items, which means the decision engine must store what it chose not to send.

**Expiry.** Many notifications are only useful for a short time: "your driver is arriving," "your meeting starts in 5 minutes," a live score. Set server-side expiry and provider TTLs so stale ones are dropped rather than delivered hours later when the phone reconnects.

**Learned ranking (carefully).** Large consumer apps use models to predict which notifications a user is likely to engage with and to tune volume per user. Discord, LinkedIn and others have written about this. It works best layered on top of explicit rules and preferences, with guardrails, because optimising purely for opens tends to produce more notifications and more people turning them off.

## 6. Content, payloads and privacy

**Keep payloads small and self-sufficient.** With 4 KB to work with and older notifications possibly dropped, each push should carry what's needed to display it and a deep link or ID for the app to fetch the full item. Don't rely on a sequence of pushes arriving in order.

**Render late.** Generate the text as close to sending as possible, in the recipient's locale, with current data. A notification composed when the event fired ("3 new messages") may be wrong by the time it's delivered.

**Lock-screen privacy.** Notification text appears on lock screens and smartwatches, and passes through Apple's and Google's servers. Don't put one-time codes for other services, health details or financial amounts in the visible text unless the user opted in. Products with end-to-end encryption send a minimal or encrypted push and use an iOS Notification Service Extension or an Android data message to fetch or decrypt the content on the device.

**Deep links that work.** A notification that opens the app's home screen instead of the item is a broken notification. Test deep links for every notification type, including when the app isn't running and when the user is logged out.

**Badges are state, not events.** Badge counts should come from the server's count of unread items, sent with each push, not incremented on the device. Otherwise lost or collapsed pushes make the badge drift.

## 7. Delivery, retries and errors

Treat provider responses as a small state machine:

| Response | Meaning | Action |
|---|---|---|
| 200 / success | Accepted by the provider | Record "sent"; don't assume displayed |
| 410 `Unregistered`, FCM `UNREGISTERED`, Web Push 404/410 | Token or subscription is dead | Delete the token; don't retry |
| 400 bad payload / invalid argument | Your request is wrong | Don't retry; alert, because it's a bug |
| 403 / auth errors | Bad credentials or expired token | Refresh the JWT or OAuth token; if still failing, stop and alert |
| 429 / quota exceeded | Too many to one device or overall | Back off with jitter; reduce rate |
| 5xx / connection errors | Provider trouble | Retry with exponential backoff and a cap; consider a circuit breaker |

A few practices follow from this:

- **Retry with a deadline.** A notification has a useful lifetime. Retrying for an hour is pointless for "your ride is here." Pass the deadline along and give up when it passes.
- **Circuit-break per provider.** If APNs is returning errors, stop hammering it and let the queue hold messages. Don't let APNs trouble slow down email or FCM; use separate worker pools per provider (bulkheads).
- **Credential monitoring.** Expiring APNs certificates have caused many outages. Prefer token auth, and alert well before any certificate or key expires.
- **Measure the funnel.** "Sent" is what you control; "delivered," "displayed" and "opened" come from the client. Have the app report receipt and open events with the notification ID so you can see where notifications disappear.

And remember why the inbox matters: because the platform services are best-effort, the user's in-app notification list or activity feed must be complete on its own, synchronised when the app opens. Push gets attention; the inbox holds the truth.

## 8. Observability: tracing a notification

When a user says "I didn't get notified," someone has to answer: was an event emitted, did fan-out include them, did the decision engine suppress it and why, was it sent to which tokens, what did APNs say, did the device receive it, did they open it? Slack's 2023 post on tracing notifications describes how bad this was before they built proper tooling: each system had its own logging format, investigations took days of senior engineers' time, and notification tickets had the longest resolution times.

Their fix was to model the notification's journey as a single trace across the webapp, job queue, push service and clients, with spans for trigger, notify, sent, received, opened and read. While general backend requests were sampled at 1%, **notification flows were traced at 100%**, because support needs to look up any specific notification. Triage time for notification tickets fell by 30%.

Practical takeaways for your own system:

- Generate the notification ID at the decision stage and carry it everywhere, including in the payload so clients can report back.
- **Log suppressions with reasons** ("muted channel," "user active on desktop," "rate limit"). Most "missing notification" reports are correct suppressions that the user didn't understand, and the reason is the answer.
- Build a support tool that shows a user's recent notification decisions and deliveries. It pays for itself in support hours.
- Dashboards: send rate by type and channel, provider error codes, token invalidation rate, end-to-end latency from event to send, open rate and opt-out rate by notification type. A rising opt-out rate for one type is a product bug.

## 9. Email and SMS are different animals

Email and SMS often sit behind the same router, but their constraints differ.

**Email** is cheap per message and slow to fix when it goes wrong. Deliverability depends on sender reputation: authenticate with SPF, DKIM and DMARC, keep bounce and complaint rates low, and handle bounces and complaints by suppressing those addresses. Since 2024, Gmail and Yahoo require bulk senders to authenticate, support one-click unsubscribe and keep spam complaint rates low, so marketing and transactional mail are often sent from separate domains or IP pools to protect the transactional stream (password resets, receipts).

**SMS** is expensive, regulated and a fraud target. Costs vary widely by country. Many countries require sender registration (in the US, 10DLC registration for application-to-person traffic). "SMS pumping" fraud, where attackers trigger OTP messages to premium numbers they profit from, has cost companies large sums, so rate-limit OTP sends per phone number, per IP and per country, and watch for unusual destination mixes. Use SMS for what needs it (one-time codes, critical alerts) and push or email for the rest.

## 10. Build or buy

Several products and services handle parts of this: Amazon SNS and Azure Notification Hubs for platform delivery; OneSignal and Airship for mobile engagement; Courier, Knock and the open-source Novu for the routing, preferences, templates and inbox layer. They make sense when notifications aren't core to your product or your team is small: the provider integrations, token handling and preference UIs are a lot of undifferentiated work.

Building your own makes sense when notifications are central to the product (messaging, collaboration, marketplaces), when you need tight integration with presence and read state, or at volumes where per-message pricing hurts. Even then, the senders are the easy part. The decision engine, preferences model and tracing are where most of the effort, and most of the user-visible quality, live.

## 11. A checklist

1. Trigger notifications from committed events (outbox or change data capture), with an idempotency key.
2. Fan out in chunks, with separate priority lanes for OTPs and alerts, and fairness between tenants.
3. Make every send idempotent with a deterministic notification ID carried to the provider and the client.
4. Model preferences as "what" and "how" separately, sync them across devices, and log every suppression with a reason.
5. Use presence to avoid double notifications, and delay-then-cancel mobile push when users are active elsewhere.
6. Collapse, deduplicate, rate-limit per user, respect quiet hours, and expire stale notifications.
7. Keep payloads small and self-sufficient; render late, localise, and keep sensitive content off lock screens.
8. Maintain a token registry per user, app, platform and device; delete tokens on 410/UNREGISTERED and on logout.
9. Handle provider responses by class: don't retry 4xx, back off on 429/5xx, circuit-break per provider, monitor credentials.
10. Treat the in-app inbox as the source of truth; push is a hint.
11. Trace notifications end to end at 100% and give support a lookup tool.
12. Track opt-out rates by notification type, and treat a rise as a bug.

## Key takeaways

- A notification system is a pipeline: trigger, fan-out, decide, render and route, send, feedback. Each stage should be asynchronous and idempotent.
- APNs is HTTP/2 with a 4 KB payload limit, priorities 10/5/1, 64-byte collapse IDs, best-effort ordering and only one stored notification per app while a device is offline. A 410 `Unregistered` means delete the token.
- FCM's legacy APIs were deprecated in June 2023 and shutdown began in July 2024; HTTP v1 uses short-lived OAuth tokens and per-platform blocks. Web Push is standardised (RFC 8030, 8291, 8292) with encrypted payloads and TTL, Urgency and Topic headers.
- The token registry needs per-device records, rotation handling, logout cleanup and pruning.
- Fan-out needs chunking, priority lanes and tenant fairness; the decision engine needs preferences, presence, dedupe, rate limits, quiet hours, digests and expiry, and should log why it suppressed something.
- Slack's experience: notification issues were a top-three support driver; separating "what" from "how" in preferences and tracing every notification end to end (100% sampling, 30% faster triage) made the biggest difference.
- Push is a hint; the in-app inbox is the record.

## Discussion questions

1. Pick one notification type in your product. Trace it through the stages above: where is it triggered, how is fan-out done, what can suppress it, and how would you find out why a specific user didn't get one yesterday?
2. How does your system decide whether to push to a phone when the user is active on another device? What would a "delay and cancel if read" mechanism need from your infrastructure?
3. What happens to your device tokens when a user logs out on a shared device, uninstalls the app, or restores their phone from a backup? Are any of those cases a privacy risk today?
4. If APNs started returning 5xx errors for 20 minutes, what would your system do? Would FCM, email and OTP SMS be affected, and would any notifications be sent twice or delivered uselessly late?
5. Which notification type in your product has the highest opt-out or dismissal rate? Is the fix fewer sends, better batching, better content, or a finer-grained preference?

## Sources

- Apple Developer Documentation, "Sending notification requests to APNs" (HTTP/2, headers, priorities, collapse ID, payload limits, storage and best-effort delivery, connection best practices) and related pages on token-based connections and handling responses. https://developer.apple.com/documentation/usernotifications/sending-notification-requests-to-apns
- Firebase documentation, "Migrate from legacy FCM APIs to HTTP v1" (deprecation and shutdown dates, OAuth tokens, message format) and FCM concept pages on message types, priority, TTL and collapsible messages. https://firebase.google.com/docs/cloud-messaging/migrate-v1
- RFC 8030 (Generic Event Delivery Using HTTP Push), RFC 8291 (Message Encryption for Web Push), RFC 8292 (VAPID). https://www.rfc-editor.org/rfc/rfc8030
- web.dev, "The Web Push Protocol". https://web.dev/articles/push-notifications-web-push-protocol
- Suman Karumuri and George Luong, "Tracing Notifications", Slack Engineering, April 2023. https://slack.engineering/tracing-notifications/
- Frances Coronel and Shilpa Kannan, "How Slack Rebuilt Notifications", Slack Engineering, March 2026. https://slack.engineering/how-slack-rebuilt-notifications/
- Discord Engineering, "Building delightful notifications using ML", and Slack's published notification decision flowchart (as discussed in community write-ups).
- Google and Yahoo bulk sender requirements (2024); carrier 10DLC registration guidance.
- Earlier readings on this site: webhooks, job queues, rate limiting, resilience patterns, multi-tenant SaaS, real-time and WebSockets, observability and tracing.

*Verification note: APNs transport, headers, priority values, collapse-ID limit, payload sizes, storage and best-effort behaviour and connection guidance; the FCM deprecation and shutdown dates and HTTP v1 auth model; and the Slack tracing and preferences-rebuild details and figures were checked against the cited pages today. The APNs JWT refresh cadence and response codes, FCM error codes and message-type behaviour, Web Push header semantics and Safari support, the email and SMS requirements, and the build-or-buy landscape are from memory and the cited docs rather than re-checked today. The pipeline model, decision-engine practices and checklist are my synthesis.*
