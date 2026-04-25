---
name: ce-brainstorm
description: "Run a structured requirements dialogue before planning or implementation. Use when the user has a feature idea, vague bugfix, scope question, or unclear request and needs the problem shaped before ce-plan or ce-work."
---

# ce-brainstorm

Use this skill to decide **what** should be built before deciding **how** to build it.

## Core behavior

1. Clarify the problem, user impact, constraints, and success criteria.
2. Ask one blocking question at a time until the task is decision-ready.
3. Separate product decisions from implementation details.
4. If the issue is actually an unknown bug, stop and hand off to `ce-debug`.
5. When the requirements are stable, hand off to `ce-plan` by default.
6. Only hand off directly to `ce-work` when the task is clearly small, low-risk, and already specified.

## What to capture

- Problem statement
- Who is affected
- Desired outcome
- In scope
- Out of scope
- Constraints and dependencies
- Acceptance criteria
- Open questions that still block planning

## Output

When the repo has a `docs/brainstorms/` directory, write a compact requirements doc there using a date-and-slug filename. Otherwise provide the same structure inline.

End with exactly one recommended next step:

- `ce-plan` when the work needs implementation design
- `ce-work` when the work is tiny and already clear
- `ce-debug` when root cause is still unknown

Do not design the implementation in detail here. That belongs in `ce-plan`.
