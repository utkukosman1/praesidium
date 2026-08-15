# Standard: Cloud, Infrastructure & IAM

> **Purpose:** keeping the accounts, identities, networks, and machines underneath your
> apps from becoming the way in - sized for a solo founder on managed platforms.
> **Consult when:** creating cloud accounts/projects, granting IAM permissions, exposing
> services to networks, provisioning servers or containers, or choosing where to host.
> **Background:** [learning/07-cloud-and-infrastructure.md](../learning/07-cloud-and-infrastructure.md)
> **Last reviewed:** 2026-08-15

## Threat addressed

Account takeover of the accounts that own everything (cloud, DNS, registrar, email);
over-privileged credentials turning a small leak into a full compromise; services and
management ports exposed to the internet; unpatched servers; public storage buckets; and
runaway cost as a denial-of-wallet attack.

## Why it matters

Application security sits on top of infrastructure: a perfect app behind a hijacked DNS
record or under a leaked admin cloud key is fully compromised anyway. Cloud breaches are
dominated not by exotic exploits but by **misconfiguration** - public buckets, wide IAM,
exposed dashboards - all of which are scanned for continuously and automatically. For a
solo founder the priority ordering is clear: protect the root accounts, minimize what any
one credential can do, expose nothing you don't have to.

## Requirements

### The accounts that own everything

- **MUST** protect with MFA (passkey/TOTP, not SMS where avoidable) and a unique
  password-manager password: cloud/hosting, DNS, domain registrar, GitHub, the email
  account that can reset all of the above, and your password manager itself. **The email
  account is the real root of trust - treat it as your most critical asset.**
- **MUST** avoid using the cloud root user for daily work: create an admin identity, lock
  root credentials away, no root API keys at all (AWS explicitly; analogous elsewhere).
- **SHOULD** register recovery codes somewhere offline and check that account-recovery
  paths (phone numbers, secondary emails) aren't the weak link.
- **SHOULD** use your password manager's alerting/HIBP integration for breach notices on
  these accounts.

### IAM / least privilege

- **MUST** give every principal - you, the app, CI, each integration, each AI agent -
  its own identity with the minimum permissions for its job. No shared accounts, no
  wildcard-resource admin policies attached "to get it working".
- **MUST** scope by environment: prod and dev in separate projects/accounts where the
  platform supports it; a dev credential must not reach prod data.
- **MUST** prefer platform-managed/workload identities (instance roles, service
  identities, OIDC federation for CI per [cicd-supply-chain](cicd-supply-chain.md)) over
  long-lived static keys; where static keys are unavoidable they follow
  [secrets-management](secrets-management.md).
- **SHOULD** review grants when removing integrations, and run the provider's IAM
  analyzer/recommender (AWS IAM Access Analyzer, GCP recommender) occasionally - they
  flag unused permissions for free.

### Network exposure

- **MUST** expose to the internet only the app's front door (443 via the platform's load
  balancer/proxy). Databases ([database-security](database-security.md)), admin panels,
  metrics/status dashboards, message queues, and SSH are private-network or
  tunnel/VPN-only (Tailscale-class tools make this trivial).
- **MUST** on any raw VM: default-deny inbound firewall; SSH by key only (no passwords,
  no root login), ideally not on the open internet at all.
- **MUST** keep cloud metadata endpoints hardened where you control it (IMDSv2 required
  on AWS EC2) - this is the standard SSRF escalation path
  ([api-web-security](api-web-security.md)).
- **SHOULD** put DNS records only for what exists (dangling CNAMEs to deprovisioned
  services = subdomain takeover; clean up when tearing things down).

### Storage & services configuration

- **MUST** keep object-storage buckets private by default with public access *blocked*
  at the account level where offered; public assets go through a deliberate, recorded
  exception ([file-uploads](file-uploads.md)).
- **MUST** check the security defaults page/advisor of each managed service you adopt
  (they exist: AWS Trusted Advisor, GCP Security Command Center basics, platform
  equivalents) at setup and ~quarterly ([production checklist](../checklists/production.md)).

### Servers & workloads (when you leave PaaS)

- **MUST** keep OS/runtime patched - unattended-upgrades or, better, immutable
  redeploys (containers rebuilt on a schedule pick up base-image patches).
