# Playbook: User Data Exposure (breach notification)

> **Open when:** personal data of your users was exposed - as the primary incident, or
> because another playbook's scoping concluded (or couldn't rule out) that user data was
> accessed. This playbook owns the part the others don't: **duties to other people** -
> users, and possibly regulators. It runs *alongside* the technical playbook, not after
> it.
> **Clock:** GDPR-class regimes require notifying the supervisory authority within
> **72 hours of becoming aware**, when the breach risks people's rights. The clock runs
> on *awareness*, not on finishing your investigation - you can notify in phases.

## Immediate

1. Containment belongs to the technical playbook you came from - confirm it's done.
2. **Log the awareness timestamp** explicitly (starts the 72h clock).
3. Freeze relevant logs/exports *now* (before rotation windows eat them) - scope
   answers depend on them.

## Scope: the four questions to answer in writing

(Sources: the incident's log-mining + the project `SECURITY.md` classification table -
this is the moment that table was built for.)

1. **Whose** data - which users, how many, which jurisdictions (EU users trigger
   GDPR-class duties regardless of your location)?
2. **What** data - exact fields, mapped to classes. "Emails + names" ≠ "emails +
   password hashes" ≠ "invoices". Precision here determines everything below.
3. **Exposed or accessed?** Evidence of retrieval vs mere reachability. Where logs
   can't distinguish, **treat as accessed** - both ethically and because "we cannot
   rule out" is the legally accurate phrase.
4. **What can an attacker *do* with it** - the risk assessment that drives
   notification decisions: password hashes → credential attacks (force resets);
   emails → phishing against your users; personal content → privacy harm; tokens for
   other services → those services ([leaked-credentials](leaked-credentials.md)).

## Decide notifications

- **Supervisory authority** (GDPR-class): notify within 72h **unless** the breach is
  unlikely to risk individuals (e.g. strongly-encrypted data, key not exposed; or
  contained before any plausible access). When skipping: write the justification down -
  you must be able to defend it. When unsure: notify; over-notification is safe,
  under-notification is a violation. Phased is fine ("initial notification, details
  to follow").
- **Users:** notify without undue delay when there's meaningful risk to them, and
  *always* when they must act (reset passwords, watch for phishing, rotate their own
  keys you stored). Even below legal thresholds, weigh trust: users forgive incidents
  handled honestly; they don't forgive discovering it elsewhere.
- **Others:** payment providers (card data scope - also triggers their contractual
  process), affected integration partners, your insurer if you have cyber cover.

## Writing the user notice

Plain language, no euphemism ("an incident involving unauthorized access to…", not
"we take security seriously"). Must contain:

1. **What happened** - one honest paragraph, dated.
2. **What of *your* data was involved** - the exact fields; per-user precision if you
   can segment (only notify those affected - another reason scoping precision pays).
3. **What we've done** - contained, rotated, fixed; resist over-promising.
4. **What you should do** - concrete: "reset your password (we've forced this)",
   "beware emails claiming to be us - we'll never ask for your password", "rotate the
   API key you configured".
5. **How to reach me** - a real channel you'll answer.

Send from your normal domain (a breach notice is a phishing template - make yours
verifiable: no login links, tell users to navigate directly). Post the same substance
on your status page/blog so the email can point somewhere canonical.

## Aftermath

- Answer follow-ups personally and quickly - this fortnight of support *is* the
  reputation repair.
- Watch for secondary abuse: phishing waves against notified users, credential
  stuffing with exposed emails ([logging-monitoring](../../standards/logging-monitoring.md)
  auth-failure signals).
- Keep the full incident record (timeline, scope analysis, notification decisions +
  justifications, copies of notices) - authorities can ask later; so can enterprise
  customers' questionnaires.
- [Post-incident review](../ir-process.md#7-post-incident-review) with one extra
  question: **"which data did we hold that we didn't need?"** - minimization
  ([privacy-data-protection](../../standards/privacy-data-protection.md)) is the only
  control that shrinks the *next* notification list.
