# Checklist: Project Kickoff

> Run once, when creating a new project - before writing feature code. Total effort:
> **~2–4 hours** including the threat-model session. Items link to the standard that
> explains them. Tags: **[MUST]** do now · **[SHOULD]** do now if cheap, else schedule ·
> **[NICE]** genuinely optional.

## Wire up the security system

- [ ] **[MUST]** Wire up the templates per [templates/README.md](../templates/README.md):
      copy `SECURITY.md` and `THREAT-MODEL.md`, create `security-decisions/`, paste the
      `## Security` section into the project's own `AGENTS.md` (create it if missing);
      fill the placeholders - especially the central-repo path.
- [ ] **[MUST]** Verify the agent can reach the central repo: ask it to read the
      central `AGENTS.md` and state rule 1. If it can't, use the fallback in
      [AGENT-ACCESS.md](../AGENT-ACCESS.md).
- [ ] **[MUST]** Threat-model session (2–4h) per
      [methodology/threat-modeling.md](../methodology/threat-modeling.md); results into
      `THREAT-MODEL.md`.
- [ ] **[MUST]** Fill the `SECURITY.md` data-classification table for the data you plan
      to store ([privacy-data-protection](../standards/privacy-data-protection.md)).

## Repository & secrets hygiene ([secrets-management](../standards/secrets-management.md))

- [ ] **[MUST]** Private repo; `.gitignore` covers `.env*` and local config **before the
      first commit**.
- [ ] **[MUST]** GitHub secret scanning + push protection enabled.
- [ ] **[MUST]** Production secrets in the platform secret manager; `.env.example` with
      names only; separate dev/prod values (sandbox keys for dev where offered).
- [ ] **[SHOULD]** `gitleaks` pre-commit hook.

## Dependencies & CI ([cicd-supply-chain](../standards/cicd-supply-chain.md))

- [ ] **[MUST]** Lockfile committed; CI installs from it (`npm ci` / `uv sync --frozen`).
- [ ] **[MUST]** Dependabot/Renovate enabled (packages + github-actions).
- [ ] **[MUST]** CI credentials scoped to this project only; workflow `permissions:`
      minimal; third-party actions SHA-pinned.
- [ ] **[SHOULD]** Dependency audit gate (high+ in prod deps) and Semgrep in CI
      ([security-testing](../standards/security-testing.md)).

## Accounts & platform ([cloud-infrastructure](../standards/cloud-infrastructure.md))

- [ ] **[MUST]** MFA (passkey/TOTP) on: hosting, cloud, DNS, registrar, GitHub, and the
      email behind them; unique password-manager passwords.
- [ ] **[MUST]** Separate prod/dev environments (separate projects/accounts if the
      platform supports it, once real user data exists).
- [ ] **[MUST]** Billing alerts on every metered service (cloud, LLM, email/SMS).
- [ ] **[SHOULD]** Recovery codes stored offline.

## Baseline app decisions (decide now - expensive to change later)

- [ ] **[MUST]** Auth approach chosen per [authentication](../standards/authentication.md)
      (managed provider or framework-native; not hand-rolled).
- [ ] **[MUST]** Named authorization layer - decide *where* authz checks will live and
      write it in `SECURITY.md` ([authorization](../standards/authorization.md)).
- [ ] **[MUST]** DB: dedicated app role (not superuser), TLS, not publicly reachable,
      automated backups on ([database-security](../standards/database-security.md)).
- [ ] **[SHOULD]** Validated config module that fails boot on missing secrets; structured
      logger with redaction configured ([logging-monitoring](../standards/logging-monitoring.md)).
- [ ] **[NICE]** Error tracking (Sentry-class) wired now with scrubbing on - cheap now,
      required by pre-launch anyway.

## If the project has AI features

- [ ] **[MUST]** Read [ai-llm-security](../standards/ai-llm-security.md) before designing;
      write the agent capability list into `SECURITY.md` §AI; run the
      [ai-applications checklist](ai-applications.md) alongside this one.
