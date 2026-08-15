# Standard: Security Testing

> **Purpose:** how security claims get *verified* - the tests, scans, and reviews that
> turn "should be secure" into "checked, on every build". Sized for one person: automated
> where possible, focused where manual.
> **Consult when:** writing tests for security behavior, setting up CI gates, planning a
> review, or deciding whether to pay for external testing.
> **Last reviewed:** 2026-08-15

## Threat addressed

The gap between intended and actual security: controls that were never implemented,
implemented wrong, or silently broken by a later change (regressions are the big one -
the authz check deleted in a refactor fails no functional test). Untested security is
indistinguishable from absent security until an attacker runs the test for you.

## Why it matters

Every other standard ends with a "Testing & verification" section; this standard is the
system that makes those sections actually run. For a solo founder the leverage hierarchy
is stark: an automated negative test costs an hour once and runs forever; a manual
pre-launch probe costs an afternoon per release; a professional pentest costs thousands -
so the strategy is to automate the floor and spend human attention only where automation
can't reach (authorization logic, business logic abuse, AI behavior).

## Requirements

### Layer 1 - CI gates (run on every push; each MUST fail the build)

- **MUST** run secret scanning (gitleaks + GitHub push protection -
  [secrets-management](secrets-management.md)).
- **MUST** run dependency audit (Dependabot/Renovate alerts + `npm audit`/`pip-audit`
  gate on high+ in prod deps - [cicd-supply-chain](cicd-supply-chain.md)).
- **SHOULD** run static analysis with security rules: Semgrep (community rulesets for
  your framework) and/or CodeQL (free for public repos; Semgrep CE is free everywhere).
  Start with default rulesets; suppress with inline justification comments only.
- **SHOULD** keep type-checking strict (`strict` tsconfig / mypy) - type holes are where
  injection and confusion bugs hide from all other tools.

### Layer 2 - security behavior tests (written with the feature, run with the suite)

- **MUST** write **negative tests** for every security control - the single
  highest-value practice in this standard. The pattern, per feature:
  - authn: no token / expired session / tampered token → 401
    ([authentication](authentication.md) lists its cases)
  - authz: wrong user / wrong tenant / wrong role, per resource and per state
    transition → 403/404 ([authorization](authorization.md) matrix)
  - validation: unknown fields, oversized, wrong types, injection strings → 4xx
    ([api-web-security](api-web-security.md), [database-security](database-security.md))
  - uploads: wrong magic bytes, oversize, traversal names → rejected
    ([file-uploads](file-uploads.md))
  - AI: injection probes, unauthorized tool calls → refused/blocked
    ([ai-llm-security](ai-llm-security.md))
- **MUST** add a regression test for every security bug found, before fixing it.
- **SHOULD** test failure behavior: permission-check exception → denial; missing config
  → refuse to boot ([cryptography](cryptography.md) fail-closed rules).
- These are ordinary unit/integration tests in your normal framework (vitest/pytest) -
  no special tooling, no separate suite that rots.

### Layer 3 - periodic human passes

- **MUST** run the [security-review checklist](../checklists/security-review.md) before
  each significant release, and the [pre-launch checklist](../checklists/pre-launch.md)
  once before going public - both include the manual probes automation can't do
  (two-browser IDOR swapping, business-logic abuse thinking).
- **SHOULD** run a DAST scan against staging before launch and ~quarterly: OWASP ZAP
  baseline scan is free and automatable; it catches header/config/obvious issues, not
  logic ones.
- **SHOULD** do an annual "assume breach" tabletop: pick a playbook from
  [incident-response](../incident-response/README.md) and walk it - this tests the
  *response* system.

### Layer 4 - external testing (paid; staged by product maturity)

- **SHOULD**, once there's revenue and real user data: a focused professional pentest
  (typical solo-scale spend: low thousands, scoped to authn/authz/API of one app) -
  triggered by: first enterprise customer, handling critical-class data, or a security
  questionnaire you can't answer alone. Not before product-market fit; the standards +
  layers 1–3 cover the pre-revenue window proportionately.
- **MAY** run a vulnerability disclosure policy (a `security.txt` + "how to report" in
  README - [PROJECT-SECURITY.md](../templates/PROJECT-SECURITY.md) includes the
  section); paid bug bounties are enterprise-scale noise for a solo founder - skip.

