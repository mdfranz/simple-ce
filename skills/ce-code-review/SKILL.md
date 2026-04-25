---
name: ce-code-review
description: "Review code changes with a small core panel of reviewers. Use when the user wants pre-PR or pre-merge feedback focused on correctness, maintainability, project standards, testing, and relevant prior learnings."
---

# ce-code-review

This is the core review workflow for the narrowed plugin.

## Review panel

Always use these reviewers:

- `ce-correctness-reviewer`
- `ce-maintainability-reviewer`
- `ce-project-standards-reviewer`
- `ce-testing-reviewer`
- `ce-learnings-researcher`

Run them in parallel when the platform supports it. Otherwise run them sequentially.

## Scope

Review the current diff or the user-specified change set. Focus on:

- broken behavior
- maintainability regressions
- standards violations in this repo
- missing or weak verification
- known patterns already captured in `docs/solutions/`

This core workflow does **not** dispatch specialist security, performance, migration, framework, design, or deployment personas.

## Modes

- Default mode: advisory review only
- `mode:autofix`: apply only clearly local, low-risk fixes that do not require design judgment, then report what changed

If the user passes `plan:<path>`, use the plan as additional review context rather than as a second source of truth.

## Output

Return findings ordered by severity, with file references when possible.

For each finding include:

- severity
- title
- why it matters
- evidence
- suggested fix

If `ce-learnings-researcher` finds a relevant prior solution, include it under a short "Known patterns" section.

If no actionable findings are found, say so explicitly and mention any residual testing gaps.
