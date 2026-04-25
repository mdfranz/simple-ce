# Plugin Instructions

These instructions apply when working under `plugins/compound-engineering/`.
They supplement the repo-root `AGENTS.md`.

## Active Inventory

This plugin is intentionally core-only.

Retained primary skills:

- `ce-brainstorm`
- `ce-plan`
- `ce-work`
- `ce-debug`
- `ce-code-review`
- `ce-commit`
- `ce-commit-push-pr`
- `ce-compound`

Retained helper skill:

- `ce-pr-description`

Retained agents:

- `ce-correctness-reviewer`
- `ce-maintainability-reviewer`
- `ce-project-standards-reviewer`
- `ce-testing-reviewer`
- `ce-learnings-researcher`
- `ce-repo-research-analyst`
- `ce-git-history-analyzer`

## Authoring Rules

- Runtime behavior belongs in `SKILL.md` files, not this file.
- Keep skill directories self-contained. A skill may only reference files inside its own directory tree.
- When one retained skill refers to another retained skill or agent, use the exact `ce-*` name.
- Prefer short, explicit workflows over broad persona matrices or optional specialist branches. This plugin no longer ships the larger catalog.

## Manifest and Docs Hygiene

- Do not bump plugin versions unless explicitly asked.
- If you change the public plugin description or positioning, keep these files aligned:
  - `.claude-plugin/plugin.json`
  - `.cursor-plugin/plugin.json`
  - `.codex-plugin/plugin.json`
- Update [README.md](/home/mdfranz/github/simple-ce/plugins/compound-engineering/README.md) whenever the shipped inventory or public behavior changes.

## Directory Shape

```text
agents/
  ce-*.agent.md

(Note: skills/ has moved to the repo root)
```

The filesystem is the source of truth for shipped components. If a skill or agent is removed from the product, remove its directory or file rather than leaving it undocumented.

## Skill Checklist

- `name:` matches the directory name (in the root `skills/` directory)
- `description:` says what the skill does and when to use it
- references stay inside the same skill directory
- agent names use bare `ce-<name>` form
- shell examples stay simple and task-scoped

## Docs Convention

- `docs/brainstorms/` -- active requirements docs for retained components
- `docs/plans/` -- active plans for retained components
- `docs/solutions/` -- active reusable learnings
- `docs/archive/` -- historical material for removed components
