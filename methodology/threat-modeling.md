# Threat Modeling Method

> **Purpose:** a repeatable, half-day-sized method to figure out what can go wrong in a
> specific product *before* building it, so security effort goes where it matters.
> **Output:** a filled-in [PROJECT-THREAT-MODEL.md](../templates/PROJECT-THREAT-MODEL.md)
> living in the project repo.
> **Background reading:** [learning/01-security-mindset.md](../learning/01-security-mindset.md).

Threat modeling answers four questions (Shostack's frame):

1. What are we building?
2. What can go wrong?
3. What are we going to do about it?
4. Did we do a good enough job?

For a solo founder, the first pass should take **2–4 hours**, not days. A rough model you
actually maintain beats a perfect one you never look at again.

## Step 1 - What are we building? (30–45 min)

Describe the system as data flows, in text or a simple diagram:

- **Assets:** what would hurt if stolen, altered, or destroyed? User data, credentials,
  payment info, API keys, your reputation, the AI agent's capabilities. Classify each:
  *critical / confidential / internal / public* (see
  [privacy-data-protection](../standards/privacy-data-protection.md) for classification).
- **Entry points:** every way data or commands get in - API endpoints, forms, file
  uploads, webhooks, OAuth callbacks, admin panels, CI/CD, third-party integrations,
  content fed to an LLM.
- **Trust boundaries:** every line where the level of trust changes - browser↔server,
  server↔database, your code↔third-party API, user content↔LLM prompt, LLM output↔tool
  execution. Threats concentrate at boundaries.

## Step 2 - What can go wrong? (60–90 min)

Walk each entry point and trust boundary through **STRIDE**, asking "how would someone…":

| Letter | Threat | Question to ask | Typical standard |
|---|---|---|---|
| S | Spoofing | …pretend to be another user or service? | [authentication](../standards/authentication.md) |
| T | Tampering | …modify data or requests they shouldn't? | [api-web-security](../standards/api-web-security.md), [database-security](../standards/database-security.md) |
| R | Repudiation | …deny having done something, with no trace left? | [logging-monitoring](../standards/logging-monitoring.md) |
| I | Information disclosure | …see data they shouldn't? | [authorization](../standards/authorization.md), [privacy](../standards/privacy-data-protection.md) |
| D | Denial of service | …make it unavailable or unaffordably expensive? | [api-web-security](../standards/api-web-security.md) (rate limits), [cloud-infrastructure](../standards/cloud-infrastructure.md) |
| E | Elevation of privilege | …do something only an admin/owner should? | [authorization](../standards/authorization.md) |

For AI features, additionally walk the scenarios in
[ai-llm-security](../standards/ai-llm-security.md): prompt injection at every place
untrusted content reaches the model, and abuse of every tool the model can invoke.

Don't aim for completeness. Aim for the **top 5–10 threats** that are plausible for your
product and attacker population. A pre-revenue SaaS's realistic attackers are: automated
scanners, credential-stuffing bots, opportunistic attackers who find a leaked key, and
curious users poking at the API - not nation states.

## Step 3 - What are we going to do about it? (30–60 min)

For each identified threat, pick exactly one:

- **Mitigate** - name the control and the standard it comes from. Most threats end here,
  and most mitigations are already required by the standards (that's the point of having
  them).
- **Accept** - consciously take the risk. Requires a
  [security decision record](security-decision-records.md) with a revisit condition
  ("revisit when we have >100 users / store payment data / add a second tenant").
- **Avoid** - don't build the risky feature, or build it differently.
- **Transfer** - push it to a provider (use Stripe so you never hold card numbers; use a
  managed auth service). Transferring is often the right call for a solo founder.

Assign each threat a rough risk = **likelihood × impact** (high/medium/low is enough) and
prioritize mitigation work accordingly.

## Step 4 - Did we do a good enough job?

- Every asset classified? Every entry point walked through STRIDE? Every threat has a
  decision (not a TODO)?
- Does the [pre-launch checklist](../checklists/pre-launch.md) cover verifying the
  mitigations you chose?
- **Revisit triggers** - update the model when any of these happen: new entry point
  (endpoint category, integration, upload), new data class stored (payments, health,
  minors), new AI capability or tool, first paying customer, an incident or near-miss.
  A 15-minute delta update, not a redo.

## Anti-patterns

- Modeling threats you can't rank ("quantum computers break TLS") while missing "the
  service-role key is in the frontend bundle".
- Writing the model once and never opening it again - stale models are actively
  misleading. Tie updates to the revisit triggers above.
- Treating the model as a compliance artifact. Its only purpose is to change what you
  build and test.

## Sources

- Adam Shostack, *Threat Modeling: Designing for Security* (the four-question frame)
- OWASP Threat Modeling Cheat Sheet - https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html
- Threat Modeling Manifesto - https://www.threatmodelingmanifesto.org/
- Microsoft STRIDE - https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats
