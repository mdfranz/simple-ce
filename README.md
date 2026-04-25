# Simple Compound Engineering

Simple-CE is a narrowed version of the original Compound Engineering plugin. This repo keeps the core workflow only: requirements dialogue, planning, execution, debugging, code review, git handoff, and learnings capture.

## Current Inventory

| Component | Count |
|-----------|-------|
| Primary skills | 8 |
| Internal helper skills | 1 |
| Agents | 7 |

Primary skills:

- `ce-brainstorm`
- `ce-plan`
- `ce-work`
- `ce-debug`
- `ce-code-review`
- `ce-commit`
- `ce-commit-push-pr`
- `ce-compound`

Internal helper:

- `ce-pr-description` -- used by `ce-commit-push-pr`

Retained agents:

- `ce-correctness-reviewer`
- `ce-maintainability-reviewer`
- `ce-project-standards-reviewer`
- `ce-testing-reviewer`
- `ce-learnings-researcher`
- `ce-repo-research-analyst`
- `ce-git-history-analyzer`

## Repo Layout

- `skills/` -- core workflow skills
- `plugins/compound-engineering/` -- the shipped plugin (agents and metadata)
- `docs/` -- active reference material for the narrowed plugin
- `docs/archive/` -- historical material for removed skills, agents, and old packaging flows

## Notes

This repo is managed as plugin content, not as the original upstream monorepo. Historical release/build references from upstream are intentionally not authoritative here.

See [plugins/compound-engineering/README.md](plugins/compound-engineering/README.md) for the plugin-facing inventory and usage notes.
