# Playbook: Dependency Compromise

> **Open when:** a package you depend on (directly or transitively) is reported
> **malicious or compromised** - hijacked maintainer account, malicious version
> published, install-script malware, typosquat you actually installed. This is
> different from an ordinary CVE (a *bug* in an honest package - that's routine
> patching per [cicd-supply-chain](../../standards/cicd-supply-chain.md)); malicious
> code chose to run in your build/runtime, so treat it as an intrusion, not an update.

## Immediate (first hour)

1. **Log**: package, versions affected (from the advisory), where you heard.
2. **Am I actually affected?** Check the lockfile - the *exact* pinned version against
   the compromised versions/window:
   `npm ls <pkg>` / `npm why <pkg>` · `uv pip show <pkg>` + lockfile grep.
   Lockfiles + `npm ci` are what make this answerable in minutes - if the answer is
   "not the bad version, never installed in the window", downgrade to SEV-3, note the
   near-miss, done.
3. **If affected - freeze the pipeline:** stop deploys/CI runs so the malicious code
   stops executing with your secrets.
4. **Remove/pin away:** pin to a known-good version (or remove the package), rebuild
   from lockfile, redeploy clean.
5. **Assume exfiltration of everything the malicious code could reach** (most npm
   malware harvests env vars and credential files within seconds of running):
   - Ran in **CI** → every secret in that CI context → rotate
     ([leaked-credentials](leaked-credentials.md), per credential).
   - Ran on **your laptop** (install scripts!) → browser-stored passwords, SSH keys,
     `~/.aws`, `.npmrc`, cloud CLI tokens → rotate; malware-scan the machine
     ([compromised-account](compromised-account.md) device section if findings).
   - Ran in **production runtime** → runtime env secrets → rotate; treat the workload
     per [server-compromise](server-compromise.md) if the payload had remote-control
     behavior.
   - Ran in the **browser bundle** → users' data/sessions on your pages may be
     harvested → [user-data-exposure](user-data-exposure.md) applies.

## Investigate (same day)

- **What did this specific malware do?** Read the advisory/analysis (Socket, Snyk,
  GitHub advisory, the package's issue thread) - payloads vary from env-var theft to
  clipboard cryptojacking; scope your rotation to its actual behavior *plus margin*.
- **When did the bad version arrive?** Lockfile git history (`git log -p
  package-lock.json` / `uv.lock`) gives the exact install date → your exposure window.
- **Evidence of use:** outbound connections in CI logs, unusual build durations, new
  processes; for laptop exposure, the malware's known indicators.
- Check billing and audit logs on every provider whose keys were reachable (abuse
  follows harvest within hours–days).

## Remediate & prevent

- Confirm eviction: bad version absent from lockfile, `node_modules`/venv rebuilt from
  scratch (delete + reinstall from lockfile), built artifacts rebuilt (not just
  redeployed).
- Watch rotated-credential providers' logs for a week (harvested creds get sold and
  retried late).
- Prevention deltas per [cicd-supply-chain](../../standards/cicd-supply-chain.md), pick
  what was missing: install-scripts disabled with allowlist, lockfile discipline in CI,
  fewer/vetted dependencies, SHA-pinned actions, scoped short-lived CI credentials
  (OIDC) so the *next* compromise harvests nothing durable.
- If **your** published package or account was the compromised one: revoke publish
  tokens, yank versions, notify downstream users immediately and plainly, report to
  the registry.
- [Post-incident review](../ir-process.md#7-post-incident-review) - include "how fast
  did I learn about the advisory?"; if the answer was "late", fix the alert path
  (Dependabot alerts → email you read - [logging-monitoring](../../standards/logging-monitoring.md)).
