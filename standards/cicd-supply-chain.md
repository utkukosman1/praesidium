# Standard: CI/CD & Supply Chain Security

> **Purpose:** trusting what you build on (dependencies) and how it gets to production
> (pipeline) - without an enterprise supply-chain program.
> **Consult when:** adding/updating dependencies, configuring CI/CD, granting pipeline
> credentials, publishing packages, or reacting to a dependency security advisory.
> **Background:** [learning/06-secrets-and-supply-chain.md](../learning/06-secrets-and-supply-chain.md)
> **Last reviewed:** 2026-08-15

## Threat addressed

Malicious or compromised dependencies (typosquats, hijacked maintainer accounts,
install-script malware - npm's specialty), known-vulnerable dependency versions,
compromised CI running attacker code with your deploy credentials, tampered build
artifacts, and the repo itself as an attack vector (force-push, malicious PRs running CI
with secrets). AI coding agents add a new edge: **hallucinated package names** that
squatters pre-register ("slopsquatting").

## Why it matters

Your product is mostly other people's code - typically >90% by volume. Every dependency
is an implicit grant of code execution on your machines, your CI, and often your users'
browsers. Supply-chain attacks scale perfectly for attackers (compromise one package,
own thousands of apps), which is why they've moved from theory to routine (event-stream,
ua-parser-js, xz). The CI pipeline is equally attractive: it holds deploy credentials and
runs whatever the repo tells it to.

## Requirements

### Dependencies

- **MUST** commit lockfiles (`package-lock.json`/`pnpm-lock.yaml`, `uv.lock`/
  `poetry.lock`) and install from them in CI (`npm ci`, `uv sync --frozen`) - builds are
  reproducible or they're not auditable.
- **MUST** enable automated vulnerability alerts + update PRs: Dependabot or Renovate on
  every repo. Triage promptly: patch-level security bumps merge fast; major bumps get
  read release notes.
- **MUST** apply a minimal vetting bar before *adding* a dependency: correct exact name
  (typosquats live one character away), maintained (recent releases/issues), reasonable
  download count, and - the best control - **ask whether 20 lines of your own code would
  do** instead. Fewer dependencies is the strongest supply-chain control available.
- **MUST** treat package names suggested by AI agents as unverified: confirm the package
  exists, is the canonical one, and is actually needed before installing
  ([ai-llm-security](ai-llm-security.md)).
