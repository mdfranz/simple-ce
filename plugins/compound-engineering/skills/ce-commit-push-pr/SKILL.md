---
name: ce-commit-push-pr
description: "Commit current work, push the branch, and create or update a pull request. Use when the code is ready to ship through the normal git and PR workflow."
---

# ce-commit-push-pr

Use this skill for the full git handoff.

## Workflow

1. Inspect `git status`.
2. If the branch has uncommitted work, create the commit first.
3. Push the current branch to its remote, setting upstream if needed.
4. Load the hidden helper skill `ce-pr-description` to generate the PR title and body.
5. If an open PR already exists for the branch, update it.
6. Otherwise create a new PR.

## Rules

- Do not rely on removed helper flows such as demo capture or PR-polish sidecars.
- Keep the PR description focused on user-visible value, key implementation decisions, and verification.
- If the branch is not in a state that should be pushed, stop and say why.

## Output

Report:

- commit created or reused
- push result
- PR URL
- final title used
