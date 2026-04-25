# Project: Simple Compound Engineering (Simple-CE)

## Purpose

Simple-CE is a focused fork of the original Compound Engineering plugin. It keeps the core engineering loop and removes the surrounding specialist catalog, beta workflows, and platform-specific extras.

The retained workflow is:

1. `ce-brainstorm` for requirements dialogue
2. `ce-plan` for implementation planning
3. `ce-work` for execution
4. `ce-debug` for root-cause analysis
5. `ce-code-review` for core review coverage
6. `ce-commit` or `ce-commit-push-pr` for git handoff
7. `ce-compound` for durable learnings

Supporting agents are limited to the four always-on reviewers plus three research/history helpers:

- `ce-correctness-reviewer`
- `ce-maintainability-reviewer`
- `ce-project-standards-reviewer`
- `ce-testing-reviewer`
- `ce-learnings-researcher`
- `ce-repo-research-analyst`
- `ce-git-history-analyzer`

## Repo Shape

This branch is already stripped down relative to upstream: there is no full build/test/release monorepo scaffolding. The plugin content under `plugins/compound-engineering/` is the product.

Historical documents for removed components are preserved under `docs/archive/` so prior design work is not lost, but they are no longer active product scope.

## Philosophy

The core idea is unchanged: each unit of engineering work should make the next one easier. The difference is scope discipline. This repo now optimizes for a small, coherent compound-engineering loop rather than a broad marketplace catalog.
