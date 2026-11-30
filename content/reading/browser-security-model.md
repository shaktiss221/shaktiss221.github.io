---
title: "The browser security model: same-origin policy, CORS, CSRF, XSS and CSP"
date: 2026-11-30
summary: How browsers decide what one website may do to another, and how backend engineers should defend their apps. Covers origins vs sites, the same-origin policy and what it does and doesn't block, CORS (simple vs preflighted requests, credentials, common misconfigurations), CSRF and why SameSite cookies changed the picture in 2020, cookie attributes and prefixes, XSS in its reflected, stored and DOM forms, output encoding and sanitization, Content Security Policy and why allowlist policies mostly failed, strict nonce-based CSP, Trusted Types, Fetch Metadata and cross-origin isolation headers, clickjacking, and a checklist for an API backend.
tags: security, APIs
daily: true
---

Every time you open a browser tab, you run code from strangers. A news site's ads, a forum's embedded widgets, a page you clicked from a search result: all of it executes in the same browser where you're logged in to your bank, your email and your company's admin console. What keeps a page on `evil.example` from reading your inbox or moving money out of your account is a set of rules built into browsers over 30 years: the same-origin policy, cookie rules, CORS, and newer opt-in headers such as Content Security Policy. Much of this is the browser's job, but nearly all of it depends on the server sending the right headers and building endpoints the right way. Backend engineers get it wrong in predictable ways: a CORS configuration that reflects any origin with credentials, a state-changing GET endpoint, a session cookie without `SameSite`, a CSP so permissive it does nothing. The OWASP Top 10 2025 still ranks injection, which includes cross-site scripting, fifth, and XSS alone accounts for more than 30,000 CVEs. This piece explains how the model works, which attack each mechanism stops (and which it doesn't), and what a backend should send.

## 1. Origins and sites

Two definitions sit underneath everything else.

An **origin** is the triple **(scheme, host, port)**. `https://app.example.com` and `https://app.example.com:443/settings` are the same origin (443 is the default port for https). These are all *different* origins from it:

- `http://app.example.com` (different scheme)
- `https://api.example.com` (different host)
- `https://app.example.com:8443` (different port)

A **site** is coarser: the scheme plus the **registrable domain**, also called eTLD+1 ("effective top-level domain plus one label"). The effective TLD comes from the Public Suffix List, which records suffixes under which anyone can register names: `com`, `co.uk`, and also hosting suffixes like `github.io`. So `app.example.com` and `api.example.com` are **same-site but cross-origin**; `alice.github.io` and `bob.github.io` are **cross-site**, because `github.io` is a public suffix. Browsers now use "schemeful" same-site, so `http://example.com` and `https://example.com` count as different sites.

Why two notions? **Origins** decide what JavaScript can read and access. **Sites** decide when cookies are attached under `SameSite` rules. A common mistake is to assume that because two hosts belong to your company they trust each other in every way. To the browser, a subdomain is a different origin, but it is the same site, so a compromised or user-controlled subdomain (`user-content.example.com`) can still have its requests treated as same-site. That's one reason companies host user content on a separate registrable domain, such as `googleusercontent.com` or `githubusercontent.com`.

## 2. The same-origin policy: what it blocks and what it doesn't

The **same-origin policy (SOP)**, introduced by Netscape in the mid-1990s, is the browser's base rule: **a script from one origin can't read data from another origin.** A script on `evil.example` can't read the DOM of a `bank.example` iframe, can't read the response of a `fetch` to `bank.example`, and can't read `bank.example`'s cookies or `localStorage`.

