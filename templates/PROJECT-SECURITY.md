<!-- TEMPLATE: copy into the project root as SECURITY.md, fill placeholders, delete these comments.
     This file holds ONLY project-specific security content. General guidance lives in the
     central repository - link to it, never restate it. Start minimal; grow it as decisions
     are made. -->

# SECURITY.md - <project name>

> Central standards: `C:\Users\Utku\Desktop\security for apps` (see this project's
> `AGENTS.md`). This document records how *this* project applies, extends, or - via
> recorded decisions - deviates from them.
> Last updated: <date>

## Data classification

<!-- List what this project stores/processes and its class. Classes are defined in the
     central standard standards/privacy-data-protection.md:
     critical / confidential / internal / public. -->

| Data | Class | Where stored | Notes |
|---|---|---|---|
| <user emails> | <confidential> | <Postgres `users`> | <needed for login + receipts> |
| <API keys for X> | <critical> | <platform secret manager> | <rotation: on incident + yearly> |

## Security architecture

<!-- The decisions from methodology/security-architecture.md as applied here.
     Facts, not essays - an agent should be able to act on each line. -->

- **Authentication:** <provider/approach; session mechanism; MFA status>
- **Authorization:** <model (e.g. roles: user/admin); WHERE it is enforced (file/layer);
  tenancy isolation mechanism>
- **Secrets:** <where they live per environment; how local dev gets them>
- **Third parties with access to data:** <processor list: hosting, email, payments, AI provider>
- **AI surface (if any):** <what the model can see and do; which tools exist; where
  authorization of tool calls is enforced>

## Project-specific requirements

<!-- Requirements this project ADDS on top of central standards (stricter is always allowed).
     Delete section if none. -->

- <e.g. All invoice exports are watermarked with the requesting user ID.>

## Exceptions to central standards

<!-- The ONLY place deviations are allowed to live. Each row must point to a decision
     record. No record = not an exception = it's a bug. -->

| Deviation | Decision record | Revisit when |
|---|---|---|
| <e.g. no rate limit on contact form> | <security-decisions/003-….md> | <spam observed or >500 users> |

## Incident response pointers

- Playbooks: `C:\Users\Utku\Desktop\security for apps\incident-response\`
- Project-specific contacts/consoles: <hosting dashboard URL, DB console URL, domain
  registrar, status page - the things you'd need at 2am>

## Reporting a vulnerability

<!-- Once public, tell users how to reach you. Adjust or delete pre-launch. -->

Email <security@yourdomain> - you'll get a response within <48 hours>. Please don't test
against production user data.
