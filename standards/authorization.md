# Standard: Authorization & Access Control

> **Purpose:** who is allowed to do what, and where that gets enforced.
> **Consult when:** touching permission checks, roles, object ownership, admin features,
> multi-tenancy, or any endpoint that reads/writes data belonging to someone.
> **Background:** [learning/03-authorization-basics.md](../learning/03-authorization-basics.md)
> **Last reviewed:** 2026-08-15

## Threat addressed

Users doing things they shouldn't: reading other users' data by changing an ID in a URL
(IDOR / broken object-level authorization), calling admin endpoints as a regular user
(broken function-level authorization), modifying fields they shouldn't (mass assignment),
and crossing tenant boundaries in multi-tenant apps.

## Why it matters

Broken access control is **#1 in the OWASP Top 10** and broken object-level authorization
is **#1 in the OWASP API Security Top 10** - not because it's exotic, but because every
single endpoint needs a correct check and forgetting one is invisible until exploited.
Unlike injection, no framework does this for you automatically: authorization is always
your logic. It is also the most common bug class in AI-generated code, because the model
writes the happy path unless the check is demanded.

## Requirements

### Enforcement model

- **MUST** enforce every permission check **server-side, on every request**. Client-side
  checks (hidden buttons, disabled menus, route guards) are UX only.
- **MUST** deny by default: no matching rule → 403/404, never fall through to allow.
  A thrown error inside a permission check **MUST** result in denial, not a skipped check.
- **MUST** centralize authorization in one place per project (middleware, a policy module,
  a data-access layer) rather than scattering ad-hoc `if` checks per endpoint. The
  project's `SECURITY.md` **MUST** name where that place is, so agents and reviewers know
  what "the" authz layer is.
- **SHOULD** use simple **RBAC** (a handful of roles: user, admin - maybe owner/member)
  until the product demonstrably needs attribute-based rules. Complexity in authz logic
  is where bugs hide.

### Object-level checks (the IDOR killer)

- **MUST** verify, for every object access, that the authenticated principal is allowed
  *that specific object* - not merely "is logged in" or "has role X". `WHERE id = ? AND
  owner_id = ?` (or the tenancy equivalent) - the ownership condition lives in the query,
  not in a later `if`.
- **MUST** return the same response for "doesn't exist" and "not yours" (usually 404), so
  IDs can't be used to probe existence.
- **SHOULD** use non-guessable IDs (UUIDv4/ULID) for user-facing resources - as
  defense-in-depth, never as the access control itself.

### Function-level & field-level

- **MUST** protect admin/privileged endpoints with an explicit role check - not URL
  obscurity, not "the frontend doesn't link to it".
- **MUST** allowlist the fields a client may set on create/update (explicit DTO/schema -
  see [api-web-security](api-web-security.md)); never bind request bodies directly to DB
  models (mass assignment: `{"role": "admin"}` in a profile update).
- **MUST** re-check authorization on state *transitions* (approve, publish, refund), not
  just on data access.

### Multi-tenancy

- **MUST** carry the tenant context from the authenticated session - never from a request
  parameter, header, or body the client controls.
- **MUST** enforce tenant isolation in **one** systematic layer: a data-access layer that
  always scopes by `tenant_id`, or database row-level security. Per-query discipline
  ("remember the WHERE clause") is not a strategy; make the unscoped path the hard one.
- **MUST** include cross-tenant negative tests for every resource type (user B requests
  tenant A's object → 404).

### Special principals

- **MUST** route your own admin actions through the same authz layer, logged - no
  backdoor "god mode" paths; they get found.
- **MUST** scope service-to-service and AI-agent credentials to least privilege (see
  [cloud-infrastructure](cloud-infrastructure.md) and [ai-llm-security](ai-llm-security.md)
  - an agent acting for a user **MUST NOT** have more access than that user).

## Implementation guidance

- **TypeScript/Node:** a `requireUser()` / `requireRole()` middleware plus a policy
  module (plain functions like `canViewInvoice(user, invoice)`) covers most products;
  CASL or Oso if rules grow. In Next.js, check in the server (route handlers / server
  actions / data layer) - middleware alone is advisory, and client components never count.
- **Python:** Django's permission classes + per-object checks (`get_object_or_404(Model,
  pk=pk, owner=request.user)` is the canonical IDOR-proof pattern); FastAPI dependencies
  (`Depends(require_role("admin"))`) with ownership conditions in queries.
- **Postgres row-level security** is a strong second layer for multi-tenant apps: policies
  keyed on a session variable set per-request. Treat it as defense-in-depth under your
  app-layer scoping, and test it directly.
- Prefer encoding ownership in the query over fetch-then-check: it can't be forgotten on
  new call sites and avoids TOCTOU gaps.

## Common mistakes

- Checking authentication but not authorization: "logged in" ≠ "allowed".
- The ID-from-the-URL bug: `GET /invoices/123` fetches invoice 123 for whoever asks.
- Trusting `tenant_id`, `user_id`, or `role` from the request body/headers/JWT claims the
  client can influence.
- Authorizing in the UI route but not the API it calls (or the tRPC/GraphQL resolver
  behind it).
- Mass assignment via `Model.update(req.body)`.
- "Temporary" bypasses for testing that ship (`if (env.DEV) return true`).
- Confusing 401 (who are you?) with 403/404 (you can't) - and leaking existence via
  403-vs-404 differences.

## Testing & verification

- For **every** resource type, write the negative matrix: anonymous / wrong user / wrong
  tenant / wrong role - each against read, write, delete, and state transitions. These are
  the highest-value security tests you can write; make them a habit, not a sweep.
- Test that a regular user calling admin endpoints gets 403/404.
- Test mass assignment: send extra privileged fields in update payloads; assert ignored.
- If using RLS: connect as the app role and verify cross-tenant queries return nothing.
- Manual probe before launch: log in as two users in two browsers and swap IDs on every
  screen ([security-review checklist](../checklists/security-review.md)).

## Trade-offs

- **Central policy layer vs inline checks:** a policy module adds a little indirection but
  makes review possible ("read one file to know the rules") - worth it beyond toy size.
- **RLS vs app-layer-only:** RLS costs setup and some query complexity; buys protection
  against whole classes of app bugs. Recommended for multi-tenant confidential data,
  optional otherwise.
- **404-for-everything vs helpful errors:** hiding existence frustrates API consumers;
  the standard picks safety, a [decision record](../methodology/security-decision-records.md)
  can pick otherwise for genuinely public resources.

## When this is / isn't necessary

- Any app where more than one principal can see data: everything above applies.
- Single-user tools (only you): authn matters, authz collapses - but keep deny-by-default
  on anything internet-exposed.
- Public read-only data: object-level checks unnecessary for reads by definition; still
  needed for writes and admin.

## Sources

- OWASP Top 10 A01 (Broken Access Control) - https://owasp.org/Top10/
- OWASP API Security Top 10, API1/API5 (BOLA, function-level authz) - https://owasp.org/API-Security/
- OWASP Authorization Cheat Sheet - https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html
- OWASP ASVS V4 (Access Control) - https://owasp.org/www-project-application-security-verification-standard/
- PostgreSQL Row Security Policies - https://www.postgresql.org/docs/current/ddl-rowsecurity.html
