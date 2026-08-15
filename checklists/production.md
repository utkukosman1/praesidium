# Checklist: Production (recurring operations)

> Security work after launch, on a calendar - because entropy, not attackers, is the
> default adversary: dependencies age, alerts pile up, accepted risks quietly expire.
> Put the monthly block (~30–60 min) and quarterly block (~half a day) in your actual
> calendar; a recurring checklist without a calendar slot doesn't exist.
> Tags: **[MUST]** · **[SHOULD]** · **[NICE]**.

## Continuous (automation does it; you respond)

- [ ] **[MUST]** Security alerts triaged within days, not months: Dependabot/Renovate
      criticals, secret-scanning hits, error-tracker spikes, billing anomalies
      ([cicd-supply-chain](../standards/cicd-supply-chain.md),
      [logging-monitoring](../standards/logging-monitoring.md)).
- [ ] **[MUST]** Malicious-package advisories affecting you → treat as incident, not
      chore ([dependency-compromise playbook](../incident-response/playbooks/dependency-compromise.md)).

## Monthly (~30–60 min)

- [ ] **[MUST]** Dependency updates merged (security immediately, grouped others now);
      base images/runtime patched or redeployed
      ([cicd-supply-chain](../standards/cicd-supply-chain.md),
      [cloud-infrastructure](../standards/cloud-infrastructure.md)).
- [ ] **[MUST]** Skim security-relevant logs/metrics: auth-failure patterns, authz-denial
      spikes, rate-limit trips, LLM spend outliers - anything odd gets 15 minutes of
      looking ([logging-monitoring](../standards/logging-monitoring.md)).
- [ ] **[SHOULD]** Alert health: did every alert this month deserve attention? Tune or
      delete the ones that didn't.

## Quarterly (~half a day)

- [ ] **[MUST]** Run the [security-review checklist](security-review.md) (it includes
      threat-model freshness and tripped decision-record triggers).
- [ ] **[MUST]** Backup restore drill ([database-security](../standards/database-security.md)).
- [ ] **[MUST]** Access audit: list every credential, key, OAuth grant, collaborator,
      and third-party integration across cloud/GitHub/DB/providers - remove the unused;
      answer "blast radius if leaked?" for what remains
      ([cloud-infrastructure](../standards/cloud-infrastructure.md),
      [secrets-management](../standards/secrets-management.md)).
- [ ] **[MUST]** Retention jobs actually deleting: spot-check oldest rows/files/log
      events against stated policy ([privacy-data-protection](../standards/privacy-data-protection.md)).
- [ ] **[SHOULD]** Platform security-advisor pages reviewed (cloud console, GitHub
      security tab); ZAP baseline re-run
      ([security-testing](../standards/security-testing.md)).
- [ ] **[SHOULD]** Unused dependencies pruned (`knip`/`deptry`).

## Yearly (~a day)

- [ ] **[MUST]** Rotate long-lived credentials that survived the year; verify each
      rotation procedure still works ([secrets-management](../standards/secrets-management.md)).
- [ ] **[MUST]** Tabletop drill: pick one
      [incident playbook](../incident-response/playbooks/), walk it for 30 minutes as if
      real; fix what confused you ([incident-response](../incident-response/README.md)).
- [ ] **[SHOULD]** Central-repo sweep: skim standards against their sources for drift;
      AI standard especially ([README §Maintaining](../README.md#maintaining-this-repository)).
- [ ] **[SHOULD]** Revisit the pentest question if revenue/data grew
      ([security-testing](../standards/security-testing.md) layer 4).
- [ ] **[NICE]** Re-read [learning/](../learning/README.md) topics that felt shaky during
      the year's incidents and reviews.
