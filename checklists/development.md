# Checklist: Development (per feature)

> Run per feature/PR - mentally for trivial changes, literally for anything touching the
> [security-sensitive list](../AGENTS.md#what-counts-as-security-sensitive). This is the
> checklist AI agents should be held to as well. Tags: **[MUST]** · **[SHOULD]** · **[NICE]**.

## Every feature

- [ ] **[MUST]** All external input validated server-side against an explicit schema;
      unknown fields rejected ([api-web-security](../standards/api-web-security.md)).
- [ ] **[MUST]** Every new endpoint/query/action has authn *and* object-level authz -
      "who may call this, on which object, enforced where?"
      ([authorization](../standards/authorization.md)).
- [ ] **[MUST]** Negative tests written with the feature: wrong user / wrong tenant /
      no auth / bad input ([security-testing](../standards/security-testing.md) layer 2).
- [ ] **[MUST]** No secrets in code, client bundles, logs, or error messages
      ([secrets-management](../standards/secrets-management.md)).
- [ ] **[MUST]** Queries parameterized; any raw-SQL escape hatch justified in review
      ([database-security](../standards/database-security.md)).
- [ ] **[SHOULD]** New personal-data fields: needed by a named feature, classified in
      `SECURITY.md`, retention considered
      ([privacy-data-protection](../standards/privacy-data-protection.md)).
- [ ] **[SHOULD]** Security-relevant events logged (privileged actions, denials) without
      logging sensitive values ([logging-monitoring](../standards/logging-monitoring.md)).

## When the feature touches…

- [ ] **[MUST]** *Auth flows* → [authentication](../standards/authentication.md)
      requirements + its test list.
- [ ] **[MUST]** *Templating/HTML from user data* → framework escaping intact; any
      bypass (`dangerouslySetInnerHTML`, `|safe`) sanitized and flagged in review
      ([api-web-security](../standards/api-web-security.md)).
- [ ] **[MUST]** *File upload/serving* → [file-uploads](../standards/file-uploads.md)
      full section.
- [ ] **[MUST]** *Server fetching a user-influenced URL* → SSRF defenses
      ([api-web-security](../standards/api-web-security.md)).
- [ ] **[MUST]** *Crypto/tokens/randomness* → the lookup table in
      [cryptography](../standards/cryptography.md); no DIY.
- [ ] **[MUST]** *New dependency* → exact name verified, maintained, actually needed
      ([cicd-supply-chain](../standards/cicd-supply-chain.md)); AI-suggested names
      double-checked.
- [ ] **[MUST]** *Webhooks in* → signature verified before parsing; payload still
      validated; handler idempotent ([api-web-security](../standards/api-web-security.md)).
- [ ] **[MUST]** *Prompts/tools/RAG/model output* →
      [ai-llm-security](../standards/ai-llm-security.md) + tool gating rules.
- [ ] **[SHOULD]** *New infra/IAM* → least-privilege check
      ([cloud-infrastructure](../standards/cloud-infrastructure.md)).

## Working with an AI coding agent

- [ ] **[MUST]** Agent had the project `AGENTS.md` in context (which routes here).
- [ ] **[MUST]** You read the diff of security-sensitive changes yourself - agent
      explanation ≠ review; check especially authz presence and error/edge paths.
- [ ] **[MUST]** Any agent-proposed deviation from a standard → flagged, decided by you,
      recorded ([security-decision-records](../methodology/security-decision-records.md)).
- [ ] **[SHOULD]** Ask the agent "what are the security implications of this change and
      what did you *not* handle?" - the answer is often the review agenda.