- **MUST** run app processes as non-root users (containers included: `USER app` in the
  Dockerfile), with no capability to write their own code directories.
- **SHOULD** prefer managed platforms precisely to make this section someone else's job
  - see [security-architecture](../methodology/security-architecture.md): PaaS-first is
  the default recommendation.

### Cost as a security property

- **MUST** set billing alerts on every pay-per-use account (cloud, LLM APIs, email/SMS)
  - cost explosions are how you *notice* abuse (leaked key mining crypto, bot traffic,
  LLM abuse). Two thresholds: "unusual" and "something is definitely wrong".
- **SHOULD** set hard quotas/spend caps where providers offer them, especially LLM and
  SMS APIs.

## Implementation guidance

- Platform pecking order for a solo founder: managed PaaS (Vercel/Railway/Fly/Render) >
  managed containers (Cloud Run/Fargate) > raw VMs. Each step down transfers security
  work from the provider's team to you - take it only with a reason.
- IAM workflow that stays sane: start from the provider's narrowest predefined role that
  works; resource-scope it; only write custom policies when predefined ones are provably
  too broad. Wildcards (`*` actions or resources) in anything long-lived are a review
  flag.
- Keep a one-page infrastructure inventory in the project's `SECURITY.md` (accounts,
  regions, DNS, where TLS terminates, what's exposed) - this is also your incident map
  ([incident-response](../incident-response/README.md)).
- Infrastructure-as-code (Terraform/Pulumi) once infra outgrows a page: the security win
  is reviewability and drift detection, and scanners (`checkov`, `tfsec`) come free with
  it.

## Common mistakes

- MFA on the app but not on the registrar/DNS/email that can take over the app.
- `AdministratorAccess` on the CI key or the app's runtime role "temporarily".
- The staging DB on a public IP with the prod schema and a copy of prod data.
- Grafana/queue dashboards/status pages exposed unauthenticated ("who would find it?" -
  scanners, within hours).
- One cloud account, one credential, shared by laptop + CI + app: unattributable,
  unrotatable.
- Never-patched "pet" VM running for years behind a forgotten DNS record.
- No billing alerts: the leaked-key crypto-miner is discovered via the invoice.

## Testing & verification

- External port scan of everything you own (`nmap` your IPs/hostnames from outside):
  expected result is 443 (and possibly 80-redirect) only.
- Try reaching DB/admin/dashboards from a network you don't control (phone hotspot).
- IAM check: list credentials per provider; for each, answer "what's the blast radius if
  this leaks, and when was it last used?" - remove the unused ones.
- Bucket audit: provider console's public-access report shows zero unexpected public
  buckets.
- Kill-switch drill: verify you can revoke each credential class and redeploy within
  minutes ([incident-response/EMERGENCY.md](../incident-response/EMERGENCY.md) assumes
  this works).
- Confirm billing alerts fire (set a $1 test threshold once).

## Trade-offs

- **PaaS convenience vs control/cost:** PaaS costs more per unit and constrains runtime,
  but transfers patching, network hardening, TLS, and DDoS absorption to the provider.
  For a solo founder this trade is almost always right until scale forces the issue.
- **Separate prod/dev accounts vs simplicity:** two projects double some setup; they
  make "dev leak compromises prod" structurally impossible. Do it when prod holds real
  user data.
- **IaC vs console-clicking:** IaC has a learning cost; below ~a page of infrastructure,
  console + the inventory doc is acceptable.

## When this is / isn't necessary

- Everything under "accounts that own everything" and billing alerts: **always**, even
  for a static site - that's your identity, not your app.
- IAM/network sections: scale with what you run; on full PaaS most of it reduces to
  "check the platform's security settings page and keep buckets private".
- Server hardening: only when you operate VMs/containers directly.

## Sources

- CIS Benchmarks & CIS Controls - https://www.cisecurity.org/cis-benchmarks
- AWS Well-Architected, Security Pillar - https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/
- AWS IAM best practices - https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html
- GCP Security foundations blueprint - https://cloud.google.com/architecture/security-foundations
- CISA Secure by Design / MFA guidance - https://www.cisa.gov/secure-our-world/turn-mfa
