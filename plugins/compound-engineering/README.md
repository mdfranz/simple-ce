# Compound Engineering Plugin

This plugin ships a focused compound-engineering loop: define requirements, plan the implementation, execute, debug, review, ship, and capture the learning.

## Components

| Component | Count |
|-----------|-------|
| Primary skills | 8 |
| Internal helper skills | 1 |
| Agents | 7 |

## Primary Skills

| Skill | Purpose |
|-------|---------|
| `/ce-brainstorm` | Requirements dialogue and scope clarification before planning |
| `/ce-plan` | Structured implementation plans grounded in repo context and prior learnings |
| `/ce-work` | Execute a clear task or plan and carry it through verification |
| `/ce-debug` | Find root cause before fixing ambiguous failures |
| `/ce-code-review` | Core multi-agent review using correctness, maintainability, standards, testing, and learnings |
| `/ce-commit` | Create a clean conventional commit |
| `/ce-commit-push-pr` | Commit, push, and create or update a PR |
| `/ce-compound` | Capture solved problems as reusable learnings |

## Internal Helper

| Skill | Purpose |
|-------|---------|
| `ce-pr-description` | Shared PR title/body generator used by `ce-commit-push-pr` |

## Agents

### Always-On Reviewers

| Agent | Purpose |
|-------|---------|
| `ce-correctness-reviewer` | Logic errors, state bugs, and broken behavior |
| `ce-maintainability-reviewer` | Complexity, coupling, naming, and dead code |
| `ce-project-standards-reviewer` | Repo standards, portability, and prompt/skill hygiene |
| `ce-testing-reviewer` | Missing coverage, brittle assertions, and verification gaps |

### Research and History

| Agent | Purpose |
|-------|---------|
| `ce-learnings-researcher` | Find relevant prior solutions under `docs/solutions/` |
| `ce-repo-research-analyst` | Ground plans in existing repo structure and patterns |
| `ce-git-history-analyzer` | Inspect regressions, historical rationale, and prior approaches |

## Scope

This repo intentionally does **not** ship the former broad catalog of specialist reviewers, beta workflows, design tools, Slack/Proof integrations, session tooling, or setup utilities.

Historical material for those removed components lives under `docs/archive/`.

## Installation

The manifests for Claude, Cursor, and Codex live in this plugin directory. This repo is maintained as plugin content first; keep those three manifest descriptions aligned when the public plugin positioning changes.

## License

MIT
