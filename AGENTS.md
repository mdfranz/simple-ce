# Agent Instructions

This repository houses the **compound-engineering** plugin in a deliberately narrowed form. The active product surface is the core workflow only.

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

`AGENTS.md` is the canonical repo instruction file. Root `CLAUDE.md` exists only as a compatibility shim.

## Working Agreement

- **Branching:** Create a feature branch for any non-trivial change. If already on the correct branch for the task, keep using it.
- **Merge policy:** All changes to `main` go through pull requests.
- **Safety:** Do not delete or overwrite user data outside the requested repo cleanup.
- **Identifiers:** Use ASCII-only names for files, skills, and agents.
- **Markdown tables:** Use pipe-delimited tables only.

## Directory Layout

- `skills/` -- core workflow skills
- `plugins/compound-engineering/` -- plugin source (agents and metadata)
- `docs/brainstorms/` -- active requirements docs for retained components
- `docs/plans/` -- active implementation plans for retained components
- `docs/solutions/` -- active reusable solutions/patterns
- `docs/archive/` -- historical material for removed components and deprecated repo workflows

## Maintenance Rules

- Keep the plugin structure and naming conventions consistent: skills use `ce-` prefixes, agents use `ce-*.agent.md`.
- When changing the retained inventory or public behavior, update both [README.md](/home/mdfranz/github/simple-ce/README.md) and [plugins/compound-engineering/README.md](/home/mdfranz/github/simple-ce/plugins/compound-engineering/README.md).
- When updating public plugin descriptions, keep the three plugin manifests aligned:
  - `plugins/compound-engineering/.claude-plugin/plugin.json`
  - `plugins/compound-engineering/.cursor-plugin/plugin.json`
  - `plugins/compound-engineering/.codex-plugin/plugin.json`
- Prefer simple, explicit prompt workflows over broad specialist branching. This repo is intentionally core-only.

## Commit Conventions

- Use conventional prefixes by intent: `feat:`, `fix:`, `docs:`, `refactor:`, etc.
- Product changes under `skills/`, `plugins/*/agents/`, or plugin metadata are not `docs:` changes just because they are Markdown files.
- Include a useful scope when possible, usually the skill/agent/plugin area being changed.
- Do not use breaking-change markers without explicit confirmation.
