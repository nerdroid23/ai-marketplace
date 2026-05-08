---
name: beads-review
description: Use when the user asks Codex to prepare a review prompt, review handoff, or independent review instructions for a bd/beads issue. Gathers issue context, branch data, commits, changed files, and acceptance criteria into a self-contained review prompt.
---

# Beads Review Handoff

Use this workflow when the user asks for a review prompt or independent review handoff, for example:

- "prepare a review prompt for bd-123"
- "handoff bd-123 for review"
- "make an unbiased review prompt"

The user should provide an issue id. If they do not, ask for it.

## Workflow

1. Mark the issue ready for human review:

```bash
bd update <id> --add-label=ready-for-human --json
```

2. Gather issue and git context:

```bash
bd show <id> --json
git branch --show-current
git log main..HEAD --oneline
git diff main...HEAD --stat
```

3. Summarize changed files from the diff stat and commit messages. Do not paste the full raw diff unless the user asks for it.
4. Output a single fenced review prompt that includes:
   - Issue id and title.
   - Brief implementation context.
   - Current branch.
   - Commits.
   - Changed files with one-line summaries.
   - Acceptance criteria quoted or faithfully copied from the issue.
   - Review checklist.
   - Instructions for filing follow-up bug beads.

## Prompt Template

```text
I need you to review the implementation of beads issue <ID>: <TITLE>.

## Context
<Brief description of what was implemented and why.>

## Branch
`<BRANCH_NAME>`

## Commits
<Each commit on one line: hash + message.>

## Changed files
<Each file on one line with a brief summary.>

## Acceptance criteria
<Acceptance criteria from the issue.>

## Review checklist
1. Read the issue with `bd show <ID>` for full context.
2. Review the diff with `git diff main...HEAD`.
3. Verify the implementation matches the acceptance criteria.
4. Check correctness, edge cases, security, performance, test coverage, and project conventions.
5. Run the relevant tests and formatters for the changed files.
6. Report findings first, ordered by severity, with file and line references.

## After review
If changes are needed, create bug beads with:
`bd create "Review: <finding>" --type=bug --deps discovered-from:<ID> --json`

If everything looks good, say so and note any residual test gaps or risk.
```

## Rules

- Make the prompt self-contained.
- Do not tell the reviewer to trust the implementation session.
- Prefer concrete file summaries over broad claims.
- Keep the output easy to paste into a fresh Codex CLI session or another review tool.
