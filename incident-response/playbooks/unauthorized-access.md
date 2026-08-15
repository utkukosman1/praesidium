# Playbook: Unauthorized Access (through the app)

> **Open when:** someone accessed data or functions past your authorization - an IDOR
> being exploited (sequential object fetches in logs), a user reaching admin functions,
> a tenant reading another tenant's data, a researcher reporting "I could see other
> people's records", or a user reporting data in their account that isn't theirs.
> This playbook is about access *through application logic*; stolen credentials →
> [leaked-credentials](leaked-credentials.md) / [compromised-account](compromised-account.md);
> attacker on the machine → [server-compromise](server-compromise.md).

## Immediate (minutes–hour)

1. **Log** the report/observation verbatim; if a researcher/user reported it, thank
   them, ask for reproduction details, and ask them to delete anything they pulled -
   politely; they're doing you a favor.
2. **Reproduce quickly** (two-browser method from the
   [security-review checklist](../../checklists/security-review.md)) to confirm and
   understand the exact hole.
3. **Contain proportionally:**
   - Narrow hole, low traffic → ship the authz fix immediately (this is the rare case
     where the fix *is* the containment - keep it minimal and reviewed).
   - Fix needs time → disable the affected endpoint/feature (404/feature-flag). A
     missing feature beats an open one.
   - Actively exploited at volume → also block the abusing account(s)/IP(s) - knowing
     they may return differently; blocking is a speed bump, not the fix.

## Investigate (same day)

- **How long was the hole live?** Git history of the vulnerable code answers this.
- **Was it exploited beyond the reporter?** Log-mine the whole window
  ([logging-monitoring](../../standards/logging-monitoring.md)): the exploit has a
  *shape* - object IDs accessed with the wrong principal, sequential ID walks, 403/404
  bursts followed by 200s, one account touching many tenants. Write the query, save
  the results as evidence.
- **Exactly what was reachable?** Enumerate what the hole exposed (fields, not just
  tables - was it full records or names only?) and map to data classes via
  `SECURITY.md`. Distinguish *exposed* (reachable) from *accessed* (evidence of
  retrieval); where logs can't tell, assume accessed.
- **Hunt siblings:** the same missing-check pattern usually exists on neighboring
  endpoints - run the grep/audit pattern from
  [authorization](../../standards/authorization.md) across the codebase now, not in
  the retro.

## If real user data was accessed

→ Open [user-data-exposure](user-data-exposure.md) (notification duties). If admin
functions were reached, also audit what the admin surface *did* during the window
(config changes, exports, user modifications) and check for persistence (accounts
created/elevated by the attacker).

## Remediate & prevent

- Proper fix per [authorization](../../standards/authorization.md): object-level check
  in the query, enforcement in the named central layer - not a spot-patch `if` on the
  one reported endpoint.
- **Regression test first-class:** the exploit becomes a permanent negative test; the
  sibling audit's findings each get one too
  ([security-testing](../../standards/security-testing.md)).
- Close the *class*: if the hole existed because checks are scattered, this is the
  trigger to centralize (policy layer / RLS as second layer per the standard) - record
  the decision.
- Add the detection you lacked: authz-denial spike alerting, per-account
  many-objects-accessed signal ([logging-monitoring](../../standards/logging-monitoring.md)).
- If a researcher reported it: fix, thank, credit if they wish, and stand up the
  `security.txt`/reporting channel from the
  [pre-launch checklist](../../checklists/pre-launch.md) if you lacked one.
- [Post-incident review](../ir-process.md#7-post-incident-review) - the answer to
  "what would have prevented this" is almost always "the negative-test matrix on every
  resource", which is why [development.md](../../checklists/development.md) demands it.