### Scope boundaries

- **MUST** test only your own systems. Testing third-party services (your auth provider,
  payment processor) is out of scope and against their terms; test your *integration*
  with them (e.g. your webhook signature verification, not Stripe's signer).

## Implementation guidance

- **TypeScript/Node:** vitest/jest + supertest (or fetch against a test server) for the
  negative matrices; factories for users/tenants make the wrong-user cases one-liners;
  Semgrep with `p/typescript`, `p/react`, `p/expressjs` packs; ZAP baseline via Docker
  in a weekly scheduled workflow.
- **Python:** pytest + httpx/Django test client; `pytest.mark.parametrize` over the
  authz matrix (principal × action → expected status) keeps it table-driven and
  extensible; Semgrep `p/python`, `p/django`; `bandit` as a quick extra linter.
- Make the authz matrix a *pattern*: one parameterized test file per resource, listing
  (as_user, target, method, expected). New resource = copy the file, fill the table.
  This is the habit that keeps object-level authz tested without heroics.
- AI-behavior tests: keep a small fixture file of injection strings (from the
  [ai-llm-security](ai-llm-security.md) test section) and run them through your real
  prompt pipeline asserting tools-not-called/refusal - deterministic assertions on tool
  invocation, not on model prose.

## Common mistakes

- Only happy-path tests: 100% coverage proving authorized users *can*, nothing proving
  unauthorized users *can't*.
- Security tests as a separate never-run suite instead of living in the normal one.
- Scanner-output theater: enabling four scanners, triaging none. One triaged scanner
  beats four ignored ones ([logging-monitoring](logging-monitoring.md) makes the same
  point about alerts).
- Testing authz through mocks that bypass the real middleware/policy layer - negative
  tests must exercise the real enforcement path.
- Pentesting before the product is stable (paying to be told what Semgrep says), or
  never pentesting after handling sensitive data at revenue.
- Fixing a reported vuln without adding its regression test.
- "We'll do a security sweep at the end" - layers 1–2 exist precisely because sweeps
  don't scale and regress silently.

## Testing & verification (testing the testing)

- Seed checks, once per project: commit a fake AWS key on a branch (push protection
  fires?), add a known-vulnerable dep version locally (audit gate fails?), comment out
  one authz check (which test fails? - if none, the matrix has a hole).
- CI dashboard shows the security jobs green *and present* - a deleted workflow fails
  nothing.
- Track one number: security TODOs/suppressions in code (`grep` for `semgrep-ignore`,
  `TODO(sec)`) - it should trend to zero, and each has a justification.

## Trade-offs

- **Test writing time vs coverage:** the negative matrix costs roughly 20% extra test
  effort per feature and catches the #1 bug class (authz) forever - the best trade in
  this repository. Full DAST/fuzzing infrastructure at solo scale is a worse trade -
  take ZAP-baseline-level and move on.
- **Strict CI gates vs velocity:** a red build on a transitive advisory you can't fix
  today is friction; prefer gates on *prod, fixable, high+* issues with an explicit
  snooze mechanism (documented, expiring) over disabling gates.
- **Semgrep vs CodeQL:** Semgrep = faster, easier rules, fine default; CodeQL = deeper
  dataflow, heavier. Either; both is rarely needed at this scale.

## When this is / isn't necessary

- Layers 1–2: every project, from the first feature - they are cheap and compound.
- Layer 3: from first real users.
- Layer 4: at revenue + sensitive data, or when customers require it.
- A hobby tool with no users and no secrets can stop at layer 1.

## Sources

- OWASP Web Security Testing Guide - https://owasp.org/www-project-web-security-testing-guide/
- OWASP ASVS (as the checklist source for what to verify) - https://owasp.org/www-project-application-security-verification-standard/
- Semgrep - https://semgrep.dev/ · CodeQL - https://codeql.github.com/ · OWASP ZAP - https://www.zaproxy.org/
- NIST SSDF (SP 800-218), PW.7/PW.8 (testing practices) - https://csrc.nist.gov/pubs/sp/800/218/final
- security.txt (RFC 9116) - https://securitytxt.org/
