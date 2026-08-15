# Standard: API & Web Security

> **Purpose:** the request/response layer - validating what comes in, encoding what goes
> out, and hardening the HTTP surface (headers, CORS, rate limits, errors, webhooks).
> **Consult when:** adding/changing any endpoint, form, fetch of a user-supplied URL,
> CORS config, security headers, error handling, or webhook handler.
> **Background:** [learning/05-web-vulnerabilities.md](../learning/05-web-vulnerabilities.md)
> **Last reviewed:** 2026-08-15

## Threat addressed

Injection and abuse through the HTTP surface: cross-site scripting (XSS), cross-site
request forgery (CSRF), server-side request forgery (SSRF), request smuggling of bad data
into trusted contexts (mass assignment, type juggling), open redirects, cross-origin data
leaks via bad CORS, resource-exhaustion/cost abuse, and information leakage through
verbose errors. (SQL injection is covered in [database-security](database-security.md);
auth-specific endpoints in [authentication](authentication.md).)

## Why it matters

The HTTP surface is the part of your system every attacker can reach anonymously, at
scale, for free. Automated scanners probe every public endpoint within hours of DNS
appearing. These bug classes are also exactly where framework defaults *almost* save you
- and where one `dangerouslySetInnerHTML`, one `fetch(userUrl)`, or one `cors: '*'` with
credentials undoes it.

## Requirements

### Input validation

- **MUST** validate all external input **server-side** against an explicit schema: type,
  length, range, format, and allowed fields. Reject, don't repair. External input =
  bodies, query/path params, headers, cookies, upload metadata, webhook payloads,
  third-party API responses, and LLM output ([ai-llm-security](ai-llm-security.md)).
- **MUST** allowlist fields (unknown fields rejected or stripped) - this is the mass
  assignment defense shared with [authorization](authorization.md).
- **MUST** validate by *allowlist* semantics ("must match this") not blocklist ("must not
  contain `<script>`") - blocklists always lose.
- **MUST NOT** treat validation as the XSS/SQLi defense. Validation constrains shape;
  injection is defeated at the *output/sink* (encoding, parameterization). You need both.
- Client-side validation is UX only; duplicate nothing security-relevant there.

### Output encoding & XSS

- **MUST** let the framework encode by default (React/Vue/Jinja2/Django templates
  auto-escape). Every bypass - `dangerouslySetInnerHTML`, `v-html`, `| safe`,
  `mark_safe`, manual string-built HTML - is a review-flagged event requiring
  sanitization.
- **MUST** sanitize any user-supplied HTML/Markdown-rendered-to-HTML with **DOMPurify**
  (JS) / **`nh3`** (Python, the maintained successor to bleach) before rendering. Sanitize at render
  time, not storage time (store raw, encode/sanitize per output context).
- **MUST** never place untrusted data in dangerous contexts: inline `<script>`, inline
  event handlers, `javascript:` URLs, unquoted attributes, CSS `url()`.
- **SHOULD** deploy a Content-Security-Policy (see headers) as the XSS backstop.

### CSRF

- **MUST** protect state-changing browser-cookie-authenticated endpoints: framework CSRF
  middleware (Django/Rails) or same-site + token pattern. `SameSite=Lax` cookies (per
  [authentication](authentication.md)) cover most cases but **MUST NOT** be the only
  layer for high-impact actions - add the framework token or double-submit pattern.
- **MUST** ensure state changes never happen via GET.
- Pure token-in-header APIs (no cookie auth) are structurally immune - don't add CSRF
  machinery there.

### SSRF (server fetches a URL someone else influenced)

- **MUST** treat any server-side fetch of a user-influenced URL (webhooks out, link
  previews, imports, avatar-by-URL, RSS, **LLM tool that fetches URLs**) as SSRF surface.
- **MUST** defend by: allowlisting schemes (`https` only) and, where possible, allowlisted
  hosts; resolving DNS and rejecting private/link-local/metadata ranges (127.0.0.0/8,
  10/8, 172.16/12, 192.168/16, 169.254.169.254, ::1, fd00::/8); disabling/refusing
  redirects or re-validating after each hop.
- **SHOULD** make the fetch from a network position with nothing internal to reach
  (egress-isolated worker) - the structural fix; and enforce cloud metadata protections
  (IMDSv2 on AWS) per [cloud-infrastructure](cloud-infrastructure.md).

### CORS

- **MUST** allowlist exact origins; **MUST NOT** combine `Access-Control-Allow-Origin: *`
  (or origin-reflection) with `Allow-Credentials: true`.
- **MUST NOT** widen CORS to "fix" an integration error without identifying why the
  request is cross-origin at all ([AGENTS.md](../AGENTS.md) rule 7).
- Remember CORS protects *reading* responses; it is not an authn/authz or CSRF mechanism.

### Security headers (set once per app, verify deployed)

- **MUST:** `Strict-Transport-Security: max-age=31536000; includeSubDomains`;
  `X-Content-Type-Options: nosniff`; a `Referrer-Policy`
  (`strict-origin-when-cross-origin`); frame protection (`frame-ancestors 'none'` in CSP
  or `X-Frame-Options: DENY`) unless embedding is a feature.
- **SHOULD:** Content-Security-Policy - start `default-src 'self'` plus what the app
  needs; nonce-based `script-src` for server-rendered apps; even a loose CSP beats none.
  `Permissions-Policy` to switch off unused browser features.
- Helmet (Express) / built-in Next headers config / `django-csp` + `SecurityMiddleware`
  make this a 20-minute task.

### Rate limiting & resource abuse

- **MUST** rate-limit authentication endpoints (per [authentication](authentication.md))
  and anything that sends email/SMS or costs real money per call (LLM endpoints!).
- **SHOULD** apply a coarse global per-IP limit at the platform/proxy layer, request
  body-size limits (framework default or ~1MB unless uploads), and pagination caps
  (`limit` ≤ 100) on list endpoints.
- **SHOULD** set timeouts on all outbound requests your server makes.

### Errors & information leakage

- **MUST** return generic errors to clients in production (no stack traces, no ORM/SQL
  errors, no file paths, no dependency versions); log the detail server-side with a
  correlation ID ([logging-monitoring](logging-monitoring.md)).
- **MUST NOT** leak existence/validity differences where it matters (auth flows - see
  [authentication](authentication.md); object probing - see
  [authorization](authorization.md)).
- **SHOULD** disable framework debug modes in prod via config that fails safe (Django
  `DEBUG=False` default, no `app.debug=True` in prod path).

### Webhooks you receive

- **MUST** verify signatures with the provider's helper (timestamped HMAC - see
  [cryptography](cryptography.md)) before parsing the body; reject stale timestamps.
