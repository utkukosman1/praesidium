# Standard: Database Security

> **Purpose:** keeping the data store - usually the crown jewels - safe from injection,
> credential misuse, exposure, and loss.
> **Consult when:** writing queries, adding an ORM/driver, creating DB users/roles,
> changing connection config, setting up backups, or exposing a DB to a network.
> **Background:** [learning/05-web-vulnerabilities.md](../learning/05-web-vulnerabilities.md) (SQL injection section)
> **Last reviewed:** 2026-08-15

## Threat addressed

SQL/NoSQL injection, stolen or over-privileged database credentials, databases exposed
directly to the internet, unencrypted connections, data loss (no backups, or backups that
don't restore), and backup/export files leaking (an unprotected backup is a breach equal
to the database itself).

## Why it matters

The database is usually the single asset whose compromise equals "the company had a
breach". Injection has been a top vulnerability class for 25 years because one
string-concatenated query anywhere undoes everything else; and exposed databases
(unauthenticated Mongo/Elastic/Redis, Postgres on 0.0.0.0) are found by internet-wide
scanners within **hours** and ransomed automatically.

## Requirements

### Query construction (injection)

- **MUST** use parameterized queries / prepared statements / ORM query builders for
  **every** query touching external input - no string concatenation or interpolation into
  SQL, ever, including `ORDER BY`/`LIMIT` fragments and table/column names (allowlist
  identifiers from a fixed map when they must be dynamic).
- **MUST** apply the same rule to NoSQL: no user-controlled query *operators* (Mongo
  `$where`, `$gt` injected via `req.query` objects), no string-built filters.
- **MUST** treat any raw-SQL escape hatch (`$queryRaw`, `text()`, `cursor.execute` with
  f-strings) as a review-flagged event; raw SQL is fine, *interpolated* raw SQL is not.
- **MUST** treat LLM-generated SQL as untrusted input - see
  [ai-llm-security](ai-llm-security.md); it runs only under a restricted read-only role.

### Credentials & privileges

