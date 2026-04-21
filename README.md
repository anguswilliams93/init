# init-agent-customization

A portable `/init`-style skill that bootstraps AI-agent customisations for any codebase, working the same way across **GitHub Copilot**, **Claude Code**, and **OpenAI Codex**.

Drop it into a repo, invoke it, and you get a minimal, discoverable set of instructions, skills, prompts, and subagents — tuned to what your codebase actually contains, with no tool lock-in.

---

## Why

Every AI coding tool reads rules from a different file:

| Tool | Reads | Sub-tree |
|---|---|---|
| GitHub Copilot | `.github/copilot-instructions.md` | `.github/{instructions,skills,prompts,agents,hooks}/` |
| Claude Code | `CLAUDE.md` | `.claude/{agents,commands,skills}/` |
| OpenAI Codex | `AGENTS.md` | honoured recursively |

Maintaining three copies of the same rules gets stale fast. This skill uses a **one-canonical-document + root-stubs** pattern so there's exactly **one place** to edit, and every tool picks it up.

---

## What it produces

```
your-repo/
├── AGENTS.md                          # stub → canonical (Codex)
├── CLAUDE.md                          # stub → canonical (Claude Code)
└── .github/
    ├── copilot-instructions.md        # canonical rule set
    ├── instructions/                  # language/domain standards (applyTo globs)
    ├── skills/                        # reusable templates & workflows
    ├── prompts/                       # slash-command workflows
    ├── agents/                        # specialist subagents
    └── hooks/                         # validation scripts (optional)
```

Only folders and files the skill can justify from your codebase get created — nothing speculative.

---

## Installation

### Option A — Vendor the skill into an existing `.github/` tree

```powershell
# From your repo root
git clone https://github.com/anguswilliams93/init.git .tmp-init
Copy-Item -Recurse .tmp-init\init-agent-customization .github\skills\
Remove-Item -Recurse -Force .tmp-init
```

### Option B — Reference it directly

Point your agent at [init-agent-customization/SKILL.md](./init-agent-customization/SKILL.md) and follow the workflow manually.

### Option C — Pull as a git submodule

```bash
git submodule add https://github.com/anguswilliams93/init.git .github/skills/init-agent-customization-upstream
```

---

## Usage

Ask your agent any of:

- *"/init this codebase"*
- *"Bootstrap agent customisations for this repo"*
- *"Set up AGENTS.md and CLAUDE.md that work with our existing copilot-instructions"*
- *"Scaffold `.github` customisations — we use both Copilot and Claude Code"*

The skill then runs a 5-phase workflow:

1. **Discover** (read-only) — inventory languages, build commands, existing rules, directory shape
2. **Propose** — present a table of what will be created/merged/left alone; wait for your approval
3. **Scaffold** — create only the folders justified by discovery
4. **Generate** — populate the canonical doc + seed minimum-viable sub-files
5. **Verify** — follow every link, confirm stubs resolve, report a diff

---

## What's in this repo

| Path | Purpose |
|---|---|
| [init-agent-customization/SKILL.md](./init-agent-customization/SKILL.md) | The skill itself — 5-phase workflow |
| [init-agent-customization/templates.md](./init-agent-customization/templates.md) | Copy-adapt skeletons for the canonical doc, root stubs, instruction files, skills, prompts, and agents |
| [init-agent-customization/portability-rules.md](./init-agent-customization/portability-rules.md) | Cross-tool compatibility table, file placement rules, merge-vs-overwrite policy |

---

## Design principles

1. **One canonical document** — never duplicate rules across `copilot-instructions.md`, `AGENTS.md`, `CLAUDE.md`. Stubs link to the canonical file.
2. **Link, don't embed** — existing `README.md` / `CONTRIBUTING.md` get linked, not copied.
3. **Minimal by default** — every folder and file must be justified by discovery. Simplicity First.
4. **Portable frontmatter only** — use keys all three tools tolerate (`name`, `description`, `applyTo`, `tools`). Unknown keys are ignored silently.
5. **Workspace-relative paths** — no `file://`, no absolute paths.
6. **Ask before overwriting** — merge existing customisations, never destroy.

---

## What it won't do

- Overwrite existing customisations silently — merges, then shows a diff
- Create empty placeholder files or speculative folders
- Exceed ~200 lines in `copilot-instructions.md` — splits into linked instruction files if bigger
- Move between phases without your confirmation
- Write application code (it only writes customisation files)
- Invent conventions your codebase does not already use

---

## Tool compatibility quick reference

Supported frontmatter keys across all three tools:

| Key | Copilot | Claude | Codex |
|---|---|---|---|
| `name` | yes | yes | ignored |
| `description` | yes (used for discovery) | yes | ignored |
| `applyTo` | yes (glob) | ignored | ignored |
| `tools` | yes | yes | ignored |
| `mode` | yes (prompts only) | ignored | ignored |

Full compatibility matrix, gotchas, and merge rules: [portability-rules.md](./init-agent-customization/portability-rules.md).

---

## Contributing

Issues and PRs welcome. Keep changes surgical and the design principles intact.

---

## Licence

MIT.
