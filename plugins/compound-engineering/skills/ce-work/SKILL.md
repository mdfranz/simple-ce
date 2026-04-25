---
name: ce-work
description: "Execute a clear task or implementation plan end to end. Use when the requirements are settled and the work should move through coding, verification, review, and git handoff."
---

# ce-work

Use this skill to execute the work after the scope is clear.

## Entry rules

- If the task is ambiguous, route to `ce-brainstorm`.
- If the work needs architecture or sequencing decisions, route to `ce-plan`.
- If the bug is not understood yet, route to `ce-debug`.

## Execution loop

1. Read the task or plan carefully.
2. Break the work into a short execution checklist.
3. Implement incrementally.
4. Run targeted verification after each meaningful change.
5. Keep notes on blockers, assumptions, and any deferred work.
6. Before shipping, run `ce-code-review`.

## Handoff rules

After the work and review are complete:

- use `ce-commit` for a local commit
- use `ce-commit-push-pr` when the branch should be pushed and turned into a PR
- use `ce-compound` when the work uncovered a reusable lesson worth documenting

## Output expectations

- Explain what changed
- Report what was verified
- Call out any residual risks or follow-up work

Do not quietly skip verification. If something could not be run, say so explicitly.