The single most important point about the SOP is what it does **not** do: **it doesn't stop a page from *sending* requests to other origins.** The web was built on cross-origin embedding: `<img src>`, `<script src>`, `<link rel=stylesheet>`, `<iframe>`, and `<form action>` pointing anywhere. These all make requests, and historically the browser attached the target site's cookies to them. The SOP only stops the sending page from *reading* the response (with some leaks, such as an image's dimensions or whether a script loaded).

So, roughly:

| Action from `evil.example` | Allowed by default? |
|---|---|
| Submit a form to `bank.example` | Yes |
| Load an image or script from `bank.example` | Yes (embedding) |
| `fetch()` a simple request to `bank.example` | Request is sent; response is unreadable |
| Read `bank.example`'s response body | No (unless CORS allows) |
| Read `bank.example`'s DOM in an iframe | No |
| Read `bank.example`'s cookies | No |

Two of the classic web attacks fall straight out of this: **CSRF** exploits the fact that requests are *sent* with cookies, and **XSS** gets around the SOP by running the attacker's code *inside* the target origin, where the policy doesn't apply. CORS, meanwhile, is a controlled way to relax the SOP's reading restriction.

## 3. CORS: letting chosen origins read responses

**Cross-Origin Resource Sharing (CORS)** lets a server say, with response headers, "these other origins may read my responses." It's needed whenever a single-page app on `app.example.com` calls an API on `api.example.com`, since those are different origins.

### Simple requests

A request is "simple" if it uses `GET`, `HEAD` or `POST`, only sets a short list of safe headers, and (for `POST`) uses one of three content types that HTML forms can produce: `application/x-www-form-urlencoded`, `multipart/form-data` or `text/plain`. Simple requests are things a plain HTML form could already send before CORS existed, so the browser **sends them immediately**, with an `Origin` header. When the response comes back, the browser checks for `Access-Control-Allow-Origin`. If the header doesn't allow the calling origin, the script just can't read the response. **The server has still processed the request.**

### Preflighted requests

Anything else (a `PUT` or `DELETE`, a custom header such as `Authorization` or `X-Requested-With`, or `Content-Type: application/json`) triggers a **preflight**. Before sending the real request, the browser sends an `OPTIONS` request with `Access-Control-Request-Method` and `Access-Control-Request-Headers`, and the server must reply with matching `Access-Control-Allow-Methods` and `Access-Control-Allow-Headers`. Only if the preflight succeeds does the browser send the real request. `Access-Control-Max-Age` lets the browser cache the preflight result so it isn't repeated on every call.

This is why requiring `Content-Type: application/json` on state-changing endpoints is a useful (but not complete) defense: a cross-site HTML form can't produce that content type, and a cross-site `fetch` with it needs a preflight that your server won't approve.

### Credentials

By default, cross-origin `fetch` doesn't send cookies. With `credentials: 'include'`, it does, and the browser only exposes the response if the server replies with **`Access-Control-Allow-Credentials: true`** and an **exact origin** in `Access-Control-Allow-Origin`. The wildcard `*` isn't allowed with credentials, which is a deliberate safety catch.

### How CORS goes wrong

The common misconfigurations are all ways of defeating that safety catch:

- **Reflecting the `Origin` header** into `Access-Control-Allow-Origin` with credentials allowed. This lets *any* site read authenticated responses, which is equivalent to switching off the SOP for your API.
- **Loose matching**, such as checking that the origin *ends with* `example.com` (which matches `evilexample.com`) or *contains* it (matching `example.com.evil.net`).
- **Allowing `null`.** Sandboxed iframes and some redirects send `Origin: null`, and an attacker can produce that deliberately.
- **Trusting all subdomains**, which makes every subdomain takeover or XSS on any subdomain a way to read your API.
- Forgetting **`Vary: Origin`** when the allowed origin varies, so a CDN caches one origin's CORS headers and serves them to another.

The fix is an explicit allowlist of exact origins, compared as whole strings. And remember: **CORS controls reading, not sending.** It's not a defense against CSRF.

## 4. CSRF and SameSite cookies

**Cross-site request forgery (CSRF)** is the attack where a page on `evil.example` makes the victim's browser send a request to `bank.example`, and the browser helpfully attaches the bank's session cookie. If `POST /transfer` accepts the request on the strength of the cookie alone, the transfer happens. The attacker never sees the response and doesn't need to.

<!--diagram:cross-site-checks-1130-->

### Traditional defenses

- **Synchronizer token pattern.** The server puts a random token in each form (or exposes it to the SPA) and checks that state-changing requests include it. A cross-site page can't read the token because of the SOP, so it can't include it.
- **Double-submit cookie.** The token is in both a cookie and a request header or field, and the server checks that they match. It's stateless, but it's weaker if an attacker can write cookies for your domain (for example from a vulnerable subdomain). The signed variant ties the token to the session to close that gap.
- **Checking `Origin`** (or, failing that, `Referer`) on state-changing requests against an allowlist.
- **Never changing state on GET.** `GET` requests are sent by `<img>` tags, link prefetchers and crawlers; they must be safe.

### SameSite

The `SameSite` cookie attribute moved the main defense into the browser. It tells the browser when to attach a cookie to a **cross-site** request:

- **`Strict`:** never on cross-site requests, including following a link from another site. That's very safe, but users arriving from an email link appear logged out.
- **`Lax`:** on cross-site requests only for **top-level navigations with safe methods** (clicking a link, a `GET` that changes the address bar). Not on cross-site `POST`, `fetch`, iframes or images.
- **`None`:** always sent, as before. Browsers require `Secure` with it.

In February 2020, with Chrome 80, Google began treating cookies **without a `SameSite` attribute as `Lax`** by default, rolling it out gradually to users over the following months, and made cookies marked `SameSite=None` usable cross-site only if they are also `Secure`. To avoid breaking single sign-on flows that relied on cross-site POSTs, Chrome added a temporary "Lax+POST" exception: a cookie **at most two minutes old** without an explicit SameSite attribute is still sent on a top-level cross-site POST. The Chromium FAQ describes it as temporary and recommends setting `SameSite=None; Secure` explicitly where needed.

Lax-by-default removed a huge class of CSRF bugs, but don't treat it as complete:

- **Same-site isn't same-origin.** A request from `evil.user-content.example.com` to `app.example.com` is same-site, so SameSite doesn't stop it.
- **State-changing GETs** are still exposed to top-level navigation under `Lax`.
- **Browser behavior differs** in details, and cookies explicitly set to `None` (common for embedded widgets and SSO) get no protection.
- The Lax+POST window still applies to new cookies without an explicit attribute.

The current OWASP guidance is to set `SameSite` explicitly and still use a token-based or `Origin`-checking defense for state-changing requests.

### Cookie attributes worth setting

For a session cookie, the defaults to aim for are:

```text
Set-Cookie: __Host-session=...; Path=/; Secure; HttpOnly; SameSite=Lax
```

- **`Secure`:** only sent over HTTPS.
- **`HttpOnly`:** not readable from JavaScript, so an XSS bug can't simply steal it. (It can still make requests that carry it, so HttpOnly limits damage rather than preventing it.)
- **`SameSite=Lax`** or `Strict`.
- **The `__Host-` prefix:** the browser only accepts the cookie if it has `Secure`, `Path=/` and *no* `Domain` attribute. That pins it to exactly one host, so a sibling subdomain can't overwrite it. (`__Secure-` is the weaker prefix that only requires `Secure`.)

### Fetch Metadata

Modern browsers also send **`Sec-Fetch-*` request headers** that describe the context of each request: `Sec-Fetch-Site` (`same-origin`, `same-site`, `cross-site` or `none`), `Sec-Fetch-Mode` (`navigate`, `cors`, `no-cors`…) and `Sec-Fetch-Dest` (`document`, `image`, `script`…). Pages can't forge these. A server can use them for a **resource isolation policy**: reject cross-site requests to anything except top-level navigations and endpoints that are meant to be public. This blocks CSRF and several cross-site leak attacks with a few lines of middleware, and is a good complement to tokens.

## 5. XSS: running code inside your origin

**Cross-site scripting (XSS)** happens when an attacker gets their JavaScript to run in your origin. Once it runs there, the SOP no longer protects you, because the script *is* your origin. It can read the page, make authenticated requests, read CSRF tokens and capture keystrokes. That's why XSS is so serious, and why it remains one of the most common web vulnerabilities: OWASP's 2025 data counts more than 30,000 CVEs for XSS, compared with more than 14,000 for SQL injection.

The three classic forms:

- **Reflected XSS:** input from the request is echoed into the response without encoding, for example `?q=<script>...</script>` rendered as "Results for: ...". The attacker sends the victim a crafted link.
- **Stored XSS:** malicious input is saved (a comment, a profile name, a support ticket) and rendered to other users later, often including administrators.
- **DOM-based XSS:** the server isn't involved. Client-side JavaScript takes attacker-influenced data (the URL fragment, `postMessage` data, a value from an API) and passes it to a dangerous **sink** such as `innerHTML`, `document.write`, `eval`, `setTimeout` with a string, or a `javascript:` URL in `href`.

### The primary defenses

1. **Context-aware output encoding.** The same data needs different escaping depending on where it goes: HTML body, an HTML attribute, a JavaScript string, a URL, CSS. Modern template engines and frameworks (React, Angular, Vue, Jinja2 with autoescape, Go's `html/template`) escape by default for the HTML context. Most real XSS bugs today come from the **escape hatches**: `dangerouslySetInnerHTML`, `v-html`, `| safe`, `bypassSecurityTrustHtml`, or building HTML strings by hand.
2. **Sanitize when you must accept HTML.** For rich text, use a well-maintained sanitizer such as DOMPurify with an allowlist of tags and attributes. Never write your own regex-based sanitizer.
3. **Validate URLs.** Encoding doesn't protect `href="javascript:alert(1)"`. Allow only `http:` and `https:` (and maybe `mailto:`) schemes for user-supplied links.
4. **Treat API responses as data.** Serve JSON with `Content-Type: application/json` and `X-Content-Type-Options: nosniff`, so a browser won't interpret it as HTML.

These prevent XSS. The next two sections are about limiting the damage when prevention fails somewhere.

## 6. Content Security Policy

**Content Security Policy (CSP)** is a response header that tells the browser which sources of content the page is allowed to use, most importantly which scripts may run. Even if an attacker injects `<script>` into the page, a good CSP stops it from executing.

### Why allowlist CSPs mostly failed

The original style of CSP listed trusted domains:

```text
Content-Security-Policy: script-src 'self' https://cdn.example.net https://www.googleapis.com
```

In 2016, Google researchers analysed CSP deployments found while crawling over a billion domains and concluded that **95% of deployed policies were ineffective against XSS**. Of the 15 domains most commonly allowlisted for scripts, 14 hosted content that could be used to bypass the policy, such as JSONP endpoints that echo a callback name, or old versions of AngularJS that evaluate template expressions. If the attacker can make an allowlisted domain serve their code, the allowlist doesn't help. Many policies also included `'unsafe-inline'`, which allows any inline script and defeats the main purpose.

### Strict CSP

The recommended approach since then is a **strict CSP** based on nonces or hashes rather than domains. The nonce-based version, as given by web.dev:

```text
Content-Security-Policy:
  script-src 'nonce-{RANDOM}' 'strict-dynamic';
  object-src 'none';
  base-uri 'none';
```

- **`'nonce-{RANDOM}'`:** the server generates a fresh random value for every response (at least 128 bits, base64-encoded) and puts it on each legitimate `<script nonce="...">` tag. Injected scripts don't know the nonce, so they don't run. A nonce reused across responses, or cached in a CDN, is useless.
- **`'strict-dynamic'`:** scripts that a trusted (nonced) script loads at runtime are also trusted. This makes most third-party libraries and tag managers work without listing their domains.
- **`object-src 'none'`:** disables plugins like Flash, an old bypass route.
- **`base-uri 'none'`:** blocks injected `<base>` tags that would redirect relative script URLs.

For static or cached pages where you can't generate a nonce per response, the **hash-based** version lists `'sha256-...'` hashes of the allowed inline scripts instead.

Practical notes:

- **Inline event handlers** (`onclick="..."`) and `javascript:` URLs don't work under a strict CSP. Rewriting them to `addEventListener` is usually the main migration cost.
- Roll out with **`Content-Security-Policy-Report-Only`** first and collect violation reports (with `report-to`), then enforce.
- Other useful directives: `frame-ancestors` to control framing (see below), `form-action` to restrict where forms can submit, and `upgrade-insecure-requests`.
- CSP is **defense in depth**. It reduces the impact of an XSS bug; it doesn't make output encoding unnecessary.

### Trusted Types

A strict CSP stops injected `<script>` tags, but DOM XSS through sinks like `innerHTML` can still be a problem. **Trusted Types**, enabled with the CSP directive `require-trusted-types-for 'script'`, makes the browser reject plain strings passed to dangerous DOM sinks. Code must pass a typed object created by a named **policy** (for example one that runs DOMPurify). This shrinks the code you need to review from "every `innerHTML` anywhere" to "the few policy functions." Google has reported large reductions in DOM XSS in applications that adopted it. It's supported in Chromium-based browsers, with support in other browsers more recent, so it's usually enforced alongside other defenses.

## 7. Framing, isolation and other headers

A few more headers complete the picture:

- **Clickjacking** is when an attacker loads your page in an invisible iframe and tricks the user into clicking buttons on it. Prevent it with **CSP `frame-ancestors 'none'`** (or a list of allowed parents). The older `X-Frame-Options: DENY` does the same and is still worth sending for old browsers.
- **`Strict-Transport-Security`** (HSTS) makes the browser use HTTPS for your domain for a set period, preventing downgrade to HTTP and cookie theft on hostile networks. With `includeSubDomains` and `preload`, it covers every subdomain and is built into browsers.
- **`Referrer-Policy: strict-origin-when-cross-origin`** (now the default in major browsers) stops full URLs, which may include tokens or IDs, from leaking to other sites.
- **Cross-origin isolation.** After the 2018 Spectre attacks showed that a page could read memory in its own process using precise timers, browsers moved to process-per-site isolation and restricted powerful features. Three headers let a site opt in to stronger isolation:
  - **`Cross-Origin-Opener-Policy: same-origin`** (COOP) severs the link between your window and cross-origin windows that opened it or that it opened.
  - **`Cross-Origin-Embedder-Policy: require-corp`** (COEP) makes your page load only cross-origin resources that explicitly allow it.
  - **`Cross-Origin-Resource-Policy`** (CORP) is set on a resource to say which origins or sites may embed it.
  With COOP and COEP together, a page becomes "cross-origin isolated" and gets access to features such as `SharedArrayBuffer`. CORP is useful on its own for APIs and private resources: `Cross-Origin-Resource-Policy: same-site` stops other sites from even embedding the response.
- **`X-Content-Type-Options: nosniff`** stops browsers from guessing content types, so a user-uploaded file served as `text/plain` won't be run as HTML or script.

## 8. Tokens in the browser: cookies or localStorage?

A recurring argument is where a single-page app should keep its credentials. The trade-off follows directly from the sections above:

- **Tokens in `localStorage`** (sent in an `Authorization` header) are immune to CSRF, since the browser never attaches them automatically. But any XSS can read and exfiltrate them, and use them from the attacker's machine for as long as they're valid.
- **`HttpOnly` cookies** can't be read by script, so XSS can't steal them, but they're sent automatically, so you need CSRF defenses (SameSite plus tokens or Origin checks).

Most security guidance, including the IETF's draft on OAuth for browser-based apps, now favors keeping long-lived tokens out of JavaScript entirely. The **backend-for-frontend (BFF)** pattern does this: a server-side component holds the OAuth tokens and gives the browser only an `HttpOnly`, `SameSite`, `__Host-` session cookie. XSS is still serious under this pattern (the attacker can act as the user while the page is open), but it can't steal credentials that keep working afterwards.

## 9. A checklist for backend engineers

For an app or API that browsers call:

1. **Never change state on GET.** Use POST, PUT, PATCH or DELETE.
2. **Session cookies:** `__Host-` prefix, `Secure`, `HttpOnly`, explicit `SameSite=Lax` (or `Strict`). Avoid `SameSite=None` unless you really need cross-site use.
3. **CSRF:** a token or `Origin` check on state-changing requests, plus a Fetch Metadata policy rejecting unexpected cross-site requests. Require `application/json` on JSON endpoints.
4. **CORS:** an exact allowlist of origins; never reflect arbitrary origins with credentials; never allow `null`; send `Vary: Origin`; keep the allowed methods and headers minimal.
5. **XSS:** framework auto-escaping everywhere, review every escape hatch, sanitize rich text with a maintained library, validate URL schemes.
6. **CSP:** a strict nonce- or hash-based policy with `object-src 'none'` and `base-uri 'none'`, rolled out via report-only. Consider Trusted Types.
7. **Framing:** `frame-ancestors 'none'` unless you need to be embedded.
8. **Transport and sniffing:** HSTS, `X-Content-Type-Options: nosniff`, correct `Content-Type` on every response.
9. **Separate origins for untrusted content:** serve user uploads and user-generated HTML from a different registrable domain.
10. **Test it.** Automated scanners catch missing headers; code review and penetration testing catch logic flaws like reflected-origin CORS. Check headers in production, since proxies and CDNs sometimes strip or override them.

## Key takeaways

- An **origin** is (scheme, host, port); a **site** is scheme plus registrable domain (eTLD+1). Origins govern reading; sites govern cookies under SameSite.
- The **same-origin policy stops reading, not sending.** Cross-site forms, images and simple requests still reach your server.
- **CORS** relaxes the reading restriction for chosen origins. Non-simple requests are **preflighted**; credentials require an **exact origin**, never `*`. Reflecting arbitrary origins with credentials disables the SOP for your API. **CORS is not a CSRF defense.**
- **CSRF** abuses automatically attached cookies. Since **Chrome 80 (February 2020)**, cookies without SameSite default to **Lax**, and `SameSite=None` requires `Secure`; a temporary **two-minute Lax+POST** exception exists. Still use tokens or `Origin`/Fetch Metadata checks, since same-site isn't same-origin.
- Session cookies should be **`__Host-`, `Secure`, `HttpOnly`, `SameSite`**.
- **XSS** runs attacker code inside your origin, bypassing everything else. OWASP 2025 ranks injection (including XSS) **#5**, with **30k+ XSS CVEs**. Rely on auto-escaping, audit escape hatches, sanitize HTML, validate URL schemes.
- Google found **95% of CSP deployments ineffective** in 2016. Use a **strict CSP** (nonce or hash + `'strict-dynamic'`, `object-src 'none'`, `base-uri 'none'`), and consider **Trusted Types** for DOM XSS.
- Add **`frame-ancestors`**, **HSTS**, **`nosniff`**, and consider **COOP/COEP/CORP** for isolation.
- Keep long-lived tokens **out of JavaScript**; the **BFF pattern** gives the browser only an HttpOnly session cookie.

## Discussion questions

1. Your API at `api.example.com` serves an SPA at `app.example.com` and uses cookie sessions. Write down the exact CORS, cookie and CSRF configuration you'd use, and explain why each piece is needed.
2. A teammate says "we have CORS configured, so we're safe from CSRF." What would you show them to explain the gap?
3. Your support tool renders customer-submitted HTML in tickets that admins read. List the layers of defense you'd put in place, from input to rendering.
4. Which parts of your current front end would break under a strict CSP? How would you plan the migration?
5. Should an SPA keep access tokens in `localStorage`, in memory, or not at all (BFF)? What attack does each choice make easier or harder?
6. You host user-uploaded files at `files.example.com`. What risks does that create for `app.example.com`, and what would you change?

## Sources

- OWASP Top 10 2025, [A05:2025 Injection](https://top10.owasp.org/2025/A05_2025-Injection/) (rank, CWE-79, XSS and SQL injection CVE counts)
- Chromium Blog, ["SameSite Cookie Changes in February 2020"](https://blog.chromium.org/2020/02/samesite-cookie-changes-in-february.html), and [SameSite FAQ](https://www.chromium.org/updates/same-site/faq) (Lax+POST two-minute mitigation)
- web.dev, ["Mitigate cross-site scripting (XSS) with a strict Content Security Policy"](https://web.dev/articles/strict-csp)
- Google Online Security Blog, ["Reshaping web defenses with strict Content Security Policy"](https://security.googleblog.com/2016/09/reshaping-web-defenses-with-strict.html), September 2016, and Weichselbaum, Spagnuolo, Lekies, Janc, "CSP Is Dead, Long Live CSP! On the Insecurity of Whitelists and the Future of Content Security Policy" (ACM CCS 2016)
- MDN Web Docs: Same-origin policy, CORS, Set-Cookie (SameSite, cookie prefixes), Content-Security-Policy, Trusted Types API, Fetch Metadata request headers, COOP/COEP/CORP
- Fetch Standard (WHATWG) and RFC 6454, "The Web Origin Concept"; RFC 6265bis draft (cookies, SameSite)
- OWASP Cheat Sheets: Cross-Site Request Forgery Prevention, Cross Site Scripting Prevention, DOM-based XSS Prevention, HTTP Security Response Headers
- web.dev, "Protect your resources from web attacks with Fetch Metadata" and "Making your website cross-origin isolated using COOP and COEP"
- IETF OAuth Working Group, "OAuth 2.0 for Browser-Based Applications" (draft), on the backend-for-frontend pattern
- PortSwigger Web Security Academy: CORS, CSRF and XSS topics

*Note on verification: the OWASP 2025 Injection rank and CVE counts, the Chrome 80 SameSite changes and Lax+POST window, the web.dev strict CSP policies and guidance, and the 2016 Google figures (over a billion domains crawled, 95% ineffective, 14 of 15 allowlisted domains bypassable) were read from the linked pages today. The definitions of origin and site, CORS simple and preflight rules, cookie prefixes, Fetch Metadata, COOP/COEP/CORP, Trusted Types adoption, HSTS and the BFF guidance come from standards and documentation as I know them and weren't re-fetched.*
