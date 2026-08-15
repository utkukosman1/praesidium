# 07 - Cloud & Infrastructure from First Principles

> The mental models under [cloud-infrastructure](../standards/cloud-infrastructure.md):
> who secures what in the cloud, how identity replaced the network as the real
> perimeter, and why the dominant infrastructure threat is a checkbox, not a hacker.

## Shared responsibility - who secures what

### What is it?

Every cloud service splits security duties: the provider secures what they operate
(hardware, hypervisor, the managed service's internals), you secure what you configure
(your data, identities, permissions, exposure settings, code). The split point *moves*
with the service level: on a raw VM you own the OS upward (patching included); on a
managed database you own credentials, network exposure, and data; on a PaaS you own
little beyond your app and its config - which is precisely why
[security-architecture](../methodology/security-architecture.md) says PaaS-first for a
solo founder: each step up transfers an entire category of 24/7 security work to a
provider staffed for it.

### Why it matters / what goes wrong

The gap causes breaches on both misunderstandings: "the cloud is secure" (true for
*their* half - your public bucket is still public) and its rarer inverse (rebuilding
what the provider already does better). Cloud breach post-mortems are dominated by
**customer-side misconfiguration** - public storage, over-broad IAM, exposed
dashboards - which is exactly the half no provider can fix for you. Verify by knowing
your split per service (write it in the project `SECURITY.md` infra inventory) and
checking *your* half with the provider's own advisor pages
([production checklist](../checklists/production.md)). When it fails, the playbook is
whichever asset the misconfiguration exposed
([database-exposure](../incident-response/playbooks/database-exposure.md) being the
classic).

## IAM - identity is the new perimeter

### What is it?

Identity and Access Management: every actor (you, the app, CI, an AI agent) is a
**principal**; every capability is a **permission**; **policies** bind them. In the
cloud there is no inside - every API call from anywhere is evaluated against policy.
The perimeter isn't your network; it's the sum of what your credentials can do.

### Why does it matter?

Because it's the difference between an incident and a catastrophe, mechanically: a
leaked credential's damage is *exactly* its permissions ([module 6](06-secrets-and-supply-chain.md)
showed how fast leaks get used). Least privilege here isn't hygiene-for-its-own-sake -
it's pre-deciding the blast radius of the leak you'll eventually have. The same logic
prices every over-grant: `AdministratorAccess` on a CI token converts "a build secret
leaked" into "the company is gone".

### What can go wrong?

The failure modes are all conveniences: wildcard policies granted to unblock a tutorial
and never narrowed ("it works now" is IAM's most expensive sentence); one God-credential
shared by laptop, CI, and app (unattributable - *whose* usage was that? - and
unrotatable without breaking everything); long-lived static keys where short-lived
federated ones exist; the root account used daily with its keys in a `.env`.

### How do we protect / verify / what if it fails?

Protect: per-principal identities, narrowest predefined role then narrower, short-lived
credentials (OIDC for CI, instance roles for workloads), root locked away with MFA -
the [standard's IAM section](../standards/cloud-infrastructure.md) is the recipe.
Verify: the quarterly access audit - enumerate credentials, ask "blast radius? last
used?", delete the stale ([production checklist](../checklists/production.md)); the
provider's IAM analyzers flag unused permissions free. Fail: 
[leaked-credentials](../incident-response/playbooks/leaked-credentials.md) +
CloudTrail-class audit logs to answer *what the credential did* - logs the provider
keeps whether or not you thought to - plus persistence hunting (attackers' first move:
mint themselves new keys).

## Network exposure - the scanned-by-default internet

### What is it / why does it matter?

Everything with a public IP is enumerated continuously - services like Shodan literally
index the results. "Nobody knows this endpoint" describes a delay of hours, not a
control. So exposure is a *decision*: the app's 443 is exposed because it must be;
everything else - database, admin panels, dashboards, SSH - exists on private networks
or behind tunnels because no rule says the internet gets to try your passwords.

### What goes wrong / protect / verify / fail

The pattern is always accidental exposure: the "temporary" public DB port that outlived
the debugging session, the metrics dashboard with default creds, the staging clone of
prod data minus the protections, the dangling DNS record pointing at a deprovisioned
service (subdomain takeover). Protection is default-deny plus modern tunnels
(Tailscale-class) that make the secure path *lazier* than the open port. Verification
is beautifully objective: **port-scan yourself from outside** - the pre-launch and
quarterly checks; expected answer "443 and nothing". Failure routes by what was open -
[database-exposure](../incident-response/playbooks/database-exposure.md) or
[server-compromise](../incident-response/playbooks/server-compromise.md) - with one
special case worth knowing by name: the **metadata endpoint** (`169.254.169.254`),
reachable not from the internet but from *your own server*, turning any SSRF
([module 5](05-web-vulnerabilities.md)) into cloud-credential theft. That bridge
between app security and infrastructure security is why both standards cross-reference
it.

## Patching, hardening, and the economics of "who's the OS team?"

A VM is a commitment: OS updates, SSH config, service accounts, log shipping - forever,
including the week you're launching. The threat is again unglamorous: internet-wide
exploitation of *known, old* vulnerabilities in unattended services (the bots try
CVE-2-years-ago against every IP, daily). Protection: automated patching or - better -
immutable infrastructure (rebuild containers from patched bases; servers as cattle,
not pets), non-root processes, and honestly re-asking "why isn't this on a PaaS?" 
Verification: "when was this machine last patched?" should have a mechanical answer,
not an archaeological one. Failure: [server-compromise](../incident-response/playbooks/server-compromise.md),
whose core move - replace, never clean - only works painlessly if rebuilding from CI
artifacts was already your normal deploy ([cicd-supply-chain](../standards/cicd-supply-chain.md)).

## Cost as a security signal

Unique to cloud: abuse *costs you money*, which makes the bill a security sensor - often
the first one to fire (leaked key → mining spike; LLM abuse → token spike; exfiltration
→ egress spike). Billing alerts are therefore listed with the security controls, not
the accounting ones ([logging-monitoring](../standards/logging-monitoring.md)), and the
denial-of-wallet attack (making your serverless/LLM app spend you to death) is a threat
model line item for anything pay-per-use. Caps and alerts, day one - they're free.

## Further reading

- AWS Well-Architected Security Pillar (concepts transfer to every provider) - https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/
- The Capital One breach analysis - SSRF → metadata → IAM over-permission, this module's every theme in one incident
- fly.io / Tailscale blogs - consistently good plain-language infrastructure security writing
