---
name: ce-compound
description: "Capture a solved problem as a reusable learning. Use when the current task produced a root cause, fix, debugging pattern, or implementation lesson worth preserving in docs/solutions."
---

# ce-compound

Use this skill after a meaningful problem has been solved.

## Goal

Turn a one-off investigation or fix into a reusable note that helps future work move faster.

## Core workflow

1. Summarize the problem, root cause, and solution.
2. Search existing solution docs with `ce-learnings-researcher` to avoid duplicate writeups and to link related patterns.
3. Use `ce-repo-research-analyst` when the learning depends on repo-specific architecture or file layout.
4. Use `ce-git-history-analyzer` when the history of the problem materially sharpens the lesson.
5. Write a durable solution note under `docs/solutions/` when the repo uses that convention.

## Suggested sections

- Summary
- Symptom
- Root cause
- Resolution
- Verification
- When to reuse this pattern
- Related files or docs

## Scope limits

- Do not invoke removed refresh, session-history, or specialist-review workflows.
- Keep the writeup grounded in the work that actually happened.
- Prefer one clear learning over a large retrospective dump.
