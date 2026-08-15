# Personal Application Security Repository

The central security source of truth for all of my software products. It holds reusable
security knowledge, standards, procedures, and templates. Individual projects do **not**
copy this repository - they reference it, and keep only their own project-specific
security decisions locally.

## What this is

- A **security constitution** for AI coding agents ([AGENTS.md](AGENTS.md)) - hard rules
  plus a routing table pointing to the right standard for each topic.
- **Technical standards** ([standards/](standards/)) - what to do and what never to do for
  authentication, authorization, cryptography, secrets, APIs, databases, uploads, cloud,
  CI/CD, logging, privacy, testing, and AI/LLM applications.
- **Reusable methods** ([methodology/](methodology/)) - how to threat-model, make security
  architecture choices, and record security decisions.
- **Project templates** ([templates/](templates/)) - the four files copied into each new
  project and filled in there.
- **Checklists** ([checklists/](checklists/)) - gates for kickoff, development, review,
  launch, production, and AI features, tagged [MUST]/[SHOULD]/[NICE].
- **Incident response** ([incident-response/](incident-response/)) - a solo-founder-sized
  emergency card, process, and per-scenario playbooks.
- **Learning** ([learning/](learning/)) - a security curriculum for me, explaining the
  concepts behind the standards from first principles.

## What this is not

- Not an application; there is no code to run here.
- Not a compliance framework or enterprise security program.
- Not a place for project-specific content - no product threat models, no per-project
  decisions, no environment details. Those live inside each project.
- Not a promise of security. Following it reduces risk; nothing eliminates it.

## Directory roles

| Directory | Audience | Purpose |
|---|---|---|
| [AGENTS.md](AGENTS.md) | AI agents | Rules + routing. Read first, always. |
| [standards/](standards/) | Agents + me while building | Prescriptive: requirements, implementation guidance, common mistakes, verification |
| [methodology/](methodology/) | Me at design time | Repeatable methods: threat modeling, architecture decisions, decision records |
| [templates/](templates/) | Copied into projects | The only files that leave this repository |
| [checklists/](checklists/) | Me at each project stage | Actionable gates linked back to standards |
| [incident-response/](incident-response/) | Me under pressure | Emergency card → process → scenario playbooks |
| [learning/](learning/) | Me | Education: why the standards say what they say |
| [docs-tr/](docs-tr/) | Me | Turkish quick guide to how this whole system works |

Rule of thumb: **standards prescribe, learning explains.** If you want the rule, read the
standard; if you want to understand it, read the linked learning doc.

## Starting a new project