- **SHOULD** disable npm install scripts where practical (`npm config set
  ignore-scripts true` / pnpm's default prompt-based approach) - install-time scripts are
  the main npm malware vector; allowlist the few packages that truly need them.
- **SHOULD** prefer platform/stdlib and first-party framework packages over
  micro-dependencies (`left-pad` class) for trivial functionality.

### CI/CD pipeline

- **MUST** give CI least-privilege credentials: deploy tokens scoped to the one project;
  `GITHUB_TOKEN` permissions set to minimum (`permissions: contents: read` at workflow
  top, elevate per-job); cloud access via **OIDC federation** rather than long-lived
  secrets where supported ([secrets-management](secrets-management.md),
  [cloud-infrastructure](cloud-infrastructure.md)).
- **MUST** keep secrets out of logs (CI masks known secrets - don't `echo`/`set -x`
  around them) and out of PR-triggered workflows from forks: never use
  `pull_request_target` with checkout of untrusted code; understand that public-repo PRs
  run attacker-authored code in CI.
- **MUST** pin third-party CI actions/steps to a full commit SHA (`uses:
  some/action@<sha>`), not a mutable tag - actions are dependencies with your secrets in
  scope (the tj-actions compromise made this concrete).
- **SHOULD** protect the default branch: no force-push, PRs required once anyone but you
  contributes; deploys only from the default branch via CI, not from laptops.
- **SHOULD** sign commits (or at least protect the GitHub account with passkey MFA per
  [cloud-infrastructure](cloud-infrastructure.md) - account security dominates commit
  signing in practice).

### Build & release integrity

- **MUST** build artifacts once in CI and deploy that artifact (image digest, not
  `:latest`) - no "works on my machine" prod builds from laptops.
- **SHOULD** generate an SBOM (`npm sbom`, `syft`) once you have users who'd ask, and
  when publishing packages use npm provenance/Trusted-Publishing-style flows.
- **SHOULD** run secret scanning and dependency audit as CI gates
  ([secrets-management](secrets-management.md), [security-testing](security-testing.md))
  - failing the build is the enforcement mechanism for both.

### Responding to a dependency advisory

Triage in this order (full procedure:
[dependency-compromise playbook](../incident-response/playbooks/dependency-compromise.md)):
1. Is it **malicious code** (compromised package) or a **vulnerability** (bug)? Malicious
   → treat as an active incident, not a chore.
2. Are you actually exploitable (is the vulnerable path reachable, the feature used)?
3. Patch/pin/remove accordingly; malicious-package exposure also means rotating any
   secrets the build/runtime could see.

## Implementation guidance

- **TypeScript/Node:** `npm ci` in CI; `npm audit --omit=dev` signal-checked in CI
  (fail on high+ in prod deps); Renovate with grouped minor updates + auto-merge for
  patch-level; `ignore-scripts` + allowlist. Check unfamiliar packages on socket.dev
  before adding.
- **Python:** `uv` with `uv.lock` (or poetry); `pip-audit` in CI; the ecosystem has
  fewer install-script issues but typosquatting is equally live - exact names from
  PyPI's page, not from memory or a model.
- **GitHub Actions:** top-level `permissions:` block in every workflow; SHA-pinned
  actions; `dependabot.yml` covering both package ecosystems *and* `github-actions`;
  environments with required reviewers for prod deploy once that's meaningful.
- Renovate/Dependabot noise management: group non-security patch updates weekly;
  security updates immediate and separate - the goal is that a security PR is never
  sitting in a pile of 30 chore PRs.

## Common mistakes

- No lockfile in git, or CI running `npm install` (resolving fresh, untested versions).
- Dependabot enabled, alerts ignored for months - alerting without triage is decoration.
- Installing `requets`/`colourama`/whatever the model suggested without looking.
- `pull_request_target` + checkout of the PR head: attacker-controlled code with secrets.
- CI deploy key that can administer the whole cloud account.
- Third-party action pinned to `@v3` - a tag the author (or their attacker) can move.
- Adding a 40-dependency package to format a date.
- Publishing your own package from a laptop with a long-lived npm token in `.npmrc`.

## Testing & verification

- CI check: builds fail on lockfile drift; audit gate fails on a seeded known-vulnerable
  version (test it once).
- Grep workflows for: missing `permissions:`, mutable action tags, `pull_request_target`.
- Blast-radius question per CI credential: "if this leaks, what can an attacker do?" -
  answer should be "deploy this one app", not "everything".
- Quarterly ([production checklist](../checklists/production.md)): dependency-alert
  backlog is zero-or-triaged; unused dependencies pruned (`knip`, `deptry`).

## Trade-offs

- **Update velocity vs stability:** auto-merging patch updates trades small regression
  risk for never being months behind on security fixes - the right trade for a solo
  founder (being behind is the greater risk, and big-bang updates are harder).
  Note the opposite tail risk: instant-adoption of brand-new releases occasionally
  catches a compromised version before the ecosystem does - grouped weekly for
  non-security, immediate for security is the balance.
- **Few dependencies vs build speed:** writing 30 lines beats auditing a transitive tree,
  but don't hand-roll security-critical code ([cryptography](cryptography.md) wins over
  this principle).
- **SHA-pinning actions vs readability:** SHAs are ugly; Renovate updates them with the
  tag in a comment. Take the ugliness.

## When this is / isn't necessary

- Lockfiles, Dependabot/Renovate, scoped CI credentials, exact-name vetting: **every
  project with a build**, from day one - they're one-time setup.
- SBOMs, provenance, signed releases: when you publish artifacts others consume, or
  customers ask. Skip until then.
- Fork-PR hardening: only for public repos accepting outside contributions.

## Sources

- OWASP Top 10 A06 (Vulnerable and Outdated Components) & CI/CD Security Top 10 - https://owasp.org/Top10/ · https://owasp.org/www-project-top-10-ci-cd-security-risks/
- SLSA framework - https://slsa.dev/
- NIST SSDF (SP 800-218) - https://csrc.nist.gov/pubs/sp/800/218/final
- GitHub Actions security hardening - https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions
- npm/PyPI supply-chain guidance: https://docs.npmjs.com/threats-and-mitigations · https://pypi.org/security/
