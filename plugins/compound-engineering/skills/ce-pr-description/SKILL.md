---
name: ce-pr-description
description: "Generate a PR title and markdown body for the current branch or a specific pull request. Use when a caller needs a value-first PR description without handling the writing inline. This skill is primarily used by ce-commit-push-pr."
argument-hint: "[optional PR ref or base:<ref>] [optional steering]"
---

# ce-pr-description

This is an internal helper skill. It returns structured output for another workflow to apply.

## Inputs

The caller may provide:

- nothing, meaning "describe the current branch"
- a PR reference such as a full GitHub URL, `pr:123`, `#123`, or `123`
- `base:<ref>` to pin the base branch in current-branch mode
- short steering text such as "emphasize the migration safety work"

## Workflow

1. Resolve the diff:
   - current branch vs `base:<ref>`, existing PR base, or `origin/HEAD`
   - or the specified PR via `gh pr view` / `gh pr diff`
2. Read the commit list and diff.
3. Classify the work by intent so the title uses the right conventional prefix.
4. Write a concise value-first title and PR body.
5. Write the body to a temp file and return its absolute path.

## Title rules

- Use conventional-commit style
- Keep it under 72 characters
- Pick the narrowest useful scope when it adds clarity

## Body rules

The body should usually contain:

- short summary of what changed and why
- key implementation details only when they help the reviewer
- verification summary

Do not invoke evidence-capture, stack-description, or other helper workflows from here.

## Output

Return exactly:

- `title`
- `body_file`

The caller owns PR creation or PR editing.
