# Playbook: Database Exposure

> **Open when:** a database is reachable when it shouldn't be (public IP/port, auth
> disabled, RLS dropped), a backup/dump/export file was exposed (public bucket, shared
> link, laptop loss), or a DB credential leaked (that part → run
> [leaked-credentials](leaked-credentials.md) in parallel). Ransom notes *in* the
> database ("your data is backed up, pay BTC…") mean exposure with confirmed access -
> attackers automate exactly this.

## Immediate (minutes)

1. **Log** what's exposed, since when (config change history helps), how you noticed.
2. **Close the exposure now:**
   - Public port/IP → firewall deny / disable public networking in the provider console.
     App breakage is acceptable; a broken app beats an open database.
   - Exposed dump/bucket object → remove public access, then the object; note the
     bucket's access-logging state *before* changing anything else.
   - Auth/RLS misconfiguration → restore the control (re-enable auth, re-apply policies).
3. **Rotate the DB credentials** regardless - if the DB was reachable, assume its creds
   were brute-forced or captured ([leaked-credentials](leaked-credentials.md) mechanics).
4. **Do not delete/restart the instance yet** - connection logs and current state are
   evidence.

## Investigate (same day)

- **Exposure window:** when did the config change (IaC history, provider audit log,
  your deploy log) → until closure.
- **Was it accessed?** Evidence sources: DB connection/query logs if enabled, provider
  metrics (connection count/egress spikes are visible even without query logs), bucket
  access logs, ransom artifacts (new tables/notes), data modified (checksums/row counts
  vs backups).
- **Internet-exposed = found.** Scanners index open Postgres/Mongo/Elastic within
  hours; for any exposure window beyond minutes, **assume access occurred** unless logs
  prove otherwise ([ir-process §3](../ir-process.md#3-assess-scope) - "can't rule out"
  = "yes").
- **What was in it?** The `SECURITY.md` data-classification table answers this in
  minutes - which users, which data classes. Dumps: what snapshot date, what tables.
- Check **integrity**, not just confidentiality: were rows changed/inserted? (Attacker-
  modified data can be worse than read data - think prices, permissions, payout
  addresses.) Compare against a pre-window backup.

## If access is confirmed or must be assumed

- Personal data involved → open [user-data-exposure](user-data-exposure.md) now (owns
  user + authority notification, 72h clock).
- Password hashes exposed → even argon2id/bcrypt hashes mean forcing resets for
  affected users (notification playbook covers messaging); plaintext or fast-hash
  passwords → immediate forced reset, full transparency.
- Stored tokens/keys for other services exposed → rotate them all
  ([leaked-credentials](leaked-credentials.md) per credential).
- Data integrity damaged → restore affected data from the last clean backup
  ([database-security](../../standards/database-security.md)), reconciling writes made
  since.

## Remediate & prevent

- Root cause the misconfiguration path: how did it become public - a console click, a
  default, a migration script, IaC drift? Close it structurally: private networking as
  the only mode, account-level public-access block on buckets, IaC so drift is visible
  ([cloud-infrastructure](../../standards/cloud-infrastructure.md)).
- Enable the logging you wished you had (connection logs, bucket access logs) - cheap
  now, priceless next time ([logging-monitoring](../../standards/logging-monitoring.md)).
- Add the detection you lacked: the external port-scan check from the
  [pre-launch checklist](../../checklists/pre-launch.md) into your
  [production](../../checklists/production.md) quarterly routine.
- Handle dumps as a class: encrypted, access-controlled, expiring - no more ad-hoc
  exports ([database-security](../../standards/database-security.md) backup rules).
- [Post-incident review](../ir-process.md#7-post-incident-review).
