# 09 - Incident Response from First Principles

> Why prepared mediocrity beats improvised brilliance, what evidence actually is, and
> how to tell users bad news. The operational system this module explains lives in
> [incident-response/](../incident-response/README.md) - this is why it's shaped the
> way it is.

## Why preparation beats reaction

**What is it?** Incident response is the discipline of having already decided - while
calm - what you'll do when something breaks, so the 2am version of you executes
instead of designs.

**Why does it matter?** Three facts about incidents compound against improvisation:

1. **Stress makes you measurably worse.** Adrenaline narrows attention, degrades memory
   (hence the timestamped log - [EMERGENCY.md step 0](../incident-response/EMERGENCY.md)
   - because you *will* misremember the order you did things), and biases toward
   dramatic action (wiping the server that held all the evidence) over correct action
   (isolating it).
2. **Early minutes are worth hours later.** A credential revoked at minute 5 versus
   hour 5 can be the difference between a near-miss and a breach notification - leaked
   keys get used in minutes ([module 6](06-secrets-and-supply-chain.md)). Prepared =
   knowing *where the revoke button is* without searching, which is literally a
   checklist item ([pre-launch](../checklists/pre-launch.md): the 2am list, the
   rotation drill).
3. **Some clocks are legal.** GDPR-class 72-hour authority notification runs from
   *awareness*, not from when you finish investigating. Decisions about notification
   thresholds are far better made from a playbook written calmly than derived
   from a panicked search.

**What can go wrong?** The characteristic *response* failures (distinct from the
incident itself): rationalizing signals away ("probably a glitch" - the average breach
goes months undetected because every early sign got explained away); destroying
evidence via cleanup instinct; tipping off an interactive attacker with partial
lockouts (they still have another door - order matters, biggest blast radius first);
notifying nobody out of shame (converting an incident into a scandal-with-coverup);
fixing the symptom and never the class.

**How do we protect?** By making the response system's parts *pre-exist*: severity
levels decided in advance (so "how bad is this?" is classification, not philosophy),
playbooks per scenario in symptom→action order, drills (the yearly tabletop and the
rotation/restore tests - an unrehearsed procedure is a rumor), and detection wired to
find you ([logging-monitoring](../standards/logging-monitoring.md): the difference
between incident response and archaeology is whether logs existed).

**How do we verify / what if it fails?** Verify by drilling: walk one playbook
annually as if real; time the rotation drill; restore a backup. Response-failure
itself gets caught by the [post-incident review](../incident-response/ir-process.md#7-post-incident-review) -
which reviews the *response* as well as the incident ("what confused me?" is a
required question precisely because it debugs the playbooks).

## Evidence - what it is and why you preserve before you understand

Evidence is anything that answers, later and credibly: *what happened, when, to what
scope?* Logs (copied out before rotation eats them), screenshots-before-changing,
provider audit trails, disk snapshots, the lockfile history, your own timestamped
action log.

Two principles the playbooks encode:

- **Containment first, evidence second, understanding third.** Never delay revocation
  to investigate - but *isolate rather than destroy* (the compromised server gets
  firewalled, not terminated; [server-compromise](../incident-response/playbooks/server-compromise.md))
  because scope questions come next and they need the artifacts.
- **Absence of evidence ≠ evidence of absence.** "No logs show access" means little if
  logs couldn't have shown it. Hence the honest scoping rule
  ([ir-process §3](../incident-response/ir-process.md#3-assess-scope)): where you
  can't rule access out, you assume it - for notification purposes, "we can't rule it
  out" *is* the finding. This asymmetry is also the argument for logging investment:
  every gap in visibility becomes a worst-case assumption you must act on.

## Communication - the counterintuitive part

The instinct is silence-until-certain and minimization. The correct play is nearly the
opposite, and it's not (only) ethics - it's strategy:

- **Users forgive incidents; they don't forgive discovery.** Learning of the breach
  from you, promptly and plainly, preserves trust; learning of it from a
  journalist/researcher/attacker destroys it and adds "coverup" to the story.
- **Precision is the kindness.** "Your email and name were exposed; passwords were not"
  lets users act proportionately. Vagueness ("some data may have been affected")
  maximizes both panic and legal exposure. This is why scope assessment precedes
  notification, and why the [notice template](../incident-response/playbooks/user-data-exposure.md)
  demands exact fields, concrete user actions, and zero euphemism.
- **Phased honesty beats delayed completeness.** "Here's what we know now, more
  follows" is legitimate (and how the 72-hour clock is survivable); silence until the
  full picture is not.
- **Your breach notice is a phishing template** the moment it's sent - attackers
  imitate it to harvest the very users you warned. Send from your real domain, no
  login links, tell users to navigate directly. (A detail nobody improvises correctly
  at 2am - which is the module's thesis again.)

## The feedback loop - where incidents earn their cost

The final stage is the one that compounds: every incident and near-miss ends in a
blameless review whose mandatory output is **a change to the system** - a standard
tightened, a checklist line added, a playbook fixed
([ir-process §7](../incident-response/ir-process.md#7-post-incident-review)).
Blameless isn't kindness; it's engineering: "I was careless" predicts nothing and
fixes nothing, while "no pre-commit hook existed to catch it" hands you the patch.
Near-misses matter most of all - they're full-fidelity lessons at zero damage, and
[SEV-3s get reviews](../incident-response/README.md#severity-decide-early-adjust-freely)
for exactly that reason. Run the loop for a few years and the repository converges on
defenses against *your actual* failure modes - which no amount of reading someone
else's best practices can produce.

## Further reading

- PagerDuty Incident Response guide (team-scale, but the philosophy transfers) - https://response.pagerduty.com/
- NIST SP 800-61r3 (Incident Response Recommendations) - https://csrc.nist.gov/pubs/sp/800/61/r3/final
- Post-mortem culture: the SRE book's chapter on blameless post-mortems - https://sre.google/sre-book/postmortem-culture/
- Troy Hunt's breach-disclosure write-ups - worked examples of the communication section, good and bad
