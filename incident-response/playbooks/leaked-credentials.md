# Playbook: Leaked API Keys / Credentials

> **Open when:** a secret of yours was exposed - committed to git, pasted into a
> chat/issue/prompt, printed in logs or CI output, found in a client bundle, flagged by
> GitHub secret scanning, or you just have a bad feeling about where a key has been.
> **Iron rule:** exposure = compromised. A key that touched a public place for 30
> seconds is burned - bots scrape public GitHub in under a minute. Rotate; never
> rationalize.

## Immediate (minutes)

1. **Log**: what leaked, where, when exposed, when you noticed.
2. **Revoke/rotate the credential now** - before investigating how bad it is. Create
   the new key first if downtime matters (deploy new → revoke old within minutes).
3. **Deploy** the app with the new value (platform secret manager -
   [secrets-management](../../standards/secrets-management.md)); confirm the old one is
   dead (a test call must fail).
4. If the leak was **in git history**: rotation already fixed the real problem. Only
   then, optionally clean history (BFG/`git filter-repo`) to stop future scanners -
   never as a substitute for rotation.
5. If the credential could access user data → you will also run
   [unauthorized-access](unauthorized-access.md) scoping after containment.

## Revocation quick-reference

| Provider | Where |
|---|---|
| AWS | IAM console → user → security credentials → deactivate/delete key (check CloudTrail after) |
| GCP | IAM & Admin → Service accounts → keys / API credentials page |
| GitHub (PAT/deploy key) | Settings → Developer settings → tokens · repo → Settings → Deploy keys |
| Stripe | Dashboard → Developers → API keys → roll key |
| OpenAI / Anthropic | Platform console → API keys → revoke |
| Database URL | Rotate the DB user's password (provider console / `ALTER ROLE`), update secret |
| SMTP/email API | Provider console → API keys; also check sending logs for abuse (spam = your domain's reputation) |
| Generic OAuth app secret | Provider's app settings → rotate secret; review grant logs |

Can't find it? Search "<provider> revoke api key". Most providers: settings → API keys.

## Investigate (same day)

- **Was it used?** Check the provider's audit/usage view for the exposure window:
  CloudTrail (AWS), activity logs, Stripe request logs, LLM usage dashboards, DB
  connection logs. Note unfamiliar IPs, spikes, unusual operations.
- **What could it reach?** Write down the key's actual scope. This is where scoped keys
  ([secrets-management](../../standards/secrets-management.md)) pay off - an
  over-broad key means assessing everything it *could* have touched
  ([ir-process §3](../ir-process.md#3-assess-scope)).
- **Billing check** now and again in 24h (cost is the classic abuse signal -
  [cloud-infrastructure](../../standards/cloud-infrastructure.md)).
- **Hunt siblings:** the same mistake usually leaked more than one secret. Scan the
  repo/history (`gitleaks detect`), the same log stream, the same chat thread.

## If usage is confirmed

- Escalate severity; treat every resource the key could reach as compromised:
  data → [unauthorized-access](unauthorized-access.md) +
  [user-data-exposure](user-data-exposure.md); infrastructure →
  [server-compromise](server-compromise.md); check for attacker persistence (new keys,
  users, webhooks created *with* your key - e.g. CloudTrail `CreateAccessKey`,
  `CreateUser` events).
- Report abuse to the provider (they refund crypto-mining bills surprisingly often when
  notified promptly).

## Remediate & prevent

- Root-cause the leak path, then close it in the *system*, not by resolving to be
  careful: pre-commit scanning missing → add gitleaks hook; push protection off → on;
  key in client bundle → move server-side; logged secret → logger redaction
  ([logging-monitoring](../../standards/logging-monitoring.md)); pasted in prompt →
  agent workspace hygiene ([ai-llm-security](../../standards/ai-llm-security.md)).
- Narrow the replacement key's scope while you're there.
- [Post-incident review](../ir-process.md#7-post-incident-review) - even for
  caught-by-push-protection near-misses.
