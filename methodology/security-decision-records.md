# Security Decision Records (SDRs)

> **Purpose:** a lightweight way to write down security decisions so that six months from
> now, you (or an AI agent) know *why* the code is the way it is - and under what
> conditions the decision should be revisited.
> **Template:** [templates/SECURITY-DECISION.md](../templates/SECURITY-DECISION.md), copied
> into the project as `security-decisions/NNN-short-title.md`.

SDRs are the governance model of this whole system, and deliberately its only one:
**standards are the default; deviations require a record; records have revisit
conditions.** That single rule replaces security committees, approval workflows, and
policy documents.

## When to write one

Write an SDR when a decision is any of:

- **A deviation from a central standard.** ("We allow HTTP basic auth on the internal
  metrics endpoint, contrary to authentication.md.") This is the mandatory case - an
  un-recorded deviation is a bug, not a decision.
- **An accepted risk** from the [threat model](threat-modeling.md). ("No rate limiting on
  the contact form until spam actually appears.")
- **Expensive to reverse.** Tenancy model, auth provider, where secrets live.
- **Contested** - you seriously considered two options and the loser had real merit. The
  record stops you from re-litigating it every quarter.

Do **not** write SDRs for: choices that simply follow a standard, reversible
implementation details, or anything an agent/you would re-derive in five minutes. A
project with forty SDRs has a process problem; expect 3–10 for a typical product.

## When an AI agent is involved

Agents are instructed ([AGENTS.md](../AGENTS.md) rule 9) to explain non-obvious security
choices. When an agent proposes deviating from a standard, the flow is:

1. Agent flags the conflict and proposes options - it does **not** silently deviate.
2. You decide.
3. The decision gets an SDR (the agent can draft it from the template).
4. The SDR is referenced from the project's `SECURITY.md` exceptions list, which agents
   read - so future sessions won't "fix" the deviation back or treat it as an oversight.

## Anatomy of a record

The [template](../templates/SECURITY-DECISION.md) has these fields - the two that make an
SDR different from a generic ADR are **highlighted**:

- **ID and title** - `003-no-rate-limit-on-contact-form`
- **Status** - proposed / accepted / superseded by NNN / expired
- **Context** - the situation and the threat(s) involved, with a threat-model reference
- **Options considered** - 2–3, one line each, with the security trade-off of each
- **Decision** - what was chosen and the reasoning
- **Consequences & residual risk** - what you are now exposed to; be honest here, this
  line is what you'll read during an incident
- **Revisit when** - a concrete, observable trigger: a date, a user count, a data class,
  a feature ("when we store payment data"). *Every accepted risk expires; this field is
  mandatory.*

## Reviewing records

- The [production checklist](../checklists/production.md) includes scanning SDRs for
  tripped revisit conditions - that's the enforcement mechanism.
- When a revisit trigger fires: re-decide. Either the risk is now mitigated (close the
  SDR, do the work) or re-accepted with a new trigger (update the record). Never let a
  tripped trigger sit.
- During an incident, `security-decisions/` is one of the first places to look: the
  answer to "why was this possible?" is often an accepted risk whose revisit condition
  quietly tripped.

## Sources

- Architecture Decision Records (Michael Nygard) - https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions
- ADR organization patterns - https://adr.github.io/
