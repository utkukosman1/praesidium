<!-- TEMPLATE: copy into the project root as THREAT-MODEL.md and fill it in during a
     threat-modeling session following methodology/threat-modeling.md in the central repo.
     First pass: 2–4 hours. Update on the revisit triggers listed at the bottom. -->

# Threat Model - <project name>

> Method: `methodology/threat-modeling.md` in the central security repository.
> Created: <date> · Last updated: <date>

## 1. What are we building?

<!-- 3–6 sentences: what the product does, who uses it, rough architecture.
     Optionally paste/link a data-flow diagram. -->

<description>

### Assets

| Asset | Class | Why it matters |
|---|---|---|
| <user invoice data> | <confidential> | <customer trust; contractual> |
| <Stripe secret key> | <critical> | <full payment control if leaked> |

### Entry points

<!-- Every way data or commands enter: endpoints (by group, not one-by-one), forms,
     uploads, webhooks, OAuth callbacks, admin UI, CI/CD, LLM-ingested content. -->

- <public REST API (/api/v1/*), session-authenticated>
- <Stripe webhook (/webhooks/stripe), signature-verified>

### Trust boundaries

- <browser ↔ API server>
- <API server ↔ Postgres>
- <user content ↔ LLM prompt> · <LLM output ↔ tool execution>

## 2. What can go wrong?

<!-- Walk entry points × STRIDE (+ AI scenarios from standards/ai-llm-security.md if
     applicable). Keep the top 5–10 plausible threats, ranked. -->

| # | Threat | STRIDE | Likelihood | Impact | Risk |
|---|---|---|---|---|---|
| T1 | <user B reads user A's invoices via ID guessing> | I | high | high | **high** |
| T2 | <prompt injection in invoice text exfiltrates other tenants' data via assistant> | I | medium | high | **high** |
| T3 | <credential stuffing against login> | S | high | medium | medium |

## 3. What are we going to do about it?

<!-- One decision per threat: mitigate (name control + standard) / accept (link SDR) /
     avoid / transfer. No TODOs without owners. -->

| # | Decision | Control / record | Status |
|---|---|---|---|
| T1 | Mitigate | <object-level authz per standards/authorization.md; negative test in tests/authz.test.ts> | <done> |
| T2 | Mitigate | <assistant tools scoped to tenant server-side per standards/ai-llm-security.md> | <in progress> |
| T3 | Mitigate + transfer | <rate limiting + provider bot protection; MFA offered> | <done> |

## 4. Review

- All assets classified: <yes/no> · All entry points walked: <yes/no> · All threats
  decided: <yes/no>
- Residual/accepted risks are listed in `SECURITY.md` §Exceptions with decision records.

### Revisit triggers (update this model when any fire)

- New entry point category, integration, or file upload
- New data class stored (payments, health, minors, credentials for other services)
- New AI capability or tool given to a model
- First paying customer · significant user growth
- Any incident or near-miss