- **MUST** treat webhook payloads as untrusted input (full validation) even after
  signature verification - the sender being authentic doesn't make the data safe.
- **SHOULD** make handlers idempotent (providers redeliver).

### Redirects

- **MUST** allowlist redirect targets; never redirect to a raw `?next=` URL - validate
  it's a relative path or on your own host (open redirects feed phishing and OAuth token
  theft).

## Implementation guidance

- **TypeScript/Node:** `zod` schemas at every boundary (`schema.parse(body)`; use
  `.strict()` to reject unknown keys); DOMPurify for HTML; `helmet` for headers on
  Express; platform/`@upstash/ratelimit`-style limiter; validate outbound URLs with a
  small `assertPublicHttpUrl()` helper you write once and reuse.
- **Python:** `pydantic` models (`model_config = ConfigDict(extra='forbid')`); `nh3` for
  HTML sanitizing; Django `SecurityMiddleware` + `django-csp` / FastAPI behind a proxy
  that sets headers; `slowapi` or platform limits.
- Put validation at the edge (route handler/DTO), so everything past it deals in typed,
  known-shape data. One schema per endpoint, colocated with it.

## Common mistakes

- Validating on the client and trusting it on the server.
- Sanitizing at write time then later "fixing" rendering elsewhere with raw output.
- `dangerouslySetInnerHTML={{__html: user.bio}}` - the single most common real-world XSS
  in React apps.
- CSRF middleware disabled "because the API is stateless" while cookies still
  authenticate half the routes.
- SSRF via the feature nobody thought of: PDF renderers, image proxies, "import from
  URL", and LLM browsing tools.
- Origin-reflected CORS with credentials (`res.header('ACAO', req.headers.origin)`).
- Rate limiting keyed only on IP for authenticated abuse (key on account too), or only on
  account for anonymous abuse.
- Returning the caught exception message to the client.

## Testing & verification

- Schema tests: unknown extra field rejected; oversized/wrong-typed values rejected.
- XSS probe: store `<img src=x onerror=alert(1)>` in every user-writable text field and
  visit every place it renders (including admin views and emails!).
- CSRF: replay a state-changing request from a foreign origin page; assert failure.
- SSRF: point every URL-accepting feature at `http://169.254.169.254/` and an internal
  hostname; assert refusal *before* any request is made.
- Headers: check the deployed site with `curl -I` or securityheaders.com; verify on the
  real domain, not localhost.
- Error hygiene: force a 500 in prod-mode locally; response body must be generic.
- Webhooks: send an unsigned and a tampered payload; assert 4xx before any side effect.

## Trade-offs

- **Strict CSP vs velocity:** nonce-based CSP breaks casual inline scripts and some
  third-party embeds; adopting it early is cheap, retrofitting is painful. Loose CSP is
  an acceptable [SHOULD]-level start.
- **Reject-unknown-fields vs API evolution:** `strict` schemas can break old clients when
  you add fields client-side first; the safety is worth the versioning discipline.
- **Aggressive rate limits vs real users:** start coarse, alert on limit-hits
  ([logging-monitoring](logging-monitoring.md)), tighten from data.

## When this is / isn't necessary

- Any internet-facing HTTP service: validation, headers, error hygiene, and auth-endpoint
  rate limiting are the floor.
- CSRF: only where cookies authenticate browsers.
- SSRF defenses: only where the server fetches externally-influenced URLs - but audit for
  hidden cases (renderers, LLM tools) before concluding you have none.
- Full CSP with nonces: worth it for apps rendering user content; overkill for a static
  marketing page (basic headers still apply).

## Sources

- OWASP Top 10 (A03 Injection, A01, A05 Misconfig, A10 SSRF) - https://owasp.org/Top10/
- OWASP Cheat Sheets: Input Validation, XSS Prevention, CSRF Prevention, SSRF Prevention, HTTP Security Response Headers - https://cheatsheetseries.owasp.org/
- OWASP API Security Top 10 - https://owasp.org/API-Security/
- MDN: CSP, CORS, HSTS references - https://developer.mozilla.org/en-US/docs/Web/HTTP
- OWASP Application Security Verification Standard V5 (validation/encoding) - https://owasp.org/www-project-application-security-verification-standard/
