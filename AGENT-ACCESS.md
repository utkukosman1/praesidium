# Agent Access: Reaching This Repository from a Project

Projects reference this repository by path instead of copying it (see
[README](README.md)). That only works if the coding agent working inside the project
can actually read files at that path. Whether it can depends on the tool, not on this
system - here is the decision guide.

## The three situations

### 1. Local agents that can read arbitrary paths (the default assumption)

Most local coding agents (CLI or IDE-based) have a file-read tool that accepts any
absolute path on the machine. Two common behaviors:

- It just works.
- The tool asks for permission the first time it reads outside the project folder.
  Approve it once, or add this repository's folder to the tool's allowed
  directories / permissions configuration so it never asks again.

No extra setup beyond the path in the project's `AGENTS.md` security section.

### 2. Agents sandboxed to the project workspace

Some tools refuse to read anything outside the open project. The fallback is to bring
the central repo inside the workspace as a read-only reference copy:

```
git clone https://github.com/utkukosman1/praesidium.git .praesidium
```

Then:

- add `.praesidium/` to the project's `.gitignore` (it is reference material, not part
  of the project),
- change the path in the project's `AGENTS.md` security section to `./.praesidium`,
- run `git pull` inside `.praesidium/` occasionally to pick up updated standards.

A git submodule achieves the same with stricter version pinning, at the cost of the
usual submodule friction. For a solo workflow the plain clone is usually enough.

### 3. Cloud / remote agents

Agents running in a remote environment can never see a local desktop path; they only
have the project clone. Use the same clone fallback as above, with one extra step:
this repository is private, so the remote environment needs credentials to clone it
(a narrowly-scoped access token stored in the environment's secret store, used by a
setup script). Never embed that token in the project repo itself
([secrets-management](standards/secrets-management.md)).

## Verifying the link works

At project kickoff, ask the agent: **"Read the central security repository's
`AGENTS.md` and state rule 1."** If it answers with the secrets rule, the link works.
If it reports that it cannot access the path, switch to the clone fallback above. One
question, ten seconds, no surprises later.

## The invariant

The path in the project's security section is just an address. Pointing it at the
local folder, at `./.praesidium`, or at wherever a remote environment cloned it
changes nothing about how the system works - the constitution, routing table, and
standards are the same files either way. Keep exactly **one writable source of truth**
(this repository and its `main` branch on GitHub); every clone inside a project is
read-only reference material that gets refreshed, never edited.
