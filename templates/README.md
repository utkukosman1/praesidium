# Templates - How They Connect Projects to This Repository

These templates are the **only** content that leaves this repository. It goes into each
new project and gets filled with project-specific content there. Everything else
(standards, methodology, checklists, incident response) stays here and is *referenced*
by the project copies - one source of truth, no syncing.

| Template | Goes into (in project) | Contains | Filled in |
|---|---|---|---|
| [PROJECT-AGENTS.md](PROJECT-AGENTS.md) | the `## Security` **section** of the project's own `AGENTS.md` | Pointer to this repo + when to consult it + project security facts | At kickoff, ~10 minutes |
| [PROJECT-SECURITY.md](PROJECT-SECURITY.md) | `SECURITY.md` (copied whole) | Project security architecture, data classes, exceptions | At kickoff, grows over time |
| [PROJECT-THREAT-MODEL.md](PROJECT-THREAT-MODEL.md) | `THREAT-MODEL.md` (copied whole) | The project's threat model | During the [threat modeling session](../methodology/threat-modeling.md) |
| [SECURITY-DECISION.md](SECURITY-DECISION.md) | `security-decisions/NNN-title.md` (one copy per decision, later) | One security decision each | Whenever a [decision warrants a record](../methodology/security-decision-records.md) |

## The AGENTS.md rule

A project's `AGENTS.md` **belongs to the project**: build/run/test commands, code
conventions, architecture notes - whatever its coding agents need day to day. Praesidium
does not replace that file. It contributes exactly one section to it: the `## Security`
section from [PROJECT-AGENTS.md](PROJECT-AGENTS.md). If the project has no `AGENTS.md`
yet, create one with this section in it and add general project instructions above it
as they accumulate.

## Division of responsibility

- **Central repository:** what is true for every project - requirements, procedures,
  education. Never contains project details.
- **Project copies:** what is true for this product only - its assets, its threats, its
  architecture, its accepted risks. Never restate central standards; link to them.

If you find yourself writing general security guidance inside a project's `SECURITY.md`
or its `AGENTS.md` security section, stop - it belongs in a central standard. If you
find project details creeping into a central standard, same in reverse.

## Setup steps for a new project

1. Copy the two whole-file templates and create the decisions folder (from the new
   project's root; adjust the central path if it moves):

```
cp "C:\Users\Utku\Desktop\security for apps\templates\PROJECT-SECURITY.md"     SECURITY.md
cp "C:\Users\Utku\Desktop\security for apps\templates\PROJECT-THREAT-MODEL.md" THREAT-MODEL.md
mkdir security-decisions
```

2. Open [PROJECT-AGENTS.md](PROJECT-AGENTS.md), copy everything **below its instruction
   comment**, and paste it into the project's `AGENTS.md` (create the file if the
   project doesn't have one).
3. Fill in the `<placeholders>`, delete the instruction comments, and run
   [checklists/project-kickoff.md](../checklists/project-kickoff.md).
4. Verify the link: ask the agent to read the central repo's `AGENTS.md` and state
   rule 1. If it can't reach the path, use the fallback in
   [AGENT-ACCESS.md](../AGENT-ACCESS.md).

Placeholders use `<angle brackets>`; instructions to the filler are in
`<!-- HTML comments -->` and should be deleted once followed. `SECURITY-DECISION.md` is
**not** copied at setup - it is copied later, once per decision.
