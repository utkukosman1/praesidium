# Standard: Logging & Monitoring

> **Purpose:** seeing what happened - enough to detect abuse, investigate incidents, and
> prove what did/didn't occur, without turning logs into a second copy of your sensitive
> data. Sized for one person who cannot watch dashboards.
> **Consult when:** adding/changing logging, choosing what to record, setting up alerts
> or error tracking, or deciding retention.
> **Last reviewed:** 2026-08-15

## Threat addressed

Two opposite failures. **Blindness:** attacks and breaches that nobody notices -
industry-wide, breaches routinely go undetected for months, and without logs an incident
can be neither detected, scoped, nor proven ("were users affected?" becomes
unanswerable, which legally/reputationally is the worst answer). **Leakage:** logs
themselves becoming the breach - passwords, tokens, and personal data copied into a
lower-security, widely-shared, long-retained store (error trackers, log SaaS, CI logs).

## Why it matters

For a solo founder, logging is the difference between "we had an incident, here's exactly
what was accessed, these 3 users are affected" and "we have no idea, assume everything".
The former is a bad week; the latter can end the product. And because you can't staff a
monitoring screen, the design goal is **few, high-signal alerts that find you** - not
dashboards.

## Requirements

### What to log (security events)

- **MUST** log these events, with timestamp (UTC, synced), the acting principal (user
  ID/session ID - see privacy below), source IP, action, target object ID, and outcome:
  - Authentication: login success/failure, logout, password change/reset request+use,
    MFA enable/disable/failure ([authentication](authentication.md))
  - Authorization denials (403s/404-for-authz) - the IDOR-probing signal
    ([authorization](authorization.md))
  - Privileged actions: anything admin, role/permission changes, data exports, deletes
  - Security-relevant failures: signature-invalid webhooks, schema-validation rejections
    (sampled if noisy), rate-limit trips, SSRF-blocked fetches
  - Money/quota events: payment changes, unusual consumption (LLM tokens!)
  - AI agent tool invocations and authorization denials ([ai-llm-security](ai-llm-security.md))
- **MUST** use structured logging (JSON) with a stable event name per event type -
  greppable during an incident beats prose.
- **SHOULD** include a request/correlation ID propagated across services and returned in
  error responses ([api-web-security](api-web-security.md)), so a user report can be
  joined to server logs.

### What never goes in logs

