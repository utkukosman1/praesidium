# Incident Response Process

The lifecycle every incident follows. [EMERGENCY.md](EMERGENCY.md) fast-paths steps 1–2;
[playbooks](playbooks/) supply scenario-specific detail for steps 2–4. Keep the
timestamped log running throughout - it is the backbone of steps 5–7.

## 1. Detect & triage

Incidents arrive as: an alert (billing, error tracker, secret scanning), a provider email,
a user report, a researcher email, or a bad feeling while reading logs. First actions:

- Log the time of **awareness** (legal clocks key off it) and the raw signal
  (screenshot/copy).
- Assign severity (SEV-1/2/3 per [README](README.md#severity-decide-early-adjust-freely));
  re-assign freely as you learn.
- Beware the false-negative instinct: "probably a glitch" is how breaches go unnoticed
  for months. Spend the 15 minutes to check.

## 2. Contain

Goal: the attacker's current access ends; nothing else gets worse. Per the playbook:
revoke credentials, sign out sessions, isolate machines (never destroy), disable
features/flags, block egress. Containment rules of thumb:

- Prefer **revocation** (kills access) over **patching** (kills one path in).
- Order by blast radius: email/password manager → cloud+registrar+GitHub → app
  credentials → individual features.
- Downtime is an acceptable cost at SEV-1. A status page line ("investigating an issue")
  buys calm time; details come later.

## 3. Assess scope

The question that decides everything downstream: **what could the attacker see or do,
and what did they actually see or do, over what window?**

- Establish the window: first plausible exposure → confirmed containment.
- Enumerate what the compromised thing could reach (this is why credentials are scoped -
  [secrets-management](../standards/secrets-management.md)): which data classes
  ([privacy-data-protection](../standards/privacy-data-protection.md) table in the
  project's `SECURITY.md`), which actions, which other systems (pivot paths).
- Mine the logs for the window ([logging-monitoring](../standards/logging-monitoring.md)):
  access by the compromised principal, authz denials, unusual queries/exports, tool
  calls, sign-ins (IPs/devices), provider audit logs (GitHub security log, cloud
  CloudTrail-equivalents, DB logs).
- Output, written down: *affected systems / affected data (and whose) / evidence of
  actual access vs mere exposure / confidence level*. Where logs can't distinguish,
  **assume accessed** - "we can't rule it out" is treated as "yes" for user notification.

## 4. Remediate

Close the root cause, not just the symptom:

- Fix the vulnerability/misconfiguration that allowed it (reviewed change, not panic
  push; add the regression test per [security-testing](../standards/security-testing.md)).
- Hunt persistence where applicable (new SSH keys/OAuth grants/API keys/webhooks/
  forwarding rules/deploy keys the attacker may have added - each playbook lists its
  spots). An attacker's first move is making a second door.
- Rotate everything the compromised element *could* have exposed, not just what you
  proved it did.

## 5. Recover & verify

- Restore service from known-good state (clean rebuild for compromised machines; verified
  backups for damaged data - [database-security](../standards/database-security.md)).
- Verify containment held: monitor the relevant logs/alerts at elevated attention for
  1–2 weeks (failed logins, new-key creation, billing, the fixed endpoint). Attackers
  retry with what they learned.
- Verify the fix: re-run the attack yourself; confirm it fails.

## 6. Communicate

- **Users:** if their data was exposed or their security depends on acting (password
  resets), notify - promptly, plainly, no euphemisms. Full guidance incl. what a notice
  must contain: [user-data-exposure playbook](playbooks/user-data-exposure.md).
- **Authorities:** GDPR-class regimes require notifying the supervisory authority within
  **72h of awareness** when personal-data breach risk exists (the playbook covers
  thresholds and content). Log why you did or didn't notify.
- **Providers:** report abuse of/through their platform (compromised account, malicious
  package) - they can act at scales you can't.
- **Public/status page:** match the honesty of the user notice; never contradict it.

## 7. Post-incident review

Within a week, ~an hour, written into the incident log file (which gets kept -
*sans* any sensitive data - as a `reference` record):

1. **Timeline** - from first exposure through detection (note the detection gap) to
   containment.
2. **Root cause** - the honest one. "I pasted the key in the prompt" is a *system*
   failure (no pre-commit scan, over-broad key), not a character flaw. Blameless
   applies to yourself too; self-flagellation produces worse analysis than curiosity.
3. **What worked / what was missing** - which controls, logs, and preparations paid off;
   which playbook steps confused you.
4. **The mandatory outcome:** at least one concrete change to this repository - a
   standard requirement, a checklist item, a playbook fix - plus its implementation in
   affected projects. Near-misses (SEV-3) produce the same outcome at zero cost; they
   are the cheapest security budget you will ever get.
