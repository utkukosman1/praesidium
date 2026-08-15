# Security Architecture Method

> **Purpose:** how to make security *design* choices - the decisions that are expensive to
> change later. Standards say how to build a control correctly; this document says how to
> decide which controls and structures a product needs.
> **Output:** the "Security architecture" section of the project's
> [SECURITY.md](../templates/PROJECT-SECURITY.md), plus
> [decision records](security-decision-records.md) for the contested choices.

## Principles (in priority order)

1. **Reduce the attack surface before defending it.** The strongest control is the
   component that doesn't exist: don't store data you don't need, don't build an admin
   panel before you need one, don't expose an endpoint "for later". Every feature is
   attack surface.
2. **Prefer managed over self-built for security-critical components.** Authentication,
   payments, email delivery, secret storage, and TLS termination are solved problems with
   dedicated teams behind managed offerings. A solo founder self-hosting auth is taking on
   an unpaid part-time job with breach-sized downside. Self-build only with a decision
   record explaining why.
3. **Put controls at trust boundaries, enforce them server-side.** Identify boundaries in
   the [threat model](threat-modeling.md); every boundary crossing gets validation
   (incoming) and least privilege (outgoing). Nothing that runs on a client - browser,
   mobile app, or LLM - enforces anything.
4. **Defense in depth, but only two or three layers deep.** One control fails silently;
   two independent controls rarely fail together. Example: parameterized queries *and* a
   least-privilege DB user. Beyond that, added layers mostly add complexity - and
   complexity is itself a vulnerability.
5. **Fail closed.** When a permission check errors, deny. When a validation service is
   down, reject. When unsure whether a session is valid, it isn't.
6. **Design for the breach.** Assume any single secret will eventually leak and any single
   component will eventually be compromised. This is why keys are scoped and rotatable,
   tenants are isolated, and logs exist: not to prevent the incident, but to make it small
   and visible. See [incident-response](../incident-response/README.md).

## The decision procedure

For each architecture-level security choice (auth approach, tenancy model, secret storage,
hosting model, AI-agent capabilities):

1. **What does the threat model say?** Which assets and threats does this choice touch?
2. **What do the standards default to?** Standards encode the safe default; deviating is
   what needs justification, not conforming.
3. **What's the simplest option that mitigates the identified threats?** Compare at most
   2–3 realistic options. Score them on: risk reduction, implementation cost, *ongoing*
   operational cost (the one solo founders forget), and reversibility.
4. **Record it** if it was contested, expensive to reverse, or deviates from a standard -
   as a [security decision record](security-decision-records.md). Obvious
   standard-following choices don't need records.

## Recurring architecture choices and default answers

| Choice | Default for a solo founder | Deviate when |
|---|---|---|
| Authentication | Managed provider or framework built-in; never hand-rolled | Provider genuinely can't do a required flow - record it |
| Multi-tenancy | Shared DB + tenant_id enforced in one server-side layer (see [authorization](../standards/authorization.md)) | Contractual/regulatory isolation demands |
| Secrets | Platform secret manager from day one (see [secrets-management](../standards/secrets-management.md)) | Practically never |
| Payments | Stripe/processor holds card data; you store references only | Practically never |
| Hosting | Managed platform (PaaS) over raw VMs | Cost at scale, special runtime needs |
| AI agent tools | Narrow, parameterized, per-tenant-scoped tools; no generic "run code/query" tool (see [ai-llm-security](../standards/ai-llm-security.md)) | Sandboxed environments with no access to real data |
| Admin access | Your own admin actions go through the same authz layer, logged | Never - bypass paths get found |

## Right-sizing: the over-engineering test

Before adding a control, ask: **which threat from the threat model does this mitigate, and
is that threat plausible at the current stage?** If you can't name the threat, don't build
the control. Concretely, at pre-launch scale you likely do *not* need: your own WAF rules,
custom anomaly detection, secret rotation automation beyond the provider's, SIEM tooling,
or microservice isolation. You *always* need the MUSTs in the
[checklists](../checklists/) - they're sized to be the floor, not the ceiling.

The reverse test also applies: if a threat is plausible and the mitigation is a MUST in a
standard, "we're too small to be a target" is not a counter-argument - automated attacks
don't check your revenue first.

## Sources

- OWASP Application Security Verification Standard (ASVS) V1 (architecture) - https://owasp.org/www-project-application-security-verification-standard/
- NIST SP 800-160 Vol. 1 (systems security engineering, principles) - https://csrc.nist.gov/pubs/sp/800/160/v1/r1/final
- Saltzer & Schroeder, "The Protection of Information in Computer Systems" (least privilege, fail-safe defaults, economy of mechanism)
- CISA Secure by Design - https://www.cisa.gov/securebydesign