- **MUST NOT** log: passwords (including failed attempts' values), session
  tokens/cookies, API keys, full JWTs, password-reset/verification token values,
  encryption keys, full card/bank numbers, or security answers.
- **MUST NOT** log full request bodies/headers by default (they contain all of the
  above); log allowlisted fields instead.
- **SHOULD** minimize personal data: log user IDs not emails where possible; truncate
  IPs if not needed for abuse response; prompt/response content of LLM calls is
  *confidential*-class data - log metadata (model, token counts, tool calls) by default,
  content only with a deliberate, recorded decision
  ([privacy-data-protection](privacy-data-protection.md)).
- **MUST** configure error trackers (Sentry-class) to scrub: enable server-side data
  scrubbing, add your secret env var names to the scrub list, disable capturing request
  bodies unless allowlisted.

### Protecting the logs

- **MUST** treat the log store as *confidential*-class: access-controlled, TLS in
  transit, not world-readable files on a VM.
- **MUST** keep logs out of reach of the app's own runtime compromise where feasible -
  ship them off-host/to a managed service; an attacker who owns the box edits local logs
  (this is the anti-repudiation property).
- **MUST** treat user-supplied strings in logs as untrusted data: structured logging
  handles injection (no newline-forged entries); anything that *renders* logs must encode
  ([api-web-security](api-web-security.md)).

### Retention

- **SHOULD** retain security-relevant logs ~90 days hot (enough to investigate the
  typical late-discovered incident), then delete - retention beyond need is pure
  liability ([privacy-data-protection](privacy-data-protection.md)). Debug/app logs can
  be much shorter (7–14 days).
- **MUST** document retention in the project's `SECURITY.md` if it deviates.

### Alerting (the part that finds you)

- **MUST** have these reach you actively (email/push, not a dashboard):
  - Error-tracker new-issue alerts (crashes, 500 spikes)
  - Billing/cost anomalies on every metered service
    ([cloud-infrastructure](cloud-infrastructure.md)) - often the first sign of abuse
  - Provider security emails (GitHub secret-scanning, Dependabot criticals, cloud
    security notifications) - **these MUST NOT go to a folder you don't read**
  - Uptime check on the public app (any free pinger)
- **SHOULD** add, once traffic makes them meaningful: auth-failure spikes, authz-denial
  spikes per account, impossible-travel-ish admin logins, LLM spend per user/tenant
  outliers.
- **MUST** keep alert volume near zero-false-positives - every ignored alert trains you
  to ignore the real one. Tune or delete noisy alerts; an alert you don't act on is not
  a control.

## Implementation guidance

- **TypeScript/Node:** `pino` (JSON, redaction built in: `redact: ['req.headers.authorization',
  'password', '*.token']`); platform log drains to a managed store (Axiom/Betterstack/
  CloudWatch); Sentry with `sendDefaultPii: false` + scrubbing config.
- **Python:** `structlog` (JSON renderer, processors for redaction); same drain/Sentry
  guidance; Django: log auth signals (`user_logged_in`/`user_login_failed` receivers).
- Redaction belongs in the logger config (one place), not in each call site's judgment.
- One tiny audit-log table for privileged/irreversible actions (who, what, when, target)
  in the app DB is worth having *in addition to* text logs - it survives log rotation
  and answers user-facing questions ("who deleted this?").

## Common mistakes

- `console.log(req.body)` debugging left in - the most common way credentials reach logs.
- Sentry capturing full request data by default, quietly storing every password from
  every failed login form.
- Logging login failures without the *count/pattern* view that makes stuffing visible.
- Alerts configured to an email address that filters to a skipped folder.
- Logs only on the VM's disk: rotated away after 7 days and attacker-editable -
  discovered during the incident, which is too late.
- Recording LLM prompts wholesale "for debugging" - you've built a shadow database of
  user content nobody classified.
- 100% ingestion of noisy validation errors drowning the security events.

## Testing & verification

- Redaction test: log a fake `password`/`authorization` field in dev; confirm the
  redacted output. Add a canary string to prod once ("CANARY_abc123" in a test login) and
  search the log store: the token value must be absent, the event present.
- Trip each alert once deliberately (bad logins in a loop, $1 billing threshold, forced
  exception) - an untested alert doesn't exist.
- During [security review](../checklists/security-review.md): pick a recent user session
  and reconstruct it from logs; if you can't answer "what did this user do?", coverage
  is insufficient for incident response.
- Verify error tracker's stored events contain no request bodies/PII beyond intent.

## Trade-offs

- **Observability vs privacy:** every field logged is data you must protect and disclose
  in a breach. Default to IDs + metadata; escalate detail only where investigations
  demonstrated need.
- **Managed log SaaS vs platform-native:** SaaS = better search + another data processor
  holding your data (list it in [privacy-data-protection](privacy-data-protection.md)
  processor inventory); platform-native is usually enough at solo scale.
- **Alert sensitivity:** missed-detection vs alert fatigue - for one person, fatigue is
  the certain failure mode; bias to fewer, higher-confidence alerts.

## When this is / isn't necessary

- Error tracking, provider security emails reaching you, billing alerts, uptime ping:
  **every deployed product**, pre-launch - this is ~an hour of setup.
- Security event logging: from the moment real users exist.
- Spike/anomaly alerting, audit tables: once there's meaningful traffic/privileged
  surface; premature tuning is wasted.
- SIEM-class tooling: not at solo scale ([security-architecture](../methodology/security-architecture.md)).

## Sources

- OWASP Logging Cheat Sheet & Top 10 A09 (Security Logging and Monitoring Failures) - https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html
- OWASP Application Logging Vocabulary Cheat Sheet - https://cheatsheetseries.owasp.org/cheatsheets/Logging_Vocabulary_Cheat_Sheet.html
- NIST SP 800-92 (Log Management) - https://csrc.nist.gov/pubs/sp/800/92/final
- Sentry data scrubbing docs - https://docs.sentry.io/security-legal-pii/scrubbing/
