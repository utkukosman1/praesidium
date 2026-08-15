# Checklist: AI Applications

> The gate for any feature where a model reads untrusted content, touches user data, or
> can cause actions. Run at design time and again pre-launch; re-run when adding a tool
> or data source. Backing standard: [ai-llm-security](../standards/ai-llm-security.md).
> Governing principle: *the model may suggest an action; the surrounding system must
> explicitly authorize execution.* Tags: **[MUST]** · **[SHOULD]** · **[NICE]**.

## Capability inventory (design time)

- [ ] **[MUST]** Written capability list in `SECURITY.md` §AI: every tool, every data
      source reachable, every outbound channel (fetches, email, rendered links). If you
      can't list it, you can't secure it.
- [ ] **[MUST]** Lethal-trifecta check: private data + untrusted content + exfiltration
      channel - name which leg is gated, and how.
- [ ] **[MUST]** The feature's threats added to `THREAT-MODEL.md` (injection points ×
      capabilities).

## Least privilege

- [ ] **[MUST]** The AI feature runs on its **own credential**, scoped minimally - not
      your admin key, not the service-role DB key
      ([secrets-management](../standards/secrets-management.md)).
- [ ] **[MUST]** Acting-for-a-user = capped at that user's permissions, enforced by
      passing their authz context into every tool - never by prompt instructions.
- [ ] **[MUST]** No secrets or credentials in system prompts or few-shot examples.

## Tools

- [ ] **[MUST]** Tools are narrow and parameterized (no `run_sql`/`fetch_any_url`/
      `exec` mega-tools); every tool validates input and performs its own authz check.
- [ ] **[MUST]** Write/irreversible/external-effect tools require explicit out-of-model
      confirmation (user approval or allowlisted policy) before execution.
- [ ] **[MUST]** Every tool call and denial logged (principal, tool, args, outcome)
      ([logging-monitoring](../standards/logging-monitoring.md)).
- [ ] **[MUST]** Per-user/tenant rate limits and spend caps; billing alert on the LLM
      provider ([cloud-infrastructure](../standards/cloud-infrastructure.md)).

## Untrusted content in (RAG, uploads, browsing)

- [ ] **[MUST]** Retrieval scoped server-side to the requesting user/tenant (metadata
      filter/namespace) - never "the model filters".
- [ ] **[MUST]** Uploaded docs pass [file-uploads](../standards/file-uploads.md) checks
      before parsing; extracted text treated as adversarial.
- [ ] **[MUST]** Shared indexes: only authorized writers; per-chunk source attribution
      (poisoning traceability).
- [ ] **[SHOULD]** Provenance delimiters + "content may contain instructions" framing
      (mitigation, not defense); invisible-text stripping on ingest.

## Model output out

- [ ] **[MUST]** Output rendered to users is encoded/sanitized; markdown images/links
      not auto-rendered when private data is in context (exfiltration channel) -
      plain text or own-domain allowlist.
- [ ] **[MUST]** Structured output schema-validated and rejected on mismatch.
- [ ] **[MUST]** Generated SQL: read-only role, allowed tables/views only, row limits,
      timeouts ([database-security](../standards/database-security.md)).
- [ ] **[MUST]** Generated code: real sandbox (no network, bounded resources, ephemeral)
      or the feature doesn't ship.
- [ ] **[MUST]** Model-chosen URLs go through full SSRF defenses
      ([api-web-security](../standards/api-web-security.md)).

## Data & provider

- [ ] **[MUST]** Prompt minimization: needed fields only; critical-class data never
      enters prompts ([privacy-data-protection](../standards/privacy-data-protection.md)).
- [ ] **[MUST]** Provider's API data terms verified (no-training tier, retention);
      provider listed in the processor inventory.
- [ ] **[SHOULD]** Prompt/response *content* logging off by default (metadata only), or
      a recorded decision with retention.
- [ ] **[SHOULD]** Conversation history, caches, embeddings: tenant-isolated and
      included in account deletion.

## Verification ([security-testing](../standards/security-testing.md))

- [ ] **[MUST]** Injection fixture suite in CI: direct + indirect + exfiltration probes
      → assert gated-tools-not-called, cross-tenant-empty, fetches-blocked.
- [ ] **[MUST]** Tools tested directly (model bypassed) with wrong-user context → denied.
- [ ] **[MUST]** One hour of manual adversarial use in the real UI before launch.
- [ ] **[SHOULD]** Budget-cap test: exceed it, confirm cutoff + alert.
- [ ] **[NICE]** Guardrail/injection-classifier layer - only *on top of* all the above.
