# Standard: Authentication & Sessions

> **Purpose:** how users prove who they are, and how that proof is carried across requests.
> **Consult when:** touching login, signup, logout, passwords, sessions, tokens, MFA,
> OAuth/social login, password reset, or "remember me".
> **Background:** [learning/02-authentication-basics.md](../learning/02-authentication-basics.md)
> **Last reviewed:** 2026-08-15

## Threat addressed

Account takeover: credential stuffing (reusing passwords leaked from other sites), brute
force, phishing, session hijacking/fixation, token theft and replay, password-reset abuse,
and account enumeration (learning which emails have accounts).

## Why it matters

Authentication is the front door to every asset behind it - a single account takeover can
equal a full data breach for that user, and an admin takeover equals a full compromise.
Broken authentication is a perennial OWASP Top 10 item, and credential stuffing is fully
automated: bots will test leaked credential lists against your login endpoint within days
of launch, regardless of how small you are.

## Requirements

### Choosing an approach

- **MUST** use a managed auth provider (Clerk, Auth0, Cognito, Supabase Auth, Firebase
  Auth) or a mature framework mechanism (Auth.js, Django auth, Rails Devise) rather than
  hand-rolling authentication. Hand-rolling requires a
  [decision record](../methodology/security-decision-records.md).
- **SHOULD** prefer passkeys and/or OAuth sign-in over passwords for new products - the
  best password handling is not storing passwords at all.

### Passwords (when you store them)

- **MUST** hash with **argon2id** (OWASP parameters: ≥19 MiB memory, ≥2 iterations,
  1 parallelism) or **bcrypt** (cost ≥10; note its 72-byte input limit). Never MD5, SHA-x,
  or PBKDF2-with-low-iterations; never encryption (hashing is one-way on purpose).
- **MUST** allow at least 8 characters minimum, permit up to at least 64, and **MUST NOT**
  impose composition rules ("1 uppercase, 1 symbol…") or periodic forced rotation - NIST
  800-63B explicitly retired both; they reduce real-world strength.
- **SHOULD** reject passwords found in breach corpora (e.g. the haveibeenpwned range API,
  which never sends the full hash off-box).
- **MUST NOT** use security questions or password hints.

### Sessions (default for browser apps)

- **MUST** use server-side sessions with an ID of ≥128 bits from a CSPRNG, stored in a
  cookie with `Secure`, `HttpOnly`, and `SameSite=Lax` (or `Strict`), and a `__Host-`
  name prefix where practical.
- **MUST** issue a fresh session ID at login (prevents fixation) and destroy the
  server-side session at logout - expiring the cookie alone is not logout.
- **MUST** invalidate other sessions on password change and **SHOULD** on password reset.
- **SHOULD** set an idle timeout and an absolute lifetime proportional to risk (a B2B
  dashboard can be days; anything touching money should be hours).

### Tokens / JWT (only when statelessness is actually needed)

- **MUST** justify choosing JWTs over sessions (mobile clients, service-to-service,
  provider requires them). Stateless tokens cannot be revoked without extra machinery -
  that is a cost, not a feature.
- **MUST** verify with a fixed algorithm allowlist configured server-side - never read the
  algorithm from the token header, never accept `none` - and validate `exp`, `iss`, `aud`.
- **MUST** keep access tokens short-lived (≤ 15–60 min) and pair them with rotating,
  server-side-revocable refresh tokens.
- **MUST NOT** store tokens in `localStorage`/`sessionStorage` for browser apps (readable
  by any XSS); use `HttpOnly` cookies.
- **MUST NOT** put secrets or sensitive PII in JWT claims - the payload is only encoded,
  not encrypted.

### MFA

- **MUST** protect admin/operator accounts (including your own hosting, DNS, email, and
  cloud accounts) with MFA - prefer passkeys or TOTP over SMS.
- **SHOULD** offer MFA to users once the product handles confidential data or money.

### Password reset

- **MUST** use single-use, expiring (≤ 1 hour) tokens from a CSPRNG, stored **hashed**
  server-side, delivered by email link; consume the token on use.
- **MUST** respond identically whether or not the email has an account ("if an account
  exists, we've sent a link").

### Enumeration & abuse resistance

- **MUST** rate-limit login, signup, reset, and MFA endpoints (per-account and per-IP)
  and **SHOULD** add escalating delays or temporary lockout on repeated failures.
- **SHOULD** keep login/reset error messages uniform ("invalid credentials", not "no such
  user"). Signup inherently reveals existence; mitigate with rate limits there.

### OAuth / social login

- **MUST** use the authorization-code flow with PKCE, validate `state`, and use a
  maintained library - never implement the protocol by hand.
- **MUST** treat the email from an identity provider as verified only if the provider
  asserts it; otherwise verify it yourself before linking accounts (account-linking bugs
  are a classic takeover vector).

## Implementation guidance

- **TypeScript/Node:** Auth.js (NextAuth) or Lucia patterns for sessions; `argon2` (npm)
  for hashing; `jose` for JWT (never `jsonwebtoken` with `decode()` where `verify()` is
  meant); `crypto.randomBytes(32)` for tokens; `crypto.timingSafeEqual` for comparisons.
- **Python:** Django's auth (switch hasher to Argon2) or FastAPI with `argon2-cffi`
  directly; `joserfc` or `PyJWT` (pass an explicit `algorithms=[...]` list); `secrets`
  module for tokens; `secrets.compare_digest` for comparisons.
- Compare any secret token (session IDs from DB lookups are fine; raw token comparisons
  are not) in constant time.
- Log auth events per [logging-monitoring](logging-monitoring.md): login success/failure,
  password change, MFA change, reset requests - never the credentials themselves.

## Common mistakes

- Rolling your own login "because it's just a POST and a bcrypt call" - the bugs live in
  reset flows, session lifecycles, enumeration, and linking, not the happy path.
- JWTs in `localStorage`, or 30-day access tokens with no revocation list.
- Not regenerating the session at login; not destroying it server-side at logout.
- Password reset tokens that are reusable, unhashed in the DB, or non-expiring.
- `==` string comparison on tokens (timing side channel).
- Client-side-only redirects on 401 while the API happily serves data (see
  [authorization](authorization.md)).
- Locking accounts hard after N failures - turns credential stuffing into a
  denial-of-service against your users; prefer delays + CAPTCHA escalation.

## Testing & verification

- Negative tests: wrong password, valid password + wrong MFA, expired session, reused
  reset token, tampered JWT (bad signature, `alg:none`, wrong `aud`), logout then replay
  of the old session cookie.
- Check cookie flags in the browser dev tools on the deployed app, not just locally.
- Hit the login endpoint 50× fast and confirm rate limiting engages.
- Verify password change kills other active sessions.

## Trade-offs

- **Managed provider vs framework-native:** provider buys you MFA, breach-password
  checks, and anomaly detection for a per-user fee and some lock-in; framework-native is
  free and portable but you own every flow. Both are acceptable; hand-rolled is not.
- **Session length vs friction:** shorter sessions reduce hijack windows but log users
  out. Pick per product risk; record unusual choices.
- **Strict enumeration defenses vs UX:** uniform errors frustrate legitimate users who
  typo their email. Reasonable to relax on signup; don't relax on reset.

## When this is / isn't necessary

- Any product with user accounts: all of it applies.
- Internal tools behind your identity provider's SSO: delegate authn to the IdP; session
  and MFA requirements still apply to the IdP account itself.
- Static sites, no accounts: not applicable - but your *own* accounts (hosting, DNS,
  registrar) still need MFA and unique passwords.

## Sources

- NIST SP 800-63B (Digital Identity: Authentication & Lifecycle) - https://pages.nist.gov/800-63-4/
- OWASP ASVS V2 (Authentication), V3 (Session Management) - https://owasp.org/www-project-application-security-verification-standard/
- OWASP Cheat Sheets: Authentication, Password Storage, Session Management, Forgot Password - https://cheatsheetseries.owasp.org/
- RFC 9700 (Best Current Practice for OAuth 2.0 Security) - https://www.rfc-editor.org/rfc/rfc9700
- RFC 8725 (JSON Web Token Best Current Practices) - https://www.rfc-editor.org/rfc/rfc8725
