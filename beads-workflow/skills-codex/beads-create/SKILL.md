---
name: beads-create
description: Use when the user asks Codex to create, file, or draft a bd/beads issue. Produces a self-contained issue with description, acceptance criteria, design when useful, priority, type, and triage labels.
---

# Beads Create

Use this workflow when the user asks to create or file a beads issue, for example:

- "create a bead for this"
- "file a bd issue for the bug"
- "turn this plan into a beads issue"

## Workflow

1. Determine the issue title from the user's request.
2. Determine the issue type:
   - `bug` for broken behavior.
   - `feature` for new user-facing capability.
   - `task` for implementation, refactoring, tests, docs, or maintenance work.
3. Determine priority:
   - `0` critical: security, data loss, broken builds, production outage.
   - `1` high: major feature or important bug.
   - `2` medium: default priority.
   - `3` low: polish or optimization.
   - `4` backlog: future idea.
4. Ask a concise clarifying question if type, priority, or scope cannot be inferred safely.
5. Write a self-contained description that explains:
   - What needs to happen.
   - Why it matters.
   - What is in scope.
   - What is explicitly out of scope, when relevant.
6. Write acceptance criteria as testable markdown checklist items. Prefer Given/When/Then phrasing when it fits.
7. Write a design section when implementation approach matters. Include likely files, classes, migrations, policies, tests, or commands.
8. Create the issue with:

```bash
bd create "<title>" \
  --type=<type> \
  --priority=<priority> \
  --description="<description>" \
  --acceptance="<acceptance criteria>" \
  --design="<design>" \
  --labels needs-triage \
  --json
```

9. Confirm the created issue id and summarize the fields populated.

## Rules

- Every issue must be self-contained for a fresh agent session.
- Do not cram acceptance criteria or design into the description field.
- Do not leave acceptance criteria empty.
- Use one issue per concern. Split unrelated work into separate beads.
- New issues start with `needs-triage` unless the user explicitly says the issue has already been triaged.
- Use `--json` for `bd` commands whenever available.
