---
name: beads-close
description: Use when the user asks Codex to close, finish, complete, or wrap up a bd/beads issue. Runs relevant quality gates, builds a close reason from the work performed, closes the issue, removes triage labels, and evaluates whether manual QA is needed.
---

# Beads Close

Use this workflow when the user asks to close or finish a beads issue, for example:

- "close bd-123"
- "finish this beads issue"
- "wrap up bd-123"

The user should provide an issue id. If they do not, ask for it.

## Workflow

1. Read the issue with `bd show <id> --json`.
2. Review title, description, acceptance criteria, parent, labels, and notes.
3. Check changed files with `git status --short` and `git diff --name-only`.
4. If PHP files changed, run:

```bash
vendor/bin/pint --dirty --format agent
php artisan test --compact
```

5. If non-PHP code changed, run the smallest relevant project test or build command that proves the change.
6. If quality gates fail, stop and fix them before closing.
7. Inspect recent commits with `git log --oneline -5`.
8. Build a close reason that includes:
   - A brief summary of what changed.
   - The commit hash, PR reference, or a note that the work is uncommitted if the user explicitly wants to close before committing.
9. Close the issue with:

```bash
bd close <id> --reason="<summary>. <commit-ref-or-context>" --json
```

10. Remove any remaining triage labels:

```bash
bd update <id> \
  --remove-label=needs-triage \
  --remove-label=ready-for-agent \
  --remove-label=ready-for-human \
  --remove-label=needs-info \
  --json
```

11. Evaluate whether manual QA is needed.

Manual QA is required if the change involves any of:

- User-visible UI changes.
- Auth or permission changes.
- Data lifecycle changes: create, update, delete, archive, restore.
- Clinical workflow changes.
- File upload or file handling.
- Scheduled jobs or cron commands.
- High-risk behavior not fully covered by automated tests.

Manual QA is usually not required for:

- Internal refactors with focused automated coverage.
- Config-only changes.
- Documentation-only changes.
- Test-only changes.

12. State the QA decision clearly:
   - `No manual QA needed - <reason>`
   - `Manual QA is needed - <reason>`

13. If manual QA is needed, create a QA task. Use the same parent as the implementation bead when known, and link it with `discovered-from:<id>`.

```bash
bd create "QA: <brief description>" \
  --type=task \
  --priority=2 \
  --description="<QA spec>" \
  --deps discovered-from:<id> \
  --json
```

The QA spec must include what to test, required role/data setup, expected outcomes, and how to file failures.

## Rules

- Do not close an issue with failing tests or known formatting failures.
- Never use `bd update <id> --notes`; use `--append-notes`.
- Do not create a QA bead by default. Create one only when the QA criteria above apply.
- If no QA bead is needed, explicitly say why.
