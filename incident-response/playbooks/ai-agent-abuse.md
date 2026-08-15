# Playbook: AI Agent Abuse

> **Open when:** an AI feature did something it shouldn't have - a prompt injection
> made it disclose other users' data or its system context, an agent's tools were
> driven to unintended actions (sent messages, modified data, fetched internal URLs),
> generated code/SQL escaped its bounds, or costs spiked from automated abuse
> (denial-of-wallet). Signals: tool-call logs with odd patterns, a user report/screenshot,
> cost alerts, content in responses that shouldn't be reachable.
> Governing frame ([ai-llm-security](../../standards/ai-llm-security.md)): the model was
> *never* trusted - so the incident is by definition a failure of the **surrounding
> system's** gating, and that's where both scoping and fixes live.

## Immediate (minutes)

1. **Log** the trigger (save the exact conversation/request if you have it - it's the
   exploit payload).
2. **Contain by capability, smallest sufficient first:**
   - One tool abused → disable that tool.
   - Feature-wide → feature flag off / model credential revoked.
   - Cost attack → per-user/tenant caps down, block abusing accounts, provider spend
     cap checked.
   - Ingested malicious content (doc/RAG chunk driving the behavior) → quarantine that
     content (remove from index) - it re-attacks every retrieval until removed.
3. If the agent's credential had **more access than this feature needed**, treat the
   surplus as exposed and rotate ([leaked-credentials](leaked-credentials.md)) - this
   is where over-permissioning gets expensive.

## Investigate (same day)

Tool-invocation and denial logs (the ones
[ai-llm-security](../../standards/ai-llm-security.md) mandates) are the primary source:

- **Reconstruct the exploit:** which input (user message / document / retrieved chunk /
  tool result) carried the injection → what the model then did. Save the chain.
- **Blast radius by capability, not by conversation:** enumerate what the abused
  tools/credential *could* reach; then mine logs for what was actually invoked across
  **all sessions** in the window - one working injection is usually tried repeatedly
  (same payload shape, many accounts/documents).
- **Data disclosure check:** did responses carry other tenants'/users' data, system
  prompt contents (embarrassing but low-harm unless it held secrets - it shouldn't
  have), or exfiltration artifacts (markdown-image URLs with data in query strings -
  grep response logs for them)?
- **Actions check:** for write-capable tools, list all executions in the window and
  verify each against its confirmation/authorization record; anything unconfirmed is
  attacker action - undo/repair data accordingly.
- Cross-route as findings dictate: user data disclosed →
  [user-data-exposure](user-data-exposure.md); SSRF reached internal services →
  [server-compromise](server-compromise.md) scoping; generated code escaped sandbox →
  same, for the sandbox host.

## Remediate & prevent

Fix the *gate*, not the prompt. Map the failure to the control that was missing -
almost always one of these ([ai-llm-security](../../standards/ai-llm-security.md) /
[ai-applications checklist](../../checklists/ai-applications.md)):

- Disclosure across users/tenants → retrieval-time authz scoping was absent/broken;
  fix in the retrieval layer, add the cross-tenant negative test.
- Unintended write action → the out-of-model confirmation gate was missing/bypassable;
  add/repair it - never "strengthen the system prompt" as the fix.
- Exfiltration via rendered output → disable auto-rendered URLs/images with private
  data in context.
- Tool did too much → narrow it (parameterized, authz inside) or split it.
- Cost abuse → caps + alerts per user/tenant, provider hard limit.
- System-prompt hardening, injection classifiers → optional *additional* layers, never
  the remediation of record.

Then:

- **Add the exploit to the injection fixture suite** - the saved payload chain becomes
  a permanent CI test asserting the gate holds
  ([security-testing](../../standards/security-testing.md)).
- Re-run the [ai-applications checklist](../../checklists/ai-applications.md) against
  the feature - one gate failing often means siblings are missing.
- Update the capability list in the project's `SECURITY.md` §AI if it had drifted from
  reality (it usually has - that drift *is* a finding).
- Watch tool-denial and cost logs at elevated attention for two weeks; injection
  attempts recur and mutate.
- [Post-incident review](../ir-process.md#7-post-incident-review), plus one AI-specific
  question: **did this feature need the lethal-trifecta combination it had** (private
  data + untrusted content + outbound channel), or can a leg be removed permanently?
