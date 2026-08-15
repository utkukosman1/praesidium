<!-- TEMPLATE: copy into the project as security-decisions/NNN-short-title.md (e.g.
     003-no-rate-limit-on-contact-form.md). One decision per file. When to write one -
     and when not to - is defined in methodology/security-decision-records.md in the
     central repo. If this record approves a deviation from a central standard, also add
     a row to SECURITY.md §Exceptions pointing here. -->

# SDR-<NNN>: <short title>

- **Status:** <proposed | accepted | superseded by SDR-NNN | expired>
- **Date:** <date>
- **Threat model reference:** <T# from THREAT-MODEL.md, or "n/a">
- **Deviates from central standard:** <standards/<file>.md §<section>, or "no">

## Context

<!-- 2–5 sentences: the situation, the constraint, the threat involved. Written so that
     a reader with no memory of the moment understands why this came up. -->

## Options considered

<!-- 2–3 options, one line each, with each option's security trade-off. -->

1. <option> - <security trade-off>
2. <option> - <security trade-off>

## Decision

<!-- What was chosen and the essential reasoning. -->

## Consequences and residual risk

<!-- What are we now exposed to? Be blunt - this line gets read during incidents. -->

## Revisit when

<!-- MANDATORY and concrete: a date, a metric, an event. "Revisit when we store payment
     data", "when users > 500", "on 2027-03-01", "if the contact form receives spam".
     The production checklist scans these triggers; a tripped trigger must be re-decided. -->

- <trigger>
