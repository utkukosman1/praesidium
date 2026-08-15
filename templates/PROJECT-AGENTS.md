<!-- TEMPLATE: this is the SECURITY SECTION for your project's AGENTS.md - NOT a
     complete AGENTS.md. The project's AGENTS.md belongs to the project: build/run/test
     commands, code conventions, architecture notes, whatever your coding agents need
     day to day. Praesidium claims exactly one section of it.

     - Project already has an AGENTS.md: paste everything below this comment into it,
       ideally near the top, and fill the placeholders.
     - No AGENTS.md yet: create one, put your general project instructions first, then
       paste this section below them.

     Delete this comment block when done. -->

## Security (read this before any security-sensitive change)

This project follows a central security repository located at:

```
C:\Users\Utku\Desktop\security for apps
```

<!-- If the central repo lives elsewhere on this machine (or was cloned from the
     private GitHub backup, github.com/utkukosman1/praesidium), update the path above.
     If the coding agent cannot read paths outside the project workspace, clone the
     central repo into the project and point the path at the clone instead - see
     AGENT-ACCESS.md in the central repository. -->

**Before any security-sensitive change, read the central repository's `AGENTS.md`.** It
contains the non-negotiable rules and a routing table telling you which standard covers
authentication, authorization, cryptography, secrets, APIs, databases, file uploads,
cloud/IAM, CI/CD, logging, privacy, testing, and AI/LLM features. Consult the one
standard relevant to your change; don't guess at security decisions from memory.

Security-sensitive means (short version - full definition in the central `AGENTS.md`):
anything touching login/sessions/tokens, permissions, crypto, secrets, input validation,
query construction, file handling, security headers/CORS, payments, webhooks, CI/CD,
infrastructure, logging of user data, or AI prompts/tools.

### Project-specific security context

Read these before applying central standards - they record what this project has
already decided and accepted:

- `SECURITY.md` - this project's security architecture, requirements, and exceptions
- `THREAT-MODEL.md` - this project's assets, threats, and mitigations
- `security-decisions/` - recorded decisions, including approved deviations from
  central standards

If code conflicts with a central standard and no decision record covers it, **flag it -
do not silently fix in either direction.**

### Security facts about this project

<!-- Only security-relevant facts. 5-10 lines. Examples given; replace all of them. -->

- Auth: <e.g. Auth.js with Google OAuth; sessions are DB-backed>
- Tenancy: <e.g. multi-tenant, tenant_id column, enforced in the data-access layer at src/db/>
- Secrets: <e.g. Railway env vars; local dev uses .env.local (gitignored); never in code>
- AI features: <e.g. support chatbot with read-only tools scoped per tenant - see SECURITY.md §AI>
- Payment data: <e.g. Stripe-hosted; we store customer IDs only>
