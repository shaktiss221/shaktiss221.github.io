---
title: "Storing passwords and stopping account takeover: hashing, NIST rules and credential stuffing"
date: 2026-12-07
summary: How to store and check passwords properly, and how to defend login endpoints against the attacks that actually happen. Covers why fast hashes fail, salts, slow and memory-hard functions (bcrypt, scrypt, PBKDF2, Argon2id) with OWASP's current parameters, peppers, the PHC string format and upgrading legacy hashes, NIST SP 800-63B-4's 2025 password rules (15-character minimum, no composition rules or forced rotation, blocklists), breached-password checks with k-anonymity, credential stuffing and password spraying, rate limiting and lockout design, enumeration-safe login and reset flows, session handling after password events, and a migration plan.
tags: security, APIs
daily: true
---

Passwords are the authentication method nearly every service still supports, even those that offer passkeys (covered in an earlier reading). They fail in two predictable ways. First, **databases leak**: through SQL injection, a misconfigured backup, a compromised admin, or a stolen laptop. When they do, the question is whether the attacker gets a list of passwords or a list of expensive puzzles. Second, **people reuse passwords**, so passwords leaked from one site are tried against every other site in automated **credential stuffing** attacks, which succeed without any vulnerability in your system at all. Getting passwords right means handling both: storing them so a leak is survivable, and defending the login endpoint so stolen credentials from elsewhere don't open your users' accounts. This piece covers the storage side using OWASP's current recommendations, the 2025 NIST guidance that overturned many familiar password rules, and the operational defenses against account takeover.

## 1. Why fast hashes are the wrong tool

Storing passwords in plain text is obviously wrong. Encrypting them is also wrong: anyone with the key (including an attacker who steals it along with the database) can decrypt all of them, and the server never needs the original password back, only to check whether a guess matches.

The right primitive is a **one-way function**: store `f(password)`, and at login compute `f(guess)` and compare. But the obvious choice, a cryptographic hash like SHA-256, is a bad one. General-purpose hashes are designed to be **fast**. A modern GPU can compute billions of SHA-256 hashes per second. Since most human-chosen passwords come from a relatively small space (dictionary words, names, keyboard patterns, common substitutions, previously leaked passwords), an attacker with a leaked table of fast hashes can recover most of them in hours.

Two properties fix this.

### Salt

A **salt** is a random value, unique per password, stored alongside the hash and mixed into it: `hash(salt + password)`. Salts defeat two attacks:

- **Precomputed tables** (rainbow tables) of hashes for common passwords are useless, because the attacker would need a table per salt.
- **Batch cracking:** without salts, one guess can be checked against every user at once, and users with the same password have the same hash. With salts, each guess must be computed separately for each user.

Salts don't need to be secret. NIST SP 800-63B-4 requires at least 32 bits; in practice libraries use 16 random bytes. Every modern password hashing library generates and stores the salt for you.

### Slowness, and memory

Salts stop shortcuts, but they don't make each guess expensive. For that you need a **deliberately slow** function with a tunable cost: one that takes, say, tens to a few hundred milliseconds on your server. A legitimate user logs in once; an attacker needs billions of guesses. Making each guess 100,000 times slower than SHA-256 turns hours of cracking into decades.

Pure CPU cost isn't enough against GPUs and custom hardware, which run thousands of computations in parallel. **Memory-hard** functions require a large amount of memory per guess, and memory is much harder and more expensive to parallelize than arithmetic. That's the main reason Argon2 and scrypt are preferred over older designs.

## 2. The algorithms, and OWASP's current parameters

The OWASP Password Storage Cheat Sheet is the most widely used reference. Its current recommendations, in order of preference:

**Argon2id**, the winner of the Password Hashing Competition (2015) and standardized in RFC 9106. It's memory-hard and resists both GPU attacks and side-channel attacks (the "id" variant combines Argon2i and Argon2d). OWASP's minimum configuration is **m = 19 MiB (19,456 KiB), t = 2 iterations, p = 1** degree of parallelism. It also lists equivalent trade-offs between memory and iterations, such as m = 47,104 KiB with t = 1, or m = 7,168 KiB with t = 5.

