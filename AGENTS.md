# AGENTS.md - Security Constitution

This is the central security repository for all of my software projects. If you are an AI
coding agent reading this file, you were sent here by a project's `AGENTS.md`. This file
gives you the non-negotiable rules and tells you which standard to consult for the task at
hand. It is a navigation layer, not a textbook - read the one standard you need, not the
whole repository.

## Non-negotiable rules

These apply to every project, every language, every time. A project may add stricter rules
in its `SECURITY.md`; it may never relax these without a written, accepted
[security decision record](methodology/security-decision-records.md).

1. **Never expose or hard-code secrets.** No API keys, passwords, tokens, or connection
   strings in source code, config files committed to git, logs, error messages, client-side
   code, or AI prompts. See [secrets-management](standards/secrets-management.md).
2. **Never bypass authentication or authorization** - not to fix a bug, not to make a test
   pass, not "temporarily". If a security control blocks legitimate functionality, fix the
   design, don't remove the control.
3. **Never trust client-side authorization.** Hiding a button is UX, not security. Every
   permission check must be enforced server-side on every request.
4. **Never implement custom cryptography.** No hand-rolled hashing, encryption, token
   generation, or random-number schemes. Use the vetted primitives and libraries named in
   [cryptography](standards/cryptography.md).
5. **Apply least privilege and secure defaults.** New credentials, roles, DB users, tokens,
   and agent tools get the minimum permissions needed. Features ship closed/denied by
   default and are opened deliberately.
6. **Treat all external input as untrusted** - user input, URL/query/body parameters,
   headers, cookies, file uploads, webhook payloads, third-party API responses, and content
   retrieved for AI models. Validate on the server before use.
7. **Never weaken a security control to make code work.** Disabling TLS verification,
   loosening CORS to `*`, catching-and-ignoring auth errors, downgrading hash parameters,
   or skipping input validation to fix an error is always the wrong fix. Stop and report
   the conflict instead.
8. **Consult the relevant standard before security-sensitive changes** (routing table
   below). If the standard and the task conflict, say so - don't silently pick one.
9. **Explain important security decisions.** When you make a non-obvious security choice,
   state what you chose, what you rejected, and why, so it can be recorded as a
   [security decision record](templates/SECURITY-DECISION.md).
10. **Test security-sensitive behavior.** Auth, permissions, validation, and tenant
    isolation get tests - including the negative cases (wrong user, missing token,
    malformed input). See [security-testing](standards/security-testing.md).
11. **Never claim something is completely secure.** Report what was checked, what was
    mitigated, and what residual risk remains. "Secure" is not a binary state.
12. **For AI/LLM features:** *the model may suggest an action; the surrounding system must
    explicitly authorize execution.* Model output is untrusted input. See
    [ai-llm-security](standards/ai-llm-security.md).

## What counts as security-sensitive

Consult a standard before changing any of: login/signup/logout/password/session/token code,
permission checks or roles, cryptographic operations, secret handling, input validation,
SQL or query construction, file upload/download, CORS/CSP/security headers, payment flows,
webhook handlers, CI/CD pipelines, IAM policies or infrastructure config, logging of user
data, anything that builds an AI prompt or executes an AI-suggested action.

## Routing table - which standard to consult

| Topic | Standard | Consult when |
|---|---|---|
| Login, passwords, sessions, MFA, OAuth, password reset | [standards/authentication.md](standards/authentication.md) | Any change to how users prove who they are |
| Permissions, roles, ownership checks, multi-tenancy | [standards/authorization.md](standards/authorization.md) | Any change to who can access what |
| Encryption, hashing, signing, randomness, key handling | [standards/cryptography.md](standards/cryptography.md) | Any cryptographic operation |
| API keys, tokens, .env files, credential storage/rotation | [standards/secrets-management.md](standards/secrets-management.md) | Creating, storing, or using any credential |
| Input validation, XSS, CSRF, SSRF, CORS, headers, rate limits | [standards/api-web-security.md](standards/api-web-security.md) | Any endpoint, form, or HTTP handling |
| Queries, ORM use, DB users, backups, connections | [standards/database-security.md](standards/database-security.md) | Any database access or schema/infra change |
| Accepting, storing, or serving user files | [standards/file-uploads.md](standards/file-uploads.md) | Any file upload/download feature |
| Cloud accounts, IAM, networks, servers, deployment targets | [standards/cloud-infrastructure.md](standards/cloud-infrastructure.md) | Any infrastructure or IAM change |
| Dependencies, builds, pipelines, release integrity | [standards/cicd-supply-chain.md](standards/cicd-supply-chain.md) | Adding dependencies or changing CI/CD |
| What to log, what never to log, alerts, retention | [standards/logging-monitoring.md](standards/logging-monitoring.md) | Any logging or monitoring change |
| PII, data collection, retention, deletion, compliance | [standards/privacy-data-protection.md](standards/privacy-data-protection.md) | Handling personal data |
| Security tests, scans, review process | [standards/security-testing.md](standards/security-testing.md) | Writing tests for security behavior; setting up scanning |
| Prompts, RAG, agent tools, model output handling | [standards/ai-llm-security.md](standards/ai-llm-security.md) | Any LLM/AI feature |

## When no standard covers it

If a security-relevant task has no matching standard: say so explicitly, choose the most
conservative reasonable approach, explain your reasoning, and flag the gap so a standard
or decision record can be added. Do not guess silently.

## Project-specific context

Each project has its own `SECURITY.md` (architecture, decisions, accepted risks) and
`THREAT-MODEL.md`. Read those before this repository's standards when they exist - they
tell you which risks this specific project has already analyzed and accepted.
