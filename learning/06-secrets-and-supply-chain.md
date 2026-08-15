# 06 - Secrets & the Supply Chain

> Two trust problems that define modern development: the credentials your code needs
> (and leaks), and the strangers' code your product is mostly made of. Rules live in
> [secrets-management](../standards/secrets-management.md) and
> [cicd-supply-chain](../standards/cicd-supply-chain.md).

## Secrets - why leaks are the solo founder's #1 incident

### What is it?

A secret is a credential whose *possession is the exploit*: API keys, DB passwords,
signing keys, tokens. Unlike a vulnerability, abusing a leaked secret requires zero
skill - which is why the hunt for them is fully industrialized.

### Why does it matter? - the speed you're up against

Bots monitor the **public GitHub event stream in real time**: a key in a public commit
is typically found in *under a minute* and abused within minutes - researchers planting
canary AWS keys measure time-to-first-use in single-digit minutes. The economics are
boring and robust: your AWS key mines crypto on your bill, your SMTP key sends spam,
your LLM key gets resold. Nobody targeted *you*; you matched a regex.

### What can go wrong? - the leak paths, ranked by realism

1. **Git**, in all its forms - committed directly; committed then deleted (**history
   keeps it forever** - `git log -p` finds it; deletion-without-rotation is the classic
   false remediation); private repo made public later; `.env` never ignored.
2. **Client-side code** - "hidden" keys in frontend bundles, mobile binaries,
   `NEXT_PUBLIC_` mistakes. If the client has it, everyone has it.
3. **Logs & error trackers** - `console.log(req.body)`, stack traces with env dumps,
   CI debug output ([logging-monitoring](../standards/logging-monitoring.md) redaction
   exists for this).
4. **Chats, issues, screenshots, AI prompts** - anywhere text goes, keys follow.
5. **Your machine** - infostealer malware harvesting `~/.aws`, browser passwords,
   `.npmrc` ([compromised-account](../incident-response/playbooks/compromised-account.md)).

### How do we protect?

Layered, per the [standard](../standards/secrets-management.md): keep them *out of
code* (secret managers, env injection, fail-fast config); make leaks *hard* (gitignore
before first commit, push protection + gitleaks pre-commit - machines catch what
discipline misses); make leaks *small* (least-privilege scoping, per-consumer keys,
short-lived credentials - a leaked read-only key is an incident, a leaked admin key is
a company event); make leaks *survivable* (rotation you've actually drilled).

### How do we verify / what if it fails?

Verify with seeded tests (commit a fake key → push protection fires), bundle greps at
pre-launch, and the rotation drill. Failure = the
[leaked-credentials playbook](../incident-response/playbooks/leaked-credentials.md),
whose first line is the entire philosophy: **exposure equals compromise; rotate, never
rationalize.** ("It was only public for a minute" - see the speed section above.)

## The supply chain - trusting strangers at scale

### What is it?

`npm install anything` executes a stranger's code on your machine - immediately
(install scripts), in CI (with your secrets in env), in production, or in your users'
browsers. A typical app: dozens of direct dependencies, *hundreds* transitively. Each
one is a person or account that can be compromised, bought, or bored. That's the supply
chain: **your security posture includes every maintainer's password hygiene.**

### Why does it matter?

Attack economics again, from the attacker's side: compromising one popular package
compromises *everyone downstream* simultaneously - the best force multiplier in
offensive security. Real pattern, repeatedly: maintainer's account phished → malicious
patch version published → every CI that auto-installed it within hours had its env vars
(= all its secrets) exfiltrated. The npm ecosystem's install scripts make it immediate;
the xz backdoor showed the patient version (years of social engineering to backdoor a
compression library feeding SSH).

### What can go wrong? - your realistic exposures

- **A dependency turns malicious** (hijack or malice) → it runs where you run: harvest
  of CI secrets, laptop credentials, prod env - see the speed of the leak section,
  because that's what it becomes.
- **Typosquats / hallucinated names** - `lodahs`, `python-dotenv` vs `dotenv-python`;
  AI agents confidently inventing plausible package names that squatters pre-register.
  One `npm install` of the wrong string = attacker code executed.
- **Known vulnerabilities age in** - not malice, entropy: the framework version you
  pinned in 2024 accumulates CVEs; attackers scan for the laggards.
- **The pipeline itself** - CI runs whatever the repo says with whatever secrets it
  holds: a malicious PR + careless workflow config (`pull_request_target`), or a
  mutable third-party action re-tagged malicious, is code execution with deploy keys.

### How do we protect?

The [standard](../standards/cicd-supply-chain.md)'s stack, as principles: **fewer
dependencies** (every removal is attack surface deleted - the only control with
negative cost); **exact, locked versions** (lockfiles = you run what you audited, and
incident scoping becomes "grep the lockfile history" -
[dependency-compromise playbook](../incident-response/playbooks/dependency-compromise.md));
**verified additions** (exact name, maintained, needed - 60 seconds that defeats the
entire typosquat class); **fast patching** (automated alerts + prompt merges, because
the window between CVE publication and mass exploitation keeps shrinking); **contained
blast radius** (install scripts off, CI credentials scoped and short-lived - assume a
dependency *will* go bad and pre-decide what it gets).

### How do we verify / what if it fails?

Verify: lockfile discipline enforced in CI, audit gates that demonstrably fail on
seeded vulnerabilities, workflow configs greppable-clean
([security-testing](../standards/security-testing.md)). Failure = the
[dependency-compromise playbook](../incident-response/playbooks/dependency-compromise.md):
the mental model is *an intruder ran code in every environment that installed it* -
freeze, evict, rotate everything reachable, then read what the malware actually did.

## The common thread

Both halves of this module are the same lesson [module 1](01-security-mindset.md)
taught: **trust is the attack surface.** Secrets are trust tokens - mint them narrow,
watch where they travel, revoke them fast. Dependencies are trust grants - issue them
sparingly, pin them exactly, assume any one can betray you. The controls are cheap
because they're mostly *decisions* (scope, pin, verify, alert) rather than machinery -
which is why the [kickoff checklist](../checklists/project-kickoff.md) can demand them
all on day one.

## Further reading

- GitHub secret scanning / push protection docs - https://docs.github.com/en/code-security/secret-scanning
- The xz backdoor post-mortems (2024) - the deepest supply-chain case study yet
- SLSA framework (the maturity path, when you outgrow this module) - https://slsa.dev/
- Socket.dev research blog - ongoing npm/PyPI malware analysis, grounding for the threat claims here