**scrypt**, if Argon2id isn't available: **N = 2^17 (128 MiB), r = 8, p = 1**, with equivalent lower-memory options.

**bcrypt**, for legacy systems: a **work factor of at least 10**. bcrypt (1999) is CPU-hard but uses only 4 KB of memory, so it's less resistant to specialized hardware than the memory-hard options, though it has held up well. It has an important limitation: most implementations only use the **first 72 bytes** of the password and ignore the rest. That's rarely a problem for typed passwords, but some applications "fix" it by pre-hashing the password with SHA-256 first, which introduces subtle bugs (raw hash output can contain null bytes that truncate the input in some implementations) and enables "password shucking" attacks if the inner hash also exists elsewhere. If you must pre-hash for bcrypt, OWASP recommends an HMAC with a pepper, base64-encoded.

**PBKDF2**, where FIPS-140 compliance requires an approved algorithm: **600,000 iterations of PBKDF2-HMAC-SHA256**, 220,000 for HMAC-SHA512, or 1,400,000 for HMAC-SHA1 (legacy only). PBKDF2 isn't memory-hard, so it needs many iterations to compensate, and GPUs are comparatively good at it.

Some practical notes:

- **Don't implement these yourself.** Use the standard library or a well-maintained package (`argon2-cffi` in Python, `golang.org/x/crypto/argon2`, libsodium's `crypto_pwhash`, Spring Security's `Argon2PasswordEncoder`, and so on).
- **Benchmark on your production hardware.** OWASP suggests aiming for hashing to take **less than one second** per login; many teams aim lower. Memory-hard functions also need memory: 19 MiB per concurrent login is fine for most services, but 1,000 simultaneous logins need 19 GiB, so login endpoints need concurrency limits.
- **Compare in constant time** (the libraries' `verify` functions do this) to avoid leaking information through timing.
- **Password hashing is a DoS vector.** Because each hash is deliberately expensive, an attacker can overload your login service with requests. Rate limiting (section 6) protects the CPU as well as the accounts.

<!--diagram:password-pipeline-1207-->

## 3. Peppers, encodings and upgrades

### Pepper

A **pepper** is a secret key shared across all passwords and stored **outside** the database: in a secrets manager or a hardware security module (HSM). It's typically applied as an HMAC, either before hashing (`argon2id(HMAC(pepper, password))`) or after (`HMAC(pepper, argon2id(password))`). If an attacker steals the database but not the pepper, the hashes can't be cracked offline at all. NIST SP 800-63B-4 recommends this kind of keyed hashing with a secret held separately, ideally in an HSM.

Peppers are defense in depth with an operational cost: you can't simply rotate a pre-hash pepper without either keeping old peppers around (with an identifier stored next to each hash) or forcing password resets for affected users. The post-hash form makes rotation easier, since you can re-HMAC the stored values without knowing the passwords.

### Store the parameters with the hash

Algorithms and costs change over time, so each stored value should record how it was made. The **PHC string format** does this:

```text
$argon2id$v=19$m=19456,t=2,p=1$c29tZXNhbHRzb21lc2FsdA$Q2l0eUhhc2hPdXRwdXRIZXJl...
```

The algorithm, version, parameters, salt and hash are all in one string. bcrypt has a similar format (`$2b$12$...`). Your verification code reads the parameters from the stored value, so you can raise the cost for new hashes without breaking old ones.

### Upgrading legacy hashes

Many systems still have MD5, SHA-1 or unsalted hashes from years ago. Options:

1. **Rehash on login.** When a user logs in successfully, you briefly have the plain password: verify it with the old scheme, then hash it with the new one and replace the stored value. This upgrades active users gradually but leaves inactive users on the weak scheme indefinitely.
2. **Wrap the old hash.** Immediately compute `argon2id(md5_hash)` for every stored value, so the database no longer contains weak hashes at all. At login, compute `argon2id(md5(password))` to verify, then replace it with a direct `argon2id(password)` hash. This protects everyone right away. (Be aware of password shucking: if the same unsalted MD5 values exist in another leak, an attacker can test them against the wrapped hashes directly.)
3. **Expire and reset.** After a deadline, invalidate the remaining old hashes and require a password reset by email.

The same rehash-on-login mechanism handles routine cost increases: check whether the stored parameters are below your current target, and rehash if so. Libraries often provide a `needs_rehash` function for exactly this.

## 4. NIST's 2025 rules: what to require from users

For years, corporate password policies required complex compositions ("at least one uppercase letter, one digit, one symbol") and periodic changes every 60 or 90 days. Research showed these rules made passwords *worse*: users chose predictable patterns (`Password1!`, then `Password2!` next quarter) and wrote them down. NIST's guidance moved away from them in 2017, and the final **SP 800-63B-4, published in July 2025**, made the position firm. Its key requirements for passwords chosen by users:

- **Minimum length: 15 characters** when the password is the only factor, and **8 characters** when it's used as part of multi-factor authentication.
- **Maximum length:** verifiers **should allow at least 64 characters**, so passphrases and password-manager output work.
- **All characters:** accept printable ASCII, spaces and Unicode, with each Unicode code point counting as one character. Normalize Unicode (NFC) before hashing so the same password typed on different devices produces the same bytes.
- **No composition rules:** verifiers "SHALL NOT" require mixtures of character types.
- **No periodic changes:** verifiers "SHALL NOT" require users to change passwords on a schedule. A change is required when there's evidence of compromise.
- **Blocklist:** check new passwords against a list of known-bad values, including passwords from breach corpora, dictionary words, and context-specific words such as the service name or the username. The whole password is compared, not substrings.
- **No hints accessible to unauthenticated users, and no knowledge-based security questions** ("mother's maiden name") when choosing passwords.
- **Allow paste and password managers**, and offer an option to show the password while typing.
- **Rate limit** failed attempts.
- **Store** passwords salted and hashed with a suitable password hashing scheme at as high a cost as practical, preferably with an additional keyed hash using a secret held separately.

If your sign-up form still requires a symbol and expires passwords every 90 days, it's out of step with current federal guidance, and very likely producing weaker passwords.

## 5. Breached-password checks with k-anonymity

The blocklist requirement raises a practical question: how do you check a new password against billions of leaked ones? The best-known source is Troy Hunt's **Pwned Passwords**, part of Have I Been Pwned, which serves **over 18 billion requests a month**.

It uses a **k-anonymity** range query so that you never send the password, or even its full hash, to the service:

1. Compute the SHA-1 hash of the candidate password (SHA-1 is fine here: it's used as a lookup key, not for storage).
2. Send only the **first 5 hex characters** to `https://api.pwnedpasswords.com/range/{prefix}`.
3. The service returns all hash **suffixes** that share that prefix, with how often each appeared in breaches. There are 16^5 = 1,048,576 possible prefixes, so each response contains several hundred suffixes (Troy Hunt's example prefix returned 788).
4. Check locally whether your full hash's suffix is in the list.

The service learns only that you checked one of hundreds of possible hashes. An optional padding feature adds fake entries so that response sizes don't leak information either. You can also download the full dataset and run checks entirely offline. Cloudflare, 1Password, Firefox and many identity providers use this approach.

Check passwords at registration and on password changes. Some services also check at login (you have the plain password at that moment) and prompt users whose existing password has since appeared in a breach to change it.

## 6. Defending the login endpoint

Strong hashing protects you when your database leaks. It does nothing when attackers already have the right password from someone else's leak. The main online attacks:

- **Credential stuffing:** trying username/password pairs from other breaches, at scale, using botnets and residential proxies to spread requests across many IP addresses. Success rates per attempt are low, but with millions of attempts, thousands of accounts can be taken over.
- **Password spraying:** trying a few very common passwords (`Winter2025!`) against many accounts, staying under per-account lockout thresholds.
- **Brute force** against a single account: less common now, and the easiest to stop.

Defenses work in layers:

1. **Multi-factor authentication and passkeys.** The most effective defense against stuffing, because a correct password alone isn't enough. Encourage or require MFA, especially for high-value accounts, and prefer phishing-resistant methods (passkeys, security keys) over SMS codes.
2. **Rate limiting on several keys at once:** per account, per IP address, per IP range or network (ASN), and globally. Per-IP limits alone fail against distributed botnets; per-account limits alone fail against spraying. (The rate limiting reading covers the algorithms.)
3. **Lockout design.** Hard lockouts after N failures let attackers lock out real users on purpose. Prefer **progressive delays** or step-up challenges (CAPTCHA, email confirmation) after failures, and consider counting failures per account-and-device pair so a known device isn't locked out by attacks elsewhere. NIST requires limiting consecutive failed attempts per account.
4. **Bot and anomaly detection:** device fingerprints, impossible travel, many accounts tried from one device, unusual user agents, and a spike in failures for a login form that normally has a steady success rate. Commercial bot-management services specialize in this.
5. **Breached credential monitoring:** compare login attempts against known leaked credentials, and force a reset when a user's credentials appear in a new breach.
6. **Notifications:** tell users about new-device logins and password changes, so they can react quickly.

### Don't leak which accounts exist

Login, registration and password reset forms often reveal whether an email address has an account ("No account with that email" vs "Wrong password"). That gives attackers a free way to filter their lists. Use the same response for both cases ("Incorrect email or password"; "If an account exists, we've sent a reset link"), and make the timing similar too: if your code returns immediately for unknown users but runs a 100 ms hash for known ones, the difference is measurable. A common fix is to hash against a dummy value when the user doesn't exist. Registration is harder to hide, since you have to tell someone the address is taken; rate limiting it and sending a "someone tried to register with your email" notice instead of an on-screen error are options.

### Password reset is part of authentication

Reset flows are frequently the weakest link:

- Reset tokens must be **long and random** (at least 128 bits), **single use**, **short-lived** (minutes to an hour), and stored **hashed** like passwords, since a leaked table of valid reset tokens is as good as passwords.
- Build reset links from a **configured base URL**, never from the request's `Host` header, which an attacker can manipulate to send the token to their own domain.
- After a reset, **invalidate existing sessions and refresh tokens**, and notify the user.
- Don't let reset bypass MFA: if the account has MFA, the reset should still require the second factor or a recovery process.

### Sessions after password events

When a password changes, whether by the user or after a reset, revoke other sessions (or at least offer to), rotate the session identifier on login to prevent session fixation, and invalidate long-lived tokens issued under the old password.

## 7. A migration plan

For an existing system, a practical order of work:

1. **Inventory:** which algorithms and parameters are in the database today? How many users on each?
2. **Switch new hashes to Argon2id** (or bcrypt with cost ≥ 10 / PBKDF2 at OWASP's counts if constrained), storing parameters in PHC format.
3. **Wrap legacy hashes** immediately, then rehash on login.
4. **Update the policy:** 15-character minimum (8 with MFA), at least 64 allowed, no composition rules, no forced rotation, paste allowed.
5. **Add breached-password checks** at registration and change, using the k-anonymity API or an offline copy.
6. **Harden login and reset:** multi-key rate limits, progressive delays, enumeration-safe messages, hashed single-use reset tokens, session revocation on reset.
7. **Push MFA and passkeys**, starting with admins and high-value accounts.
8. **Monitor:** failure rates, lockouts, reset volumes and logins from new devices, with alerts on spikes.
9. **Plan for the leak:** a runbook for forcing resets, rotating peppers and notifying users, so the worst day isn't the first time you think about it.

## Key takeaways

- Never encrypt or fast-hash passwords. Use a **salted, slow, memory-hard** function, and use a library, not your own code.
- OWASP's current minimums: **Argon2id m = 19 MiB, t = 2, p = 1**; scrypt **N = 2^17, r = 8, p = 1**; bcrypt **cost ≥ 10** (72-byte limit); PBKDF2-HMAC-SHA256 **600,000** iterations.
- Store parameters with each hash (**PHC format**) and **rehash on login** to raise costs or migrate legacy hashes; wrap old MD5/SHA-1 hashes immediately.
- A **pepper** kept in a secrets manager or HSM makes a database-only leak uncrackable offline, at some operational cost.
- **NIST SP 800-63B-4 (July 2025):** minimum **15** characters (8 with MFA), allow at least **64**, **no composition rules**, **no forced rotation**, **blocklist** breached and context-specific passwords, allow paste and password managers.
- Check new passwords against breaches with **k-anonymity**: send only the first **5** hex characters of the SHA-1 hash. Pwned Passwords serves **18 billion+** requests a month.
- **Credential stuffing** and **password spraying** bypass good hashing. Defend with **MFA/passkeys**, **multi-key rate limits**, progressive delays, bot detection and breach monitoring.
- Make login, registration and reset **enumeration-safe**, and treat reset tokens like passwords: random, short-lived, single use, stored hashed, and followed by **session revocation**.

## Discussion questions

1. Which hashing algorithm and parameters does your main application use today, and how long does one login hash take on production hardware?
2. How would you migrate 50 million users from unsalted SHA-1 to Argon2id without forcing everyone to reset?
3. Your login endpoint sees a sudden 30x increase in failed logins spread across 40,000 IP addresses. Which defenses would trigger, and what would you do in the first hour?
4. Does your password reset flow reveal whether an account exists? How would you test it?
5. Would you add a pepper? Where would it live, and how would you rotate it?
6. Your security team wants to keep 90-day password expiry for compliance. How would you argue for NIST's current position, and what would you offer instead?

## Sources

- OWASP, [Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) (algorithms, parameters, peppers, legacy upgrades)
- NIST, [SP 800-63B-4: Authentication and Authenticator Management](https://csrc.nist.gov/pubs/sp/800/63/b/4/final), July 2025, and the [online authenticators section](https://pages.nist.gov/800-63-4/sp800-63b/authenticators)
- Troy Hunt, ["Understanding Have I Been Pwned's Use of SHA-1 and k-Anonymity"](https://www.troyhunt.com/understanding-have-i-been-pwneds-use-of-sha-1-and-k-anonymity/), 2022, ["Enhancing Pwned Passwords Privacy with Padding"](https://www.troyhunt.com/enhancing-pwned-passwords-privacy-with-padding/), and [Pwned Passwords](https://haveibeenpwned.com/Passwords)
- Cloudflare, ["Validating Leaked Passwords with k-Anonymity"](https://blog.cloudflare.com/validating-leaked-passwords-with-k-anonymity/), 2018
- RFC 9106, "Argon2 Memory-Hard Function for Password Hashing and Proof-of-Work Applications"; Password Hashing Competition (2013-2015)
- N. Provos and D. Mazières, "A Future-Adaptable Password Scheme" (bcrypt), USENIX 1999; C. Percival, "Stronger Key Derivation via Sequential Memory-Hard Functions" (scrypt), 2009
- PHC string format specification (password-hashing GitHub organization)
- OWASP Cheat Sheets: Authentication, Credential Stuffing Prevention, Forgot Password, Session Management
- L. Bauer, L. F. Cranor et al., research on password composition and expiration policies (Carnegie Mellon CyLab)

*Note on verification: OWASP's algorithm parameters, pepper and upgrade guidance; NIST SP 800-63B-4's publication date and password requirements (length, composition, rotation, blocklist, hints, paste, hashing); and the Pwned Passwords k-anonymity design and request volume were read from the linked pages today. NIST's exact rate-limiting thresholds weren't read in full, so the piece only says failed attempts must be limited. GPU hash rates, bcrypt history, Argon2's design, password shucking, reset-flow and enumeration guidance come from literature and practice as I know them and weren't re-fetched.*
