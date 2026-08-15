<!-- TEMPLATE: copy into the project root as AGENTS.md, fill placeholders, delete these comments.
     Keep this file SHORT. It routes agents to the central repository; it does not repeat it. -->

# AGENTS.md - <project name>

## Security: read this first

This project follows a central security repository located at:

```
C:\Users\Utku\Desktop\security for apps
```

<!-- If the central repo lives elsewhere on this machine (or was cloned from the private
     GitHub backup), update the path above. -->

**Before any security-sensitive change, read the central repository's `AGENTS.md`.** It
contains the non-negotiable rules and a routing table telling you which standard covers
authentication, authorization, cryptography, secrets, APIs, databases, file uploads,
cloud/IAM, CI/CD, logging, privacy, testing, and AI/LLM features. Consult the one standard
relevant to your change; don't guess at security decisions from memory.

Security-sensitive means (short version - full definition in the central `AGENTS.md`):
anything touching login/sessions/tokens, permissions, crypto, secrets, input validation,
query construction, file handling, security headers/CORS, payments, webhooks, CI/CD,
infrastructure, logging of user data, or AI prompts/tools.

## Project-specific security context

Read these before applying central standards - they record what this project has already
decided and accepted:

- `SECURITY.md` - this project's security architecture, requirements, and exceptions
- `THREAT-MODEL.md` - this project's assets, threats, and mitigations
- `security-decisions/` - recorded decisions, including approved deviations from central
  standards

If code conflicts with a central standard and no decision record covers it, **flag it -
do not silently fix in either direction.**

## Project facts an agent needs

<!-- Only security-relevant facts. 5–10 lines. Examples given; replace all of them. -->

- Stack: <e.g. Next.js + PostgreSQL on Railway>
- Auth: <e.g. Auth.js with Google OAuth; sessions are DB-backed>
- Tenancy: <e.g. multi-tenant, tenant_id column, enforced in the data-access layer at src/db/>
- Secrets: <e.g. Railway env vars; local dev uses .env.local (gitignored); never in code>
- AI features: <e.g. support chatbot with read-only tools scoped per tenant - see SECURITY.md §AI>
- Payment data: <e.g. Stripe-hosted; we store customer IDs only>
