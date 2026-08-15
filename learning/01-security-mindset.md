# 01 - The Security Mindset

> The one module that isn't about technology. Security engineering is a way of thinking
> about systems: not "does it work?" but "how does it break, who breaks it, and what
> does breaking it cost?" Everything else in this repository is this module applied.

## Thinking in assets, threats, and risk

### What is it?

Three questions that turn vague worry into an engineering problem:

- **Assets** - what do I have that someone could want, or whose loss would hurt me?
  Not just data: user trust, your provider accounts, your compute (miners want it),
  your email-sending reputation (spammers want it), your AI agent's capabilities.
- **Threats** - who plausibly acts against those assets, and how? For a solo founder
  the honest list is: automated scanners and bots (99% of what you'll face), credential
  stuffers, opportunists who stumble on a leaked key or open database, curious users
  poking at your API, and occasionally a motivated individual (angry user, competitor,
  scammer targeting your users). Nation states are not on your list; pretending they
  are leads to defending the wrong things.
- **Risk** - likelihood × impact, per threat-asset pair. This is how you rank. A
  low-skill attack against your crown jewels (credential stuffing → user accounts)
  outranks a sophisticated attack against something replaceable.

### Why does it matter?

Because security effort is finite - spectacularly so for one person - and *unranked*
effort defaults to defending whatever you read about last. The asset/threat/risk frame
is what lets the [threat modeling method](../methodology/threat-modeling.md) fit in an
afternoon and still be right about what matters.

### What can go wrong?

Two symmetric failures. **Under-modeling:** never asking the questions, so the service
ships with the database open because no one wrote "database" on an asset list.
**Misallocated modeling:** hardening against movie plots (quantum! zero-days!) while
the actual attacker population - bots trying `admin/admin` - walks in. Both come from
skipping the ranking step.

### How do we protect / verify / what if it fails?

Protection is the [threat model](../methodology/threat-modeling.md) itself, revisited on
triggers. Verification is asking, for each control you build, "which ranked threat does
this counter?" - the over-engineering test from
[security-architecture](../methodology/security-architecture.md). Failure looks like a
surprise: an incident from a direction you never listed. The
[post-incident review](../incident-response/ir-process.md#7-post-incident-review) then
feeds the surprise back into the model - the system is self-correcting if you run the
loop.

## Trust boundaries

### What is it?

A line in your system where the level of trust changes: browser→server, server→database,
your code→a dependency, user content→an LLM prompt. Inside a boundary you (mostly)
believe data; at a crossing, you don't. "Validate input, encode output" is boundary
crossing discipline; so is authentication (a trust upgrade ceremony) and so is
[AGENTS.md](../AGENTS.md) rule 6.

### Why does it matter?

Because *attacks are almost always boundary crossings*: the attacker's data crossing
into a trusted context (injection), or the attacker crossing into a trusted identity
(account takeover). Draw the boundaries and you've drawn the map of where bugs matter.

### What can go wrong?

Invisible boundaries. The classic modern examples: treating a webhook as trusted because
it's "server-to-server" (it's internet input); treating an LLM's output as your code's
output (it's derived from attacker-influenceable input -
[module 8](08-ai-security.md)); treating a dependency as "my code" (it's a third party
with commit access - [module 6](06-secrets-and-supply-chain.md)).

### How do we protect / verify / what if it fails?

Every standard in this repo is a boundary discipline for one crossing type. Verify by
walking your data-flow diagram asking "where does trust change, and what enforces the
change?" - that's [threat modeling step 1](../methodology/threat-modeling.md). Failure
means an attacker operating *inside* a trusted zone, which is why the next idea exists.

## Defense in depth, least privilege, fail closed

Three principles that all answer the same question: **what happens when a control fails?**
(It will. Software has bugs; that includes security software.)

- **Defense in depth:** two independent controls rarely fail together. Parameterized
  queries *and* a least-privilege DB user: the injection that slips past the first meets
  a role that can't `DROP TABLE`. Two or three layers, not ten -
  [security-architecture](../methodology/security-architecture.md) explains why more
  layers stop paying.
- **Least privilege:** every identity - you, the app, CI, an AI agent - gets the minimum
  it needs, so *compromise of a part is not compromise of the whole*. This is the single
  most load-bearing principle in the repository; it's why
  [secrets are scoped](../standards/secrets-management.md), why
  [agents get narrow tools](../standards/ai-llm-security.md), and why incident playbooks
  keep asking "what could this credential reach?"
- **Fail closed:** when the permission check throws, deny. The alternative - fail open -
  means every bug in your security code is a bypass. Watch for it in code review: a
  `try/catch` around an authz check that logs and continues is a vulnerability.

Verification for all three is adversarial imagination applied to your own design:
"assume this control just failed - what does the attacker have?" If the answer is
"everything", you're one bug from a breach and need a layer or a narrower privilege.

## Security is not binary - and you can't prove a negative

"Is it secure?" is not a well-formed question; "is it secure *against these threats, at
this effort level, as far as we've verified*" is. This has practical consequences:

- You reduce and manage risk; you never eliminate it. Anyone (including an AI agent)
  claiming "this is now completely secure" is wrong - which is why
  [AGENTS.md](../AGENTS.md) rule 11 bans the claim.
- Absence of evidence of compromise is weak evidence of absence - this asymmetry drives
  incident scoping's "can't rule out = assume yes"
  ([ir-process](../incident-response/ir-process.md)).
- Perfect security would cost infinite effort; the [checklists](../checklists/)' MUST/
  SHOULD/NICE tiers are the honest response - an explicit statement of how much risk
  reduction is worth buying at each stage.

The mindset in one sentence: **think like the person breaking in, budget like the person
paying for defense, and design like the person who'll be debugging it during the
incident.**

## Further reading

- Adam Shostack, *Threat Modeling: Designing for Security* - the practical companion to this module
- Bruce Schneier, "The Security Mindset" essay - https://www.schneier.com/blog/archives/2008/03/the_security_mi_1.html
- Saltzer & Schroeder's design principles (1975, still the canon) - least privilege, fail-safe defaults, economy of mechanism
