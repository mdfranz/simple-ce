---
name: ce-plan
description: "Create a structured implementation plan grounded in repo context and prior learnings. Use when the user wants an approach, task breakdown, implementation plan, or to turn a brainstorm or bug diagnosis into actionable execution steps."
---

# ce-plan

Use this skill to decide **how** to do the work.

## Core behavior

1. Start from the best available input:
   - a `ce-brainstorm` requirements doc
   - a bug diagnosis from `ce-debug`
   - a direct user request with enough clarity to plan
2. Ground the plan in the current codebase with `ce-repo-research-analyst`.
3. Search `docs/solutions/` with `ce-learnings-researcher` for relevant prior work.
4. Use `ce-git-history-analyzer` only when historical rationale, regressions, or prior attempts materially affect the plan.
5. Produce a concrete implementation plan with no unresolved implementation decisions left to the executor unless they are called out as assumptions.

## Planning standards

- If the task is still fuzzy, send it back to `ce-brainstorm`.
- If the task is actually an unknown failure, send it to `ce-debug`.
- Do not implement code, run migrations, or make repo changes in this skill.
- Prefer a small number of clear implementation units over a long checklist of tiny tasks.

## Plan contents

- Summary
- Current state and constraints
- Assumptions
- Implementation units or phases
- Key risks and edge cases
- Verification plan
- Recommended handoff

## Output

When the repo has `docs/plans/`, write the plan there with a date-and-slug filename. Otherwise provide the same structure inline.

The default handoff after the plan is `ce-work`.
