# Incident Response - How This System Works

Security incidents happen to careful people too. This directory exists so that when one
happens to you, you execute a procedure instead of improvising under adrenaline. It is
sized for **one person** - no war rooms, no roles to assign, just ordered steps.

## The three layers

1. **[EMERGENCY.md](EMERGENCY.md)** - the one-page card. Open it *first*, the moment you
   suspect an incident. It stabilizes you, contains the bleeding, and routes you to the
   right playbook. Read it once now, calmly, before you ever need it (the
   [pre-launch checklist](../checklists/pre-launch.md) makes you).
2. **[ir-process.md](ir-process.md)** - the full lifecycle every incident follows:
   contain → assess → remediate → recover → verify → communicate → review. Playbooks
   plug scenario-specific steps into this skeleton.
3. **[playbooks/](playbooks/)** - one file per scenario, in symptom → action order:

| Playbook | Open when |
|---|---|
| [leaked-credentials.md](playbooks/leaked-credentials.md) | A key/token/password of *yours* got exposed (git, logs, paste, prompt) |
| [compromised-account.md](playbooks/compromised-account.md) | An account you own (GitHub, cloud, email, registrar) shows signs of takeover |
| [database-exposure.md](playbooks/database-exposure.md) | DB reachable when it shouldn't be, or dump/backup exposed |
| [unauthorized-access.md](playbooks/unauthorized-access.md) | Someone accessed app data/functions past your authz (IDOR exploited, admin reached) |
| [dependency-compromise.md](playbooks/dependency-compromise.md) | A package you use was malicious/compromised |
| [server-compromise.md](playbooks/server-compromise.md) | A machine/workload you run is attacker-controlled |
| [user-data-exposure.md](playbooks/user-data-exposure.md) | Personal data of users was exposed - **also open this whenever any other playbook confirms user data was touched** |
| [ai-agent-abuse.md](playbooks/ai-agent-abuse.md) | An AI feature was injected/abused into unintended actions or disclosure |

Incidents chain: a leaked credential becomes unauthorized access becomes user-data
exposure. Follow the current playbook to its end; each tells you which one to open next
if scope grows.

## Severity: decide early, adjust freely

- **SEV-1 - active harm:** attacker currently has access, data is being taken, money is
  being spent, or users are exposed *right now*. Drop everything including the launch,
  the demo, the customer call. Containment beats everything.
- **SEV-2 - exposure without confirmed abuse:** a key leaked but no misuse visible; a
  bucket was public but access logs look clean. Act within hours, same day. Most solo
  incidents live here - treat them fully (exposure = compromise until proven otherwise),
  but you may breathe.
- **SEV-3 - near-miss / hardening failure:** push protection caught the key; the report
  came from a friendly researcher; the vulnerable path wasn't reachable. Fix within
  days, and *still* run a [post-incident review](ir-process.md#7-post-incident-review)
  - near-misses are free lessons.

## Principles under pressure

- **Containment before understanding.** Revoke first, investigate second. A rotated key
  that turns out to have been safe costs minutes; the reverse costs everything.
- **Preserve evidence as you go** - but never *instead of* containing. Screenshots and
  copied logs while you work; the [process doc](ir-process.md) says what to grab.
- **Write a timestamped log** in a scratch file from the first minute (`what I saw`,
  `what I did`, `when`). Your memory under adrenaline is worse than you think, and the
  review, user communication, and any legal obligations all depend on this record.
- **Don't tip off the attacker prematurely** in interactive compromises (kicking them
  from one door while others are open) - the playbooks order revocations accordingly.
- **Honesty beats optics.** If user data was exposed, users hear it from you, promptly
  and plainly ([user-data-exposure](playbooks/user-data-exposure.md) covers how and,
  where GDPR-class law applies, the 72-hour authority clock).

## What makes this work when it matters

The playbooks assume things that only exist if you prepared them - all enforced by the
[pre-launch](../checklists/pre-launch.md) and [production](../checklists/production.md)
checklists: a rotation procedure you've actually run once, backups you've restored once,
logs that can answer "what did this credential access?"
([logging-monitoring](../standards/logging-monitoring.md)), the 2am console list in each
project's `SECURITY.md`, and a yearly 30-minute tabletop walk of one playbook. Do those,
and every playbook here gets 10× faster.

After every incident and near-miss: the review's "what would have prevented this" answer
becomes an update to a standard or checklist in this repository -
[README §Maintaining](../README.md#maintaining-this-repository). That loop is how this
repo earns its keep.
