# Standard: Privacy & Data Protection

> **Purpose:** collecting less, classifying what you hold, protecting it accordingly, and
> deleting it on schedule - the data-lifecycle discipline that makes every other standard
> cheaper and breaches smaller.
> **Consult when:** adding data collection, a new third-party processor (analytics, email,
> AI provider), exports, retention/deletion features, or anything touching personal data.
> **Last reviewed:** 2026-08-15

## Threat addressed

Harm from the data itself: breaches whose impact scales with what you hoarded; personal
data leaking through side channels (logs, analytics, AI prompts, backups, support
screenshots); regulatory exposure (GDPR-class fines and orders apply to solo founders
serving EU users too); and loss of user trust - the asset a small product can't buy back.
The core insight: **data you don't hold can't be breached, subpoenaed, leaked, or
mishandled.**

## Why it matters

Every other standard defends data; this one shrinks the target. Minimization is the
highest-leverage security control available: it costs negative effort (less to build,
store, and index) and reduces every downstream risk simultaneously. It's also law in most
markets (GDPR data-minimization and storage-limitation principles, UK/California/Turkish
KVKK equivalents) - and "we only keep what we need, briefly" is the posture that turns a
breach from catastrophic into survivable.

## Requirements

### Minimize

- **MUST** collect a field only when a current feature needs it. "Might be useful later"
  is not a purpose. No birthday for an invoicing app, no phone number "for the profile".
- **MUST** apply the same rule to derived/telemetry data: analytics events, session
  replays (these capture keystrokes - treat as high risk), full-fidelity LLM logs
  ([logging-monitoring](logging-monitoring.md)).
- **SHOULD** prefer anonymous/pseudonymous options: counting signups needs no IPs;
  product analytics rarely need user identity.
- **MUST NOT** copy production personal data into dev/test environments; use generated
  fixtures or anonymized subsets ([database-security](database-security.md)).

### Classify

Four classes, used across this whole repository - every project's `SECURITY.md` **MUST**
contain a table assigning its data to them:

| Class | Definition | Examples | Baseline handling |
|---|---|---|---|
| **Critical** | Compromise = immediate severe harm or full-system compromise | Credentials/keys for other systems, payment credentials, government IDs, health data | Don't store if avoidable (tokenize/delegate); app-layer encryption ([cryptography](cryptography.md)); access on strict need; never in logs/analytics/AI prompts |
| **Confidential** | Personal or business data users expect kept private | Emails, names, user content, invoices, LLM conversations, IPs | Authz on every access ([authorization](authorization.md)); TLS+rest encryption; minimized in logs; retention limits |
| **Internal** | Yours, not user-relevant, not public | Configs (sans secrets), internal metrics, aggregated stats | Standard access control |
| **Public** | Intentionally published | Marketing pages, docs, public profiles (by user choice) | Integrity matters (no tampering); confidentiality n/a |

- **MUST** protect data at the level of the *highest-class* data it contains or reveals
  (a "just metadata" export with emails in it is confidential).

### Third parties (processors)

- **MUST** keep a processor list in the project's `SECURITY.md`: who (hosting, DB, email,
  analytics, error tracking, log SaaS, **AI providers**), what data reaches them, and
  the config choice that limits it.
- **MUST** configure each processor minimally: error tracker scrubbing on
  ([logging-monitoring](logging-monitoring.md)), analytics without cross-site
  identifiers, email provider getting addresses only.
- **MUST** verify AI providers' data-usage terms before sending user data: use API tiers
  with no-training-on-inputs commitments (standard for major providers' APIs - verify per
  provider, it differs from their consumer products), and note retention windows
  ([ai-llm-security](ai-llm-security.md)).
- **SHOULD** check for a DPA (data-processing agreement) when EU users are in scope -
  major providers self-serve these.

### Lifecycle: retention & deletion