1. **Wire in the templates** from [templates/](templates/): copy `PROJECT-SECURITY.md`
   → `SECURITY.md` and `PROJECT-THREAT-MODEL.md` → `THREAT-MODEL.md`; paste the
   `## Security` section from `PROJECT-AGENTS.md` into the project's **own** `AGENTS.md`
   (create it if missing - the rest of that file stays the project's: build commands,
   conventions, etc.). (`SECURITY-DECISION.md` is copied later, once per decision, into
   the project's `security-decisions/` folder.)
2. **Fill in the security section** - mainly the absolute path to this repository.
3. **Run the kickoff checklist**: [checklists/project-kickoff.md](checklists/project-kickoff.md).
4. **Threat-model the project** using [methodology/threat-modeling.md](methodology/threat-modeling.md);
   write the result into the project's `THREAT-MODEL.md`.
5. **Build**, with the agent consulting standards via the routing table, and me using
   [checklists/development.md](checklists/development.md) per feature.
6. **Gate releases** with [checklists/security-review.md](checklists/security-review.md)
   and [checklists/pre-launch.md](checklists/pre-launch.md); run
   [checklists/production.md](checklists/production.md) on a schedule after launch.

**What gets copied vs referenced:** only the template content (two copied files, one
section pasted into the project's `AGENTS.md`, plus decision records as they accrue)
moves into a project and is adapted there. Everything else - standards,
methodology, checklists, incident response, learning - stays here and is referenced by
path. This keeps one source of truth: when a standard improves, every project benefits on
its next consultation, with no sync step.

## How an AI coding agent uses this

```mermaid
flowchart TD
    T["You give the agent a task"] --> PA
    subgraph PROJ["Project repo (e.g. invoicely)"]
        PA["Project AGENTS.md<br>the project's own file: build, tests, conventions<br>+ pasted Security section from praesidium"]
        PC["Project security context<br>SECURITY.md / THREAT-MODEL.md / security-decisions/"]
    end
    subgraph CENT["Central repo (praesidium)"]
        CA["AGENTS.md<br>12 non-negotiable rules + routing table"]
        ST["The one relevant standard<br>standards/*.md"]
    end
    PA -->|"security-sensitive change:<br>go read the central AGENTS.md"| CA
    CA -->|"routing table picks the topic"| ST
    PA -->|"read project decisions first"| PC
    ST --> OUT["Implementation that follows the standard<br>+ negative tests"]
    PC -->|"recorded project decisions<br>override central defaults"| OUT
    OUT -->|"conflict with a standard and no<br>decision record? flag it, don't fix silently"| T
```

1. The project's `AGENTS.md` (its security section) names this repository's path and
   says: read its
   [AGENTS.md](AGENTS.md) first.
2. Before a security-sensitive change, the agent finds the topic in the routing table and
   reads that one standard (not the whole repo).
3. The project's `SECURITY.md` and `THREAT-MODEL.md` override defaults *only* via recorded
   decisions - an agent finding a conflict between a standard and project code must flag
   it, not resolve it silently.
4. The agent applies the standard's requirements, writes the tests the standard calls for,
   and explains any non-obvious security choice it made.

If a tool cannot read files outside the project workspace (some agents are sandboxed,
and remote agents never see local paths), see [AGENT-ACCESS.md](AGENT-ACCESS.md) for
the clone-into-project fallback and a ten-second way to verify the link works.

## Central standards vs project decisions

- **Central (here):** what is true for every project. "Passwords are hashed with
  argon2id." "Model output is untrusted."
- **Project (there):** what is true for one product. "We use magic-link auth, no
  passwords." "Tenant isolation is enforced by X." "We accepted risk Y until we have
  paying users - see decision record 003."
- A project may be **stricter** than a standard freely. Being **weaker** requires a
  [security decision record](templates/SECURITY-DECISION.md) with a revisit condition.
  That's the entire governance model - lightweight on purpose.

## Example workflow, end to end

You start **invoicely**, a SaaS invoicing app with an AI assistant.

1. Wire the templates in; the project `AGENTS.md`'s security section points here.
2. Kickoff checklist: private repo, `.gitignore` covers `.env`, secret scanning on,
   secrets in a manager - done in an hour.
3. Threat model: assets are invoice data (confidential), Stripe keys (critical), the AI
   assistant's tools. Biggest threats: cross-tenant invoice access, prompt injection via
   invoice text making the assistant leak other tenants' data. Both written into
   `THREAT-MODEL.md` with planned mitigations.
4. While building, the agent hits "add invoice download endpoint" → routing table →
   [standards/authorization.md](standards/authorization.md) → implements an object-level
   ownership check and a test where user B requests user A's invoice and gets 404.
5. The AI assistant feature triggers [standards/ai-llm-security.md](standards/ai-llm-security.md)
   and [checklists/ai-applications.md](checklists/ai-applications.md): tools are scoped to
   the current tenant, every write action requires explicit server-side authorization.
6. Security review + pre-launch checklists pass (all [MUST]s green, two [SHOULD]s
   scheduled as issues) → launch. Production checklist runs monthly.
7. Six months later a dependency alert fires →
   [incident-response/playbooks/dependency-compromise.md](incident-response/playbooks/dependency-compromise.md).

## Maintaining this repository

- **When an incident or near-miss happens:** the post-incident review's "what would have
  prevented this" answer becomes a standard/checklist update.
- **When a standard fails you in practice** (unclear, wrong-sized, missing a case): fix it
  then, not later. Each standard has a *Last reviewed* date - touch it when you touch the
  file.
- **Yearly sweep:** skim each standard against its cited sources (OWASP, NIST) for drift;
  update the AI standard more often - that field moves fastest.
- **Version control:** commit changes with a one-line rationale. To use this repo from
  other machines or cloud agents, push it to a **private** GitHub repository
  (`git remote add origin <url> && git push -u origin main`) and pull before relying on it
  elsewhere.
