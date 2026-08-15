# 02 - Authentication from First Principles

> How a stateless protocol (HTTP) ends up knowing who you are - and every place that
> machinery can be attacked. The rules this module explains live in
> [standards/authentication.md](../standards/authentication.md).

## Password storage - why "hashing", and why special hashing

### What is it?

You never store passwords; you store a **one-way fingerprint** (hash) and, at login,
fingerprint the submitted password and compare. A *cryptographic hash* is a function
that's easy forward, infeasible backward, and where any input change scrambles the
output completely.

But general-purpose hashes (SHA-256) are deliberately *fast* - billions per second on a
GPU. Password hashing needs the opposite, so we use **deliberately slow, memory-hungry**
functions (argon2id, bcrypt) plus a **salt** - a random per-user value mixed in so
identical passwords hash differently and precomputed tables ("rainbow tables") are
useless. Modern libraries handle salts automatically.

### Why does it matter? / What can go wrong?

Databases leak - via injection, backups, leaked credentials
([database-exposure playbook](../incident-response/playbooks/database-exposure.md)).
Hashing is the control that makes a leaked user table *not* equal every user's password.
It fails when: the hash is fast (SHA-256(password): a GPU rig tests billions/sec and
recovers most real-world passwords in hours), unsalted (one crack cracks every reuse),
or reversible (encrypted or - the historic classic - plaintext). Users reuse passwords
across sites, so your leak becomes their bank's problem: that's why this is an ethical
duty, not just self-protection.

### How do we verify / what if it fails?

Verify: your code calls argon2id/bcrypt via a maintained library and nothing else
touches password text (grep for the login flow; it should be ~3 lines around a library
call). If a leak happens anyway: slow hashes buy time - force resets and notify per
[user-data-exposure](../incident-response/playbooks/user-data-exposure.md); with fast
or absent hashing, assume every password is known.

## Sessions - carrying identity across requests

### What is it?

HTTP forgets you between requests. A **session** fixes that: at login the server
generates a large random ID, stores "ID → user 42" server-side, and hands the ID to the
browser as a cookie. Every later request carries the cookie; the server looks it up.
The ID is a *bearer credential*: whoever presents it **is** you, no further questions.

### Why does it matter? / What can go wrong?

The session ID is a temporary password minted by your system - so everything that
matters about passwords (unguessable, unstealable, revocable) applies. Failure modes:

- **Guessable IDs** (sequential, timestamp-based, `Math.random()`): attacker computes
  someone else's session. Hence CSPRNG + 128 bits ([cryptography](../standards/cryptography.md)).
- **Theft in transit** → TLS everywhere; **theft by script** → the `HttpOnly` cookie
  flag makes the cookie invisible to JavaScript, so XSS ([module 5](05-web-vulnerabilities.md))
  can't just read it; `Secure` keeps it off plaintext HTTP; `SameSite` keeps other
  sites from riding it (CSRF, module 5).
- **Session fixation:** attacker sets a known session ID in your browser (pre-login),
  you log in, the ID is now authenticated - *their* copy of it too. Fix: issue a fresh
  ID at login. Non-obvious, historically everywhere.
- **Immortal sessions:** no expiry + no server-side invalidation = a stolen cookie
  works forever, and "log out everywhere" after a compromise is impossible. This is why
  logout must *delete server-side state*, not just the cookie.

### Verify / if it fails

Verify with the [authentication standard's test list](../standards/authentication.md):
cookie flags on the deployed site, logout-then-replay fails, password change kills other
sessions. If a session is stolen anyway, server-side sessions are your friend: revoke
centrally, and logs of "which session did what" scope the damage
([compromised-account playbook](../incident-response/playbooks/compromised-account.md)
- note infostealers steal cookies precisely because they bypass passwords *and* MFA).

## Tokens (JWT) - sessions without the lookup

### What is it?

A **JWT** moves the state into the credential: the server *signs* a JSON payload
("user 42, expires 15:00") and gives it to the client; any server holding the
verification key can check the signature and trust the claims - no database lookup.
Verification uses signatures ([module 4](04-cryptography-basics.md)); the payload is
merely base64-encoded - **readable by anyone**, so never put secrets in it.

### Why it matters / what can go wrong?

Statelessness is real (multi-service verification, mobile APIs) but the price is
**revocability**: no central record means no central kill switch - a stolen token works
until expiry no matter what you do. Hence short lifetimes + refresh tokens (which *are*
server-side revocable) in the [standard](../standards/authentication.md). Implementation
failure modes are infamous: accepting `alg: none` (unsigned tokens accepted as valid),
letting the *token* choose the verification algorithm (`alg` confusion - attacker signs
with the public key as an HMAC secret), or skipping `exp`/`aud` checks. All die to one
rule: verify with a fixed server-side allowlist via a maintained library.

**Choosing:** browser app, one backend → sessions (revocable, simpler, `HttpOnly`
protected). The standard makes JWT the justify-it option, not the default.

## MFA - what the second factor actually defends

### What is it?

Proof from two independent categories: know (password), have (phone/passkey/TOTP
secret), are (biometric). Independence is the point: the attack that steals one rarely
steals the other.

### Why it matters / what goes wrong / verify / fail

Credential stuffing - replaying passwords leaked from other sites - is the #1 account
takeover vector, fully automated, and **any** second factor defeats it. Weaknesses vary
by type: SMS falls to SIM swapping; TOTP and push fall to real-time phishing (fake
login page relays your code within seconds) and push-fatigue; **passkeys/security keys
resist phishing structurally** - the browser signs the site's real origin into the
response, so a fake site's challenge produces a useless answer. That ordering (passkey >
TOTP > SMS > nothing) is why the standards and the
[cloud-infrastructure](../standards/cloud-infrastructure.md) account rules rank them so.
If MFA is bypassed anyway (usually: session-cookie theft *after* login, or account
recovery paths that skip it), the response is session revocation + recovery-path audit
([compromised-account playbook](../incident-response/playbooks/compromised-account.md)).

## The flows around the front door

Login is rarely the weakest point - the *surrounding* flows are: password reset (a
back door that must be exactly as strong as the front - hence single-use hashed
expiring tokens), account enumeration (error messages that map your user base for
stuffing attacks), rate limiting (the thing that makes online guessing uneconomical),
and OAuth account linking (trusting an unverified email from a provider = takeover).
Each has precise rules in the [standard](../standards/authentication.md); the meta-lesson
is: **authentication is a system, and attackers attack the system's cheapest part.**
That's also the case for managed auth providers - you're buying someone whose full-time
job is every paragraph above.

## Further reading

- NIST SP 800-63B (the source of the "no composition rules, no forced rotation" positions) - https://pages.nist.gov/800-63-4/
- OWASP Session Management & Authentication Cheat Sheets - https://cheatsheetseries.owasp.org/
- PortSwigger Web Security Academy: Authentication labs (practice the attacks) - https://portswigger.net/web-security/authentication