- **MUST** give every personal-data category a retention rule ("account data: life of
  account + 30 days", "logs: 90 days", "AI conversation content: 30 days or user-deleted")
  recorded in `SECURITY.md`, and actually enforce it (scheduled job, TTL, provider
  setting) - a policy without a delete job is fiction.
- **MUST** support account deletion that actually deletes (or irreversibly anonymizes)
  personal data within a stated window - including in backups' expiry horizon, exports,
  and processors. GDPR-class rights (access/export/delete) apply regardless of company
  size; at solo scale, handling them manually-but-promptly via a documented procedure is
  acceptable.
- **SHOULD** extend deletion to the long tail: object storage files
  ([file-uploads](file-uploads.md)), error-tracker events, log archives, vector-store
  embeddings of user content.

### Transparency

- **MUST** have an honest, plain-language privacy notice from first real user: what you
  collect, why, which processors, retention, and how to get data deleted/exported.
  Generated boilerplate that misdescribes your product is worse than short and true.
- **MUST** notify affected users of a personal-data breach - procedure and thresholds in
  the [user-data-exposure playbook](../incident-response/playbooks/user-data-exposure.md)
  (GDPR-class regimes: authority notification within 72h of awareness where risk exists).

## Implementation guidance

- Make classification executable where cheap: mark fields in schema comments/types
  (`email: string // confidential`), which tells AI agents and reviewers what a field is
  during every change.
- Deletion: prefer hard-delete + FK cascades designed early (retrofitting deletion onto
  a web of references is painful); where financial records must survive account deletion
  (invoices often legally must), anonymize the personal fields and record the rule.
- **TypeScript/Node:** a scheduled job (platform cron) running deletes by retention rule;
  soft-delete flags are fine *only* with a hard-delete sweep behind them.
- **Python:** same shape; Django's ORM cascades + a management command on schedule.
- Data export (user right + goodwill): a JSON dump endpoint per user, authz-checked like
  any resource, rate-limited (it's a mass-exfiltration tool by design -
  [logging-monitoring](logging-monitoring.md) logs it as a privileged action).

## Common mistakes

- Signup forms collecting fields no feature reads, forever.
- "Delete account" that flips `is_deleted` and keeps everything, indefinitely.
- Retention policy documented, delete job never written.
- Session replay / heatmap tools recording password fields and user content wholesale.
- Prod database restored into staging with real emails, then staging gets breached.
- Sending full user records to an LLM when the feature needs two fields
  ([ai-llm-security](ai-llm-security.md) minimization).
- EXIF location data preserved in "anonymous" photo uploads ([file-uploads](file-uploads.md)).
- Privacy policy promising "we never share data" atop five processors.

## Testing & verification

- Field audit at [security review](../checklists/security-review.md): for each collected
  field, name the feature that reads it; orphans get dropped.
- Deletion test: create account → generate data everywhere (DB, files, logs, AI
  features) → delete → verify each store (this is a real integration test worth writing).
- Retention test: seed old data, run the sweep, confirm removal.
- Processor audit: for each third party, view what they actually stored (Sentry event,
  analytics profile) and confirm it matches intent.
- Classification check: `SECURITY.md` table exists and covers every table/bucket.

## Trade-offs

- **Data for future product insight vs minimization:** aggregate/anonymize at collection
  time when possible - you keep the trend, not the liability. When only raw data works,
  make it a conscious, retention-bounded [decision record](../methodology/security-decision-records.md).
- **Hard delete vs support/recovery needs:** a 14–30 day soft-delete grace window before
  hard delete is a legitimate middle ground; state it in the privacy notice.
- **Compliance depth:** full GDPR programs (DPO, records of processing) exceed solo
  scale; the requirements above are the proportionate core. If you enter regulated
  verticals (health, finance, children), that's a "get an expert" trigger, not a
  read-more-standards trigger.

## When this is / isn't necessary

- Any product with users: minimization, classification table, processor list, honest
  notice, working deletion - the floor.
- No personal data at all (true anonymous tools, static sites): classification still
  worth 10 minutes (your own keys are critical-class); the rest collapses.
- B2B with contracts: customers will send DPAs/security questionnaires - this standard's
  artifacts (classification, processors, retention) are exactly what fills them in.

## Sources

- GDPR principles (Art. 5: minimization, storage limitation; Art. 33–34 breach
  notification) - https://gdpr-info.eu/
- OWASP User Privacy Protection Cheat Sheet - https://cheatsheetseries.owasp.org/cheatsheets/User_Privacy_Protection_Cheat_Sheet.html
- NIST Privacy Framework - https://www.nist.gov/privacy-framework
- CNIL / ICO small-business guidance - https://ico.org.uk/for-organisations/sme-web-hub/
