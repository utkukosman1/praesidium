# Checklist: Security Review

> A self-review procedure - run before significant releases and ~quarterly on the whole
> app (**~half a day**). This is the human pass that catches what per-feature discipline
> and scanners miss: cross-cutting drift and logic abuse. Work through it as an
> *attacker with a browser*, not as the author. Tags: **[MUST]** · **[SHOULD]** · **[NICE]**.

## Prepare (15 min)

- [ ] **[MUST]** Re-read the project's `THREAT-MODEL.md` - have any revisit triggers
      fired (new entry points, new data classes, new AI tools)? Update it if stale
      ([threat-modeling](../methodology/threat-modeling.md)).
- [ ] **[MUST]** Scan `security-decisions/` for tripped "revisit when" conditions.
- [ ] **[MUST]** CI security gates green *and present* (secret scan, dep audit, Semgrep);
      alert backlog (Dependabot etc.) empty or consciously triaged
      ([security-testing](../standards/security-testing.md)).

## The two-browser session (60–90 min) - highest value per minute here

- [ ] **[MUST]** Log in as two different users (two browsers). On every screen and API
      call of user A, substitute user B's object IDs - URLs, fetch payloads, hidden form
      fields. Expect 404/403 everywhere ([authorization](../standards/authorization.md)).
- [ ] **[MUST]** As a logged-out client, replay authenticated requests (copy as cURL,
      strip cookies/tokens). Expect 401s.
- [ ] **[MUST]** As a regular user, call every admin endpoint directly. Expect 403/404.
- [ ] **[MUST]** Multi-tenant: repeat the swap across tenants, including on AI/RAG
      features (ask about the other tenant's data) ([ai-llm-security](../standards/ai-llm-security.md)).
- [ ] **[SHOULD]** Mass-assignment probe: add `"role":"admin"`, `"tenant_id":...` to
      update payloads. Expect ignored/rejected.

## Abuse thinking (30–45 min)

- [ ] **[MUST]** Walk the money/quota paths asking "how would I get this for free / drain
      it?" - coupon reuse, negative quantities, race on redemption, LLM budget bypass.
- [ ] **[SHOULD]** XSS sweep: `<img src=x onerror=alert(1)>` in each user-writable field,
      then visit every rendering surface incl. admin views and emails
      ([api-web-security](../standards/api-web-security.md)).
- [ ] **[SHOULD]** If AI features: run the injection fixture suite manually in the UI -
      paste-injection, malicious upload, exfiltration-via-markdown attempts
      ([ai-llm-security](../standards/ai-llm-security.md) testing section).

## Code-level greps (20 min) - drift detectors

- [ ] **[MUST]** Grep for: `dangerouslySetInnerHTML|v-html|mark_safe|\|safe`,
      `\$queryRawUnsafe|text\(f|execute\(f`, `verify=False|rejectUnauthorized|NODE_TLS_REJECT`,
      `Math.random|random\.random` near security code, `TODO(sec)|semgrep-ignore` -
      every hit has a current justification or gets fixed.
- [ ] **[SHOULD]** Diff the current env-var list against `SECURITY.md`'s secret
      inventory; update the inventory ([secrets-management](../standards/secrets-management.md)).

## Close out

- [ ] **[MUST]** Every finding becomes: a fix now, a tracked issue with a date, or an
      accepted risk with a [decision record](../methodology/security-decision-records.md)
      - nothing evaporates.
- [ ] **[MUST]** New bug class found → regression test added; recurring bug class →
      consider a central-repo standard/checklist update
      ([README §Maintaining](../README.md#maintaining-this-repository)).
- [ ] **[NICE]** Note how long this took and what found the most - tune the checklist.
