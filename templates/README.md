# Templates - How They Connect Projects to This Repository

These four templates are the **only** files that leave this repository. They get copied
into each new project, renamed, and filled with project-specific content. Everything else
(standards, checklists, methodology, incident response) stays here and is *referenced* by
the copies - one source of truth, no syncing.

| Template | Copied to (in project) | Contains | Filled in |
|---|---|---|---|
| [PROJECT-AGENTS.md](PROJECT-AGENTS.md) | `AGENTS.md` | Pointer to this repo + when to consult it + project quirks | At kickoff, ~10 minutes |
| [PROJECT-SECURITY.md](PROJECT-SECURITY.md) | `SECURITY.md` | Project security architecture, data classes, exceptions | At kickoff, grows over time |
| [PROJECT-THREAT-MODEL.md](PROJECT-THREAT-MODEL.md) | `THREAT-MODEL.md` | The project's threat model | During the [threat modeling session](../methodology/threat-modeling.md) |
| [SECURITY-DECISION.md](SECURITY-DECISION.md) | `security-decisions/NNN-title.md` | One security decision each | Whenever a [decision warrants a record](../methodology/security-decision-records.md) |

## Division of responsibility

- **Central repository:** what is true for every project - requirements, procedures,
  education. Never contains project details.
- **Project copies:** what is true for this product only - its assets, its threats, its
  architecture, its accepted risks. Never restate central standards; link to them.

If you find yourself writing general security guidance inside a project's `SECURITY.md`,
stop - it belongs in a central standard. If you find project details creeping into a
central standard, same in reverse.

## Copy steps for a new project

```
# from the new project's root (adjust the central repo path if it moves)
cp "C:\Users\Utku\Desktop\security for apps\templates\PROJECT-AGENTS.md"       AGENTS.md
cp "C:\Users\Utku\Desktop\security for apps\templates\PROJECT-SECURITY.md"     SECURITY.md
cp "C:\Users\Utku\Desktop\security for apps\templates\PROJECT-THREAT-MODEL.md" THREAT-MODEL.md
mkdir security-decisions
```

Then fill in the `<placeholders>`, delete the instruction comments, and run
[checklists/project-kickoff.md](../checklists/project-kickoff.md).

Placeholders use `<angle brackets>`; instructions to the filler are in
`<!-- HTML comments -->` and should be deleted once followed.
