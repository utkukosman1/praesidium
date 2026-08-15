# 🚨 EMERGENCY CARD - read top to bottom, do in order

> You suspect a security incident. Breathe. You have procedures. Nothing here requires
> brilliance - only order. Most incidents look worse in minute one than they are.

## 0. Start the log (60 seconds)

Open a scratch file. Write the time (UTC) and what you saw. Keep adding one line per
observation/action as you go. **Every step below gets a line.**

## 1. Stop active bleeding - only if actively burning (SEV-1)

Do the first line that matches; skip the rest:

- **Money being spent** (cloud/LLM bill climbing) → revoke the spending credential /
  hit the provider's key-revoke page *now*.
- **Data being taken / attacker interactive** → cut the access path: platform "pause
  app" / scale to zero / firewall-deny inbound. Downtime is acceptable. **Do not
  destroy the machine/instance - isolate it; it's evidence.**
- **AI agent misbehaving** → kill the feature flag / revoke the agent's credential.
- **Your account in someone else's hands** → provider's "sign out all sessions" +
  password change from a known-clean device.

Nothing actively burning? It's SEV-2/3 - continue calmly.

## 2. Identify the scenario → open the playbook (keep this file open too)

| It's about… | Playbook |
|---|---|
| A leaked key/token/password of yours | [leaked-credentials](playbooks/leaked-credentials.md) |
| An account of yours taken over | [compromised-account](playbooks/compromised-account.md) |
| Database/dump exposed | [database-exposure](playbooks/database-exposure.md) |
| Someone accessed data past your permissions | [unauthorized-access](playbooks/unauthorized-access.md) |
| A malicious dependency | [dependency-compromise](playbooks/dependency-compromise.md) |
| A server/workload you run is attacker-controlled | [server-compromise](playbooks/server-compromise.md) |
| Users' personal data exposed | [user-data-exposure](playbooks/user-data-exposure.md) |
| AI feature injected/abused | [ai-agent-abuse](playbooks/ai-agent-abuse.md) |

Unclear which? Pick the closest; playbooks cross-route.

## 3. While working the playbook - the four rules

1. **Revoke/rotate before investigating.** Exposure = compromised until proven otherwise.
2. **Preserve as you go:** screenshot before changing, copy logs *out* of systems that
   rotate them, note IDs (request IDs, IPs, key IDs). Don't wipe/rebuild anything yet.
3. **Change blast-radius order:** the email account and password manager outrank
   everything - if they're in doubt, secure them first (they reset all else).
4. **Don't push code fixes in panic.** Contain with revocation/isolation; code fixes
   come in remediation, reviewed.

## 4. When the playbook's containment steps are done

Continue in [ir-process.md](ir-process.md) from **step 3 (scope assessment)**: what was
accessed, for how long, whose data. If the answer includes *any user data* → open
[user-data-exposure](playbooks/user-data-exposure.md) **in addition** - it owns the
notification duties (incl. the 72-hour GDPR-class authority clock, which starts at
*awareness*).

## 5. Afterwards - mandatory, also for near-misses

Post-incident review per [ir-process.md §7](ir-process.md#7-post-incident-review),
within a week. One outcome required: **a change to a standard, checklist, or playbook in
this repository** so this class of incident gets smaller or impossible.

---
*The 2am list (consoles, registrar, status channel) is in the affected project's
`SECURITY.md`. Your rotation procedures were drilled at pre-launch - trust them.*
