# Standard: Secrets Management

> **Purpose:** how credentials - API keys, tokens, passwords, connection strings, signing
> keys - are stored, accessed, scoped, rotated, and kept out of places attackers look.
> **Consult when:** creating or using any credential, setting up environments/CI, adding a
> third-party integration, or writing code that reads configuration.
> **Background:** [learning/06-secrets-and-supply-chain.md](../learning/06-secrets-and-supply-chain.md)
> **Last reviewed:** 2026-08-15

## Threat addressed

Secret leakage and abuse: keys committed to git (including history), leaked via logs,
error messages, client-side bundles, AI prompts/outputs, screenshots, CI logs, or
compromised laptops - then used by attackers to read data, run up bills, send spam, or
pivot into your infrastructure.

## Why it matters

A leaked secret is the single most likely serious incident for a solo founder, and the
most automated: bots scan every public GitHub commit in **under a minute**, and cloud
keys pushed publicly are typically abused within minutes (crypto-mining on your AWS bill
is the classic outcome). Unlike a code vulnerability, a leaked secret requires no skill to
exploit - possession *is* the exploit.

## Requirements

### Storage

- **MUST** keep secrets out of: source code, files committed to git, client-side
  code/bundles, mobile app binaries, Dockerfiles/images, and documentation.
- **MUST** store production secrets in the platform's secret manager (Railway/Vercel/Fly
  env config, AWS Secrets Manager/SSM, GCP Secret Manager, Doppler/Infisical) - injected
  as environment variables or fetched at runtime.
- **MUST** keep local development secrets in an untracked file (`.env.local`), with the
  ignore rule (`.env*`) added to `.gitignore` **before the first commit**, and a committed
  `.env.example` listing variable *names* only.
- **MUST** use different secret values per environment (dev/staging/prod). Dev leaking
  must not compromise prod; dev **SHOULD** use sandbox/test-mode keys where providers
  offer them.

### Scoping (least privilege for credentials)

- **MUST** scope every credential to the minimum: restricted API keys (Stripe restricted
  keys, GitHub fine-grained PATs, read-only DB users where write isn't needed), narrowest
  cloud IAM (see [cloud-infrastructure](cloud-infrastructure.md)).
- **MUST** keep high-privilege keys (service-role, root, admin API) out of anything
  client-reachable and out of AI agent contexts (see [ai-llm-security](ai-llm-security.md)).
- **SHOULD** use one credential per consumer (app vs CI vs your laptop), so a leak is
  attributable and individually revocable.
- **SHOULD** prefer short-lived/OIDC-federated credentials over long-lived static keys
  where supported (notably CI → cloud, see [cicd-supply-chain](cicd-supply-chain.md)).

### Detection

- **MUST** run secret scanning: enable GitHub secret scanning + push protection on every
  repo (free, including private repos' push protection), and **SHOULD** run `gitleaks`
  locally as a pre-commit hook and in CI.
- **MUST** never log secrets; scrub known secret env vars from error reporters (Sentry
  et al. have server-side scrubbing - turn it on). See
  [logging-monitoring](logging-monitoring.md).

### Rotation & lifecycle

- **MUST** rotate immediately on: suspected exposure (see
  [leaked-credentials playbook](../incident-response/playbooks/leaked-credentials.md)),
  a laptop/account compromise, or a vendor breach notice. **A secret that touched git
  history, a log, a chat, or a prompt is leaked - rotate, don't rewrite history and hope.**
- **SHOULD** rotate long-lived credentials on a calendar (~yearly) and when convenient
  (e.g. during provider migrations) - the real value is *proving rotation works* before
  an incident forces it at 2am.
- **MUST** revoke credentials when their consumer goes away (removed integration,
  decommissioned service, offboarded contractor).
- **SHOULD** keep a per-project inventory of secrets (name, scope, where stored, rotation
  procedure link) in the project's `SECURITY.md` data table - during an incident you must
  be able to answer "what keys exist and where" in minutes.

## Implementation guidance

- **TypeScript/Node:** read from `process.env` via a single validated config module (zod
  schema: fail fast at boot if missing/malformed - no `process.env.X!` scattered around).
  In Next.js, only `NEXT_PUBLIC_*` reaches the client - treat that prefix as radioactive:
  adding it to a server secret *is* a leak.
- **Python:** `pydantic-settings` for the same fail-fast config pattern; `python-dotenv`
  for local dev only.
- Generating your own secrets (webhook signing, internal tokens): 32 bytes from a CSPRNG,
  per [cryptography](cryptography.md).
- Git hygiene: `gitleaks protect --staged` as a pre-commit hook;
  `gitleaks detect` over full history when adopting an old repo.

## Common mistakes

- The `.gitignore` added *after* `.env` was committed - the secret lives on in history
  forever; deleting the file does nothing. Rotation is the only fix.
- Server secrets in client bundles: `NEXT_PUBLIC_`/`VITE_` prefixes on private keys, or
  API keys "hidden" in mobile apps (trivially extracted).
- Secrets pasted into: issue trackers, commit messages, README setup instructions, CI
  logs (`echo $KEY` while debugging), or LLM chats.
- One God-key used by the app, CI, and your laptop - unattributable and unrotatable
  without downtime.
- Fixing a leak by force-pushing history rewrite without rotating - clones, forks, and
  scrapers already have it.
- `.env.example` that contains real values.

## Testing & verification

- Push-protection check: try committing a dummy AWS-format key to a scratch branch -
  confirm the hook/GitHub blocks it.
- Build-output audit before launch: grep the client bundle/build artifacts for key
  prefixes (`sk_live`, `AKIA`, `AIza`, your DB password) -
  [pre-launch checklist](../checklists/pre-launch.md).
- Boot test: app refuses to start with a missing required secret (validated config).
- Rotation drill (once per project, pre-launch): rotate one real key end-to-end and time
  it. If it took >30 minutes or caused downtime, fix the procedure now.

## Trade-offs

- **Platform env config vs dedicated secret manager:** platform env vars are fine for a
  solo founder's typical scale; a dedicated manager (Doppler/Infisical/AWS SM) adds
  versioning, audit logs, and central rotation at the cost of another service. Move up
  when you have >2 environments or >1 person.
- **Short-lived credentials vs static keys:** more setup (OIDC federation), massively
  smaller blast radius. Do it for CI→cloud; skip where unsupported.
- **Pre-commit scanning friction:** occasional false positives vs catching the one leak
  that matters. Keep it on; allowlist test fixtures explicitly.

## When this is / isn't necessary

- Always. This is the one standard with no "unnecessary" tier - every project has at
  least a deploy token and a DB credential from day one, and kickoff hygiene
  ([project-kickoff checklist](../checklists/project-kickoff.md)) costs minutes.
- The *inventory* and *calendar rotation* practices scale down: a two-secret hobby
  project needs the gitignore/scanning/scoping rules, not a rotation spreadsheet.

## Sources

- OWASP Secrets Management Cheat Sheet - https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html
- GitHub secret scanning & push protection docs - https://docs.github.com/en/code-security/secret-scanning
- gitleaks - https://github.com/gitleaks/gitleaks
- NIST SP 800-63B (memorized secrets & credential lifecycle concepts) - https://pages.nist.gov/800-63-4/
- 12-Factor App, III. Config - https://12factor.net/config
