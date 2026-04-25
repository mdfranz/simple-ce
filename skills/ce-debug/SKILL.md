---
name: ce-debug
description: "Investigate a bug, find the root cause, and either fix it or hand off a confirmed diagnosis. Use when behavior is broken or surprising and the cause is not yet known."
---

# ce-debug

Use this skill when the problem is real but the cause is not yet understood.

## Core workflow

1. Reproduce the issue or tighten the failure description.
2. Gather evidence from logs, traces, tests, and affected code paths.
3. Form a small set of concrete hypotheses.
4. Eliminate hypotheses with direct checks.
5. Confirm the root cause before fixing.

## Optional supporting agent

Use `ce-git-history-analyzer` when the timing or source of a regression materially changes the fix strategy.

## Routing rules

- If the issue turns out to be a design or scope problem, hand off to `ce-brainstorm`.
- If the root cause is known and implementation is straightforward, hand off to `ce-work` or fix it directly.
- If you stop at diagnosis only, return a clear root-cause summary and the recommended next step.

## Output

Report:

- symptom
- evidence gathered
- confirmed root cause
- fix applied or recommended
- verification performed

If a reusable debugging lesson emerged, recommend `ce-compound`.