- **MUST** connect as a dedicated application role, **never** the superuser/owner/`root`
  (and never the platform's service-role/admin key from client-reachable code).
- **MUST** grant the app role only the DML it needs (typically SELECT/INSERT/UPDATE/DELETE
  on app schema; no DDL, no superuser, no ability to read other databases). Run
  migrations under a separate, more-privileged role used only in deploy.
- **SHOULD** create additional restricted roles for special consumers: read-only for
  analytics/BI/LLM-SQL, per-service roles if services multiply.
- Credentials themselves follow [secrets-management](secrets-management.md); tenancy
  scoping and row-level security follow [authorization](authorization.md).

### Network & connection

- **MUST NOT** expose the database to the public internet. Managed private networking /
  VPC / at minimum an IP allowlist; local admin access via the platform's tunnel or SSH,
  not an open port.
- **MUST** use TLS on connections (`sslmode=verify-full` or the platform's enforced TLS),
  including "internal" networks.
- **SHOULD** cap connections (pooling) so an attacker or bug can't exhaust them.

### Data protection at rest

- **MUST** have platform disk/storage encryption enabled (default on all major managed
  providers - verify, don't assume).
- **SHOULD** app-layer-encrypt only *critical*-class fields (third-party tokens, secrets
  you must store) per [cryptography](cryptography.md); classification per
  [privacy-data-protection](privacy-data-protection.md).
- **MUST** hash-not-store where possible: passwords ([authentication](authentication.md)),
  reset/API token values (store the hash, compare on lookup).

### Backups & recovery

- **MUST** have automated backups with a retention window (managed providers: turn on
  point-in-time recovery where offered).
- **MUST** test a restore before launch and **SHOULD** re-test ~quarterly
  ([production checklist](../checklists/production.md)) - an untested backup is a hope,
  not a backup.
- **MUST** protect backups and exports like the database itself: encrypted, access
  controlled, never in a public bucket, never emailed/Slacked as a dump file, deleted
  when no longer needed. Ad-hoc `pg_dump` files on your laptop count.

## Implementation guidance

- **TypeScript/Node:** Prisma/Drizzle/Kysely all parameterize by default - the risk is
  `prisma.$queryRawUnsafe` and template-built strings passed to `$queryRaw` incorrectly
  (use the tagged-template form, which parameterizes). `pg` with `$1` placeholders.
- **Python:** SQLAlchemy (bound parameters; avoid `text(f"...")`), Django ORM (avoid
  `raw()`/`extra()` with interpolation), `psycopg` with `%s` placeholders - never
  f-strings/`.format()` into SQL.
- Migrations: separate deploy-time role; migrations reviewed like code (they run with
  power).
- Postgres RLS for multi-tenant defense-in-depth - details and testing in
  [authorization](authorization.md).
- Least-privilege example (Postgres):
  `CREATE ROLE app LOGIN; GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA app TO app;`
  - and nothing else; no `CREATEDB`, no `SUPERUSER`, no grants on other schemas.

## Common mistakes

- One interpolated query in a codebase of 500 parameterized ones - grep-audit, don't
  trust memory.
- Connecting as `postgres`/owner because "it was already in the example .env".
- The ORM lulling you until the first `ORDER BY ${sortParam}`.
- Mongo operator injection: passing `req.query` straight into `find()` (`?password[$ne]=`).
- Database reachable on a public IP with password auth "temporarily" during setup.
- Superuser credential in the AI agent's toolchain or MCP config.
- Backups on, restore never attempted; or backups to a public/readable bucket.
- Production data copied into dev databases with weaker controls (see
  [privacy-data-protection](privacy-data-protection.md) - minimize/anonymize instead).

## Testing & verification

- Injection probes in tests: inputs like `' OR '1'='1`, `"; DROP TABLE`, `?field[$ne]=1`
  against every endpoint that filters/sorts - assert clean rejection (schema validation
  should catch most before SQL is even built).
- Grep-audit for raw-SQL escape hatches and string interpolation near queries
  ([security-review checklist](../checklists/security-review.md)).
- Privilege test: as the app role, attempt `DROP TABLE`/`CREATE TABLE`/reading a
  different schema - assert failure.
- Port scan your own DB host from outside (`nmap`, or just `psql` from your laptop
  without the tunnel) - assert unreachable.
- Restore drill: restore latest backup to a scratch instance; app boots against it.

## Trade-offs

- **ORM vs raw SQL:** ORMs give parameterization-by-default and cost some query control;
  raw SQL is fine for experts *with placeholders*. Either is acceptable; mixing carelessly
  is where injection returns.
- **App-layer field encryption vs queryability:** covered in
  [cryptography](cryptography.md) - reserve for critical fields.
- **Strict least-privilege roles vs migration convenience:** two roles (app + migrate)
  is the right solo-founder size; per-table grants beyond that are usually over-engineering.

## When this is / isn't necessary

- Any persistent store: parameterization, non-superuser role, no public exposure, TLS,
  and tested backups are the floor - SQLite included (parameterization and backup rules
  still apply; network rules collapse).
- RLS, read-replica roles, field encryption: only when multi-tenant / analytics consumers
  / critical fields actually exist.

## Sources

- OWASP SQL Injection Prevention & Query Parameterization Cheat Sheets - https://cheatsheetseries.owasp.org/
- OWASP Top 10 A03 (Injection) - https://owasp.org/Top10/
- PostgreSQL: SSL, roles/privileges, RLS - https://www.postgresql.org/docs/current/
- CIS Benchmarks (PostgreSQL/MySQL/MongoDB hardening) - https://www.cisecurity.org/cis-benchmarks
- OWASP Backup best practices (ASVS V10/V12 context) - https://owasp.org/www-project-application-security-verification-standard/
