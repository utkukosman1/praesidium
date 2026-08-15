# 03 - Authorization from First Principles

> Authentication asked "who are you?"; authorization asks "and what are *you* allowed to
> do?" This module explains why that second question is the most commonly botched one in
> web software - and walks through the bug you will actually ship if you don't build the
> habit. The rules live in [standards/authorization.md](../standards/authorization.md).

## Why authorization is the #1 bug class

Frameworks can't do it for you. SQL injection died (mostly) because ORMs parameterize by
default; XSS shrank because React escapes by default. But no framework knows that
invoices belong to their creators, that only owners may invite members, that refunds
require the admin role - **authorization rules are your business logic**, restated as
restrictions. Every endpoint needs the restatement, every new feature adds endpoints,
and forgetting is silent: the app works perfectly for legitimate users. That's why
Broken Access Control tops the OWASP Top 10 and why AI coding agents - trained to make
the feature work - omit checks unless demanded ([AGENTS.md](../AGENTS.md) exists partly
for this).

## IDOR - the walkthrough

**What is it?** Insecure Direct Object Reference: an endpoint takes an object ID and
checks *that you're logged in* but not *that the object is yours*.

The bug, in typical innocent form:

```ts
// GET /api/invoices/:id
const invoice = await db.invoice.findUnique({ where: { id: params.id } });
if (!invoice) return notFound();
return json(invoice);            // any logged-in user, ANY invoice
```

**What can go wrong?** Attacker creates an account, opens their own invoice `/api/
invoices/1041`, then requests `1040`, `1039`, `1038`… A 50-line script later they have
every invoice in your database. This is not hypothetical - it's among the most-reported
bugs in bounty programs, it's how several famous breaches happened (sequential IDs +
no check), and "curious user changes a number in the URL" is your *actual* threat
population ([module 1](01-security-mindset.md)).

**How do we protect?** Put ownership *in the query*, so there is no code path that
fetches someone else's object:

```ts
const invoice = await db.invoice.findUnique({
  where: { id: params.id, ownerId: session.userId },  // 404s if not yours
});
```

Same shape in Python: `get_object_or_404(Invoice, pk=pk, owner=request.user)`. The
fetch-then-check alternative (`if invoice.ownerId !== user.id`) works but is forgettable
and racy; encode-in-query can't be skipped by a new call site. Return 404 (not 403) so
attackers can't even confirm the object exists. Random IDs (UUIDs) make *enumeration*
harder - useful defense-in-depth, but never the fix: unlisted is not protected.

**How do we verify?** The negative test, wrong-user flavor: create user A's invoice,
request it as user B, assert 404. Written per resource as a matrix
([security-testing](../standards/security-testing.md) shows the parameterized-table
pattern), plus the manual two-browser ID-swap sweep in the
[security-review checklist](../checklists/security-review.md).

**What if it fails?** The [unauthorized-access playbook](../incident-response/playbooks/unauthorized-access.md):
contain, log-mine for the exploit's shape (ID walks), assume accessed where logs can't
say, notify if user data went out - and note how much easier "who accessed what" is to
answer because [authz denials and object access are logged](../standards/logging-monitoring.md).

## The same bug at other altitudes

IDOR is one instance of "checked authentication, forgot authorization." The siblings:

- **Function-level:** `/admin/users` protected only by the frontend not linking to it.
  Every privileged *endpoint* needs its own role check - attackers read JavaScript
  bundles and guess URLs.
- **Field-level (mass assignment):** `user.update(req.body)` and the request body
  contains `"role": "admin"`. The client controls the *shape* of input, so writable
  fields must be allowlisted ([api-web-security](../standards/api-web-security.md)
  schemas do this).
- **State-transition:** authorized to *view* an order ≠ authorized to *refund* it.
  Transitions (approve/publish/pay) are separate permissions.
- **Cross-tenant:** IDOR where the blast radius is a whole company's data. Multi-tenant
  isolation therefore gets *systematic* treatment - tenant scoping in one data-access
  layer or DB row-level security, never per-endpoint discipline
  ([authorization standard](../standards/authorization.md) §multi-tenancy).

## Models for expressing "who may do what"

**RBAC** (role-based): permissions attach to roles (user/admin/owner), users get roles.
Simple, auditable, right default at solo scale. **ABAC** (attribute-based): rules over
attributes ("authors may edit their own drafts before publication") - more expressive,
harder to audit. **ReBAC** (relationship-based, the Google Zanzibar model): permissions
follow a relationship graph ("editors of the folder containing this doc") - powerful,
significant machinery. The standard's guidance: start RBAC-plus-ownership-checks; adopt
more only when rules demonstrably outgrow it. Complexity in authz is not neutral -
**rules nobody can hold in their head are rules nobody notices are wrong.**

Wherever the model, two structural rules from [module 1](01-security-mindset.md) apply
with full force: **deny by default** (no rule matched → no; check threw → no - a
fail-open authz layer converts every bug into a bypass) and **server-side only**
(the client - browser, mobile app, or *LLM* - is the attacker's representative in your
architecture, and its opinion about permissions is noise).

## Verifying authorization as a system

Per-endpoint tests catch per-endpoint mistakes; three practices catch the systemic ones:

1. **One enforcement place** - named in the project's `SECURITY.md` - so review means
   reading one layer, and "is this endpoint covered?" has a lookup answer.
2. **The negative matrix as a habit** - every resource ships with its wrong-user/
   wrong-role/wrong-tenant table ([development checklist](../checklists/development.md)
   makes it a MUST).
3. **Periodic adversarial sweep** - the two-browser session, because tests only cover
   what you thought of ([security-review checklist](../checklists/security-review.md)).

## Further reading

- OWASP Top 10 A01 & API Security Top 10 (API1: BOLA) - https://owasp.org/Top10/ · https://owasp.org/API-Security/
- OWASP Authorization Cheat Sheet - https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html
- PortSwigger Academy: Access control labs (exploit IDOR yourself - an hour well spent) - https://portswigger.net/web-security/access-control
- Google Zanzibar paper (when you're curious what planet-scale ReBAC looks like) - https://research.google/pubs/pub48190/
