# Playbook: Server / Workload Compromise

> **Open when:** a machine or workload you run is attacker-controlled or shows signs of
> it: unknown processes (miners = CPU pegged), outbound traffic to strange hosts,
> modified files/cron entries, SSH logins you didn't make, your host flagged by an abuse
> report, webshell artifacts, or a dependency payload with remote-control behavior.
> On a PaaS (no VM of yours), "server compromise" usually reduces to a compromised
> *deployment* - malicious code deployed via [account](compromised-account.md) or
> [dependency](dependency-compromise.md) compromise; use those playbooks + this one's
> scoping.

## Immediate (minutes)

1. **Log** the indicator, time, host.
2. **Isolate - don't destroy.** Firewall the instance to deny inbound *and outbound*
   (or provider "quarantine"/security-group swap); detach from load balancer. Keep it
   running if you can (memory/processes are evidence); snapshot the disk if the
   platform allows. Killing the instance destroys your ability to answer "what did
   they get" - which you will need for [user-data-exposure](user-data-exposure.md)
   decisions.
3. **Stand up clean service:** deploy the app to a *fresh* instance/workload from your
   CI-built artifact ([cicd-supply-chain](../../standards/cicd-supply-chain.md) - this
   is why builds come from CI, not laptops), with **newly rotated** secrets (next step).
4. **Rotate every credential the box held or could reach:** runtime env secrets, DB
   credentials, cloud instance-role trust (revoke sessions where the provider offers
   it), SSH keys authorized on it, any deploy keys -
   [leaked-credentials](leaked-credentials.md) per item. Assume all read.
5. Check the machine couldn't pivot: what else was on its network (DB! - if reachable,
   run [database-exposure](database-exposure.md) scoping), what its cloud role allowed.

## Investigate (day 1–2, on the isolated instance/snapshot)

- **Entry point:** auth logs (`/var/log/auth.log`, `wtmp/last`) for SSH; web/app access
  logs for the exploited endpoint (webshell uploads pair with a POST in the access log
  - [file-uploads](../../standards/file-uploads.md) holes are the classic); known-CVE
  check on exposed services/versions.
- **Dwell time:** earliest attacker artifact (file mtimes - treat as hints, they lie;
  first weird log line; first strange outbound flow in provider metrics).
- **What they did:** shell histories (often wiped - absence is itself a sign),
  processes, `crontab`/systemd timers/`rc.local` (persistence), new users,
  `authorized_keys` additions, modified binaries/app files (diff against your git/CI
  artifact - your build being reproducible makes this diff possible), outbound
  destinations (exfil vs mining vs C2).
- **Data verdict:** what data lived on/flowed through the box during dwell time → map
  to classes via `SECURITY.md` → the exposed-vs-accessed call per
  [ir-process §3](../ir-process.md#3-assess-scope). User data plausible →
  [user-data-exposure](user-data-exposure.md).
- Out of your depth? That's normal - memory forensics and rootkit hunting are
  specialist work. The *decisions* (rotate everything, rebuild clean, assume data
  exposure absent contrary evidence) don't require forensics; paid DFIR help is worth
  it only when legal stakes demand certainty.

## Remediate & prevent

- **Never "clean" a compromised host - replace it.** The fresh deployment from step 3
  is the recovery; the old instance gets terminated only after investigation ends and
  evidence (snapshot, exported logs) is saved elsewhere.
- Close the entry: patch the CVE, fix the upload hole, disable password SSH, remove
  the exposed service ([cloud-infrastructure](../../standards/cloud-infrastructure.md)
  hardening list - whatever was missing).
- Reduce the next blast radius: non-root app user, minimal instance role, egress
  restrictions, off-host logs (this incident's investigation quality was set by
  whether logs left the box - [logging-monitoring](../../standards/logging-monitoring.md)).
- Watch the new deployment closely for two weeks (same entry retried, rotated creds
  retried).
- Consider the honest question: should this workload be on a PaaS so this playbook
  becomes mostly the provider's problem?
  ([security-architecture](../../methodology/security-architecture.md)).
- [Post-incident review](../ir-process.md#7-post-incident-review).
