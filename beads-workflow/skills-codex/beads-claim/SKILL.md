---
name: beads-claim
description: Use when the user asks Codex to claim, start, pick up, or begin work on a bd/beads issue. Reads the issue, checks workflow readiness, claims it, removes triage labels, summarizes the work, and appends a session note.
---

# Beads Claim

Use this workflow when the user asks to claim or start a beads issue, for example:

- "claim bd-123"
- "start work on bd-123"
- "pick up this beads issue"

The user should provide an issue id. If they do not, ask for it.

## Workflow

1. Read the issue with `bd show <id> --json`.
2. Inspect every field: title, description, design, acceptance criteria, notes, dependencies, and labels.
3. Stop and warn the user if any of these are true:
   - The issue has unresolved `blocks` dependencies.
   - The issue has the `needs-info` label.
   - The issue has the `needs-triage` label.
   - The issue has the `wontfix` label.
4. If the issue is ready, claim it with `bd update <id> --claim --json`.
5. Remove triage labels with:

```bash
bd update <id> \
  --remove-label=needs-triage \
  --remove-label=ready-for-agent \
  --remove-label=ready-for-human \
  --remove-label=needs-info \
  --json
```

6. Append a session note with:

```bash
bd update <id> --append-notes="Claimed. Starting implementation." --json
```

7. Summarize the issue for the user:
   - What needs to be implemented.
   - Acceptance criteria.
   - Dependencies and blockers.
   - Relevant notes from prior sessions.
   - Current labels.

## Rules

- Never use `bd update <id> --notes`; it overwrites existing notes.
- Use `--append-notes` for new session context.
- Do not write code until readiness checks and claiming are complete.
- If the issue is more than a small single-file change and does not already have a clear design, propose a short implementation plan before editing files.
