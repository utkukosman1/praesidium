# Playbook: Compromised Account (yours)

> **Open when:** an account you own - email, GitHub, cloud/hosting, registrar, password
> manager, a SaaS console - shows takeover signs: password-changed emails you didn't
> trigger, unfamiliar sessions/sign-in alerts, settings changed, commits/deploys you
> didn't make, MFA prompts you didn't request (that's an attacker with your password -
> **never approve them**).

## Immediate (minutes)

1. **Log** what you saw, when.
2. **Work from a known-clean device** if you suspect your machine (see below); at
   minimum, a different browser profile.
3. **Blast-radius order** - secure in this sequence, because earlier ones reset later
   ones:
   1. **Password manager** (if in any doubt)
   2. **Primary email** (resets everything)
   3. Registrar/DNS, cloud/hosting, GitHub
   4. Everything else
4. For the affected account: **change password → revoke all sessions → check/reset MFA**
   (remove unfamiliar MFA methods and phone numbers the attacker may have added), from
   the provider's security page.
5. **Revoke derived access:** OAuth app grants, API tokens/PATs, app passwords, recovery
   codes (regenerate) - an attacker's first move is minting durable credentials that
   survive your password change.

## If it's the email account

Treat as SEV-1 regardless of visible damage: check **forwarding rules, filters, and
delegated access** (classic persistence: silently forwarding password-reset emails),
sent/trash for reset emails they triggered, then walk every important account that email
can reset and check *its* sessions.

## If your device might be compromised

(Infostealer malware is the most common source of session-token theft - password changes
don't evict stolen *cookies*, so "revoke all sessions" is the step that matters.)
Stop using the device for anything sensitive; run reputable AV/malware scan; if
confirmed, rebuild from scratch and rotate everything that device held (browser
passwords, SSH keys, cloud CLI tokens, `~/.aws`, `~/.config/gh`, `.npmrc`).

## Investigate (same day)

- Provider security/audit logs for the takeover window: sign-in IPs/devices, actions
  taken. GitHub: Settings → Security log (+ org audit log). Google: myaccount security
  events + last account activity. Cloud: CloudTrail-equivalents.
- **What did they do?** Look specifically for: new keys/tokens/service accounts, new
  OAuth grants, changed webhooks/deploy hooks, modified DNS records, force-pushes or
  new commits (verify recent commit signatures/emails), new collaborators, billing
  changes, data exports.
- Determine the entry: password reuse (check the password against HIBP), phishing page
  you recall, infostealer, SIM swap (carrier account check), leaked session.
- Anything they *could* have reached follows [ir-process §3](../ir-process.md#3-assess-scope):
  code → assume read (secrets in repos? → [leaked-credentials](leaked-credentials.md));
  infra → [server-compromise](server-compromise.md); user data →
  [user-data-exposure](user-data-exposure.md).

## Remediate & prevent

- Close the entry vector: unique passwords everywhere (manager-generated), passkey/TOTP
  MFA on every account in the [cloud-infrastructure](../../standards/cloud-infrastructure.md)
  "accounts that own everything" list - SMS factors removed where possible; carrier
  port-out PIN if SIM swap was plausible.
- Verify account **recovery paths** aren't the weak link: old phone numbers, secondary
  emails you no longer control.
- If attacker code/commits are possible: audit the repo history and CI runs from the
  window; treat any pipeline that ran as having exposed its secrets
  ([cicd-supply-chain](../../standards/cicd-supply-chain.md)).
- Report the takeover to the provider (dedicated recovery/abuse flows exist).
- [Post-incident review](../ir-process.md#7-post-incident-review): the durable fix is
  almost always "passkeys + manager + no reuse", plus alerting you skipped.
