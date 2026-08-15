# Checklist: Pre-Launch

> The gate before real users arrive. Run once against the **deployed production**
> environment (localhost passes prove nothing here). Expect **~a day** including fixes.
> Precondition: a [security review](security-review.md) passed recently.
> Tags: **[MUST]** ship-blockers · **[SHOULD]** fix or schedule with a date · **[NICE]**.

## External surface (verify from outside, e.g. phone hotspot)

- [ ] **[MUST]** Port scan of all hosts/IPs: only 443 (+80 redirect) answers; DB, admin
      tools, dashboards unreachable ([cloud-infrastructure](../standards/cloud-infrastructure.md),
      [database-security](../standards/database-security.md)).
- [ ] **[MUST]** TLS valid on all domains incl. www/subdomains; HSTS present.
- [ ] **[MUST]** Security headers on the real domain (`curl -I` / securityheaders.com):
      HSTS, nosniff, frame protection, referrer policy; CSP at least loose
      ([api-web-security](../standards/api-web-security.md)).
- [ ] **[MUST]** Prod error pages generic - force a 404/500; no stack traces, no debug
      mode ([api-web-security](../standards/api-web-security.md)).
- [ ] **[MUST]** No secrets in client bundle: grep deployed JS/source maps for `sk_live`,
      `AKIA`, `AIza`, DB strings ([secrets-management](../standards/secrets-management.md)).
- [ ] **[SHOULD]** ZAP baseline scan against production URL; findings triaged
      ([security-testing](../standards/security-testing.md)).
- [ ] **[SHOULD]** No dangling DNS records; no staging/preview deployments serving prod
      data unauthenticated.

## Auth & abuse, verified deployed

- [ ] **[MUST]** Cookie flags in devtools on prod: `Secure`, `HttpOnly`, `SameSite`
      ([authentication](../standards/authentication.md)).
- [ ] **[MUST]** Rate limiting actually engages: 50 rapid login attempts → throttled;
      same for signup/reset/LLM endpoints.
- [ ] **[MUST]** Password reset: token single-use and expiring; uniform "if an account
      exists" response.
- [ ] **[MUST]** MFA enabled on *your* admin/operator accounts for the product itself.

## Data & recovery

- [ ] **[MUST]** Backups: automated, encrypted, and **one restore actually performed**
      ([database-security](../standards/database-security.md)).
- [ ] **[MUST]** Rotation drill done once: rotate one real credential end-to-end;
      procedure written down where the
      [leaked-credentials playbook](../incident-response/playbooks/leaked-credentials.md)
      expects it.
- [ ] **[MUST]** Privacy notice published, honest, listing real processors; account
      deletion works end-to-end (test it)
      ([privacy-data-protection](../standards/privacy-data-protection.md)).
- [ ] **[SHOULD]** Data-deletion long tail verified: uploads, error tracker, AI
      embeddings.

## Eyes and ears ([logging-monitoring](../standards/logging-monitoring.md))

- [ ] **[MUST]** Error tracking live with scrubbing verified (canary test); uptime check
      pinging; billing alerts armed on cloud + LLM + email/SMS.
- [ ] **[MUST]** Provider security emails (GitHub, cloud, registrar) arrive somewhere
      you actually read - send yourself a test.
- [ ] **[MUST]** Auth events and privileged actions visible in logs; you can answer
      "what did user X do yesterday?"
- [ ] **[SHOULD]** Log retention set (~90d security / shorter debug).

## Ready to respond ([incident-response](../incident-response/README.md))

- [ ] **[MUST]** Read [EMERGENCY.md](../incident-response/EMERGENCY.md) once, now, calmly.
- [ ] **[MUST]** `SECURITY.md` incident pointers filled: consoles, registrar, status
      channel - the 2am list.
- [ ] **[SHOULD]** `security.txt` / "report a vulnerability" contact published.

## If AI features ship

- [ ] **[MUST]** [ai-applications checklist](ai-applications.md) fully green.

## Final

- [ ] **[MUST]** All [MUST]s above green; every [SHOULD] skipped has an issue with a
      date or a [decision record](../methodology/security-decision-records.md). Then ship.
