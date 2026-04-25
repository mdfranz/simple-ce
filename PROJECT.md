# Project: Simple Compound Engineering (Simple-CE)

## Purpose
Simple-CE is a refined and streamlined version of the [Compound Engineering Plugin](https://github.com/EveryInc/compound-engineering-plugin). The goal of this project is to provide a lightweight, focused repository that prioritizes the core **compound-engineering** skills and agents while removing the overhead of the larger original ecosystem.

This project is designed to be managed and deployed via [skillzeug](https://github.com/mdfranz/skillzeug), making it easier to run these powerful engineering tools locally and across various AI IDEs (Claude Code, Gemini CLI, Cursor, etc.).

## Credits
This project is a fork of the original [Compound Engineering Plugin](https://github.com/EveryInc/compound-engineering-plugin) created by Every. We give full credit to the original authors for the philosophy, design, and implementation of the 50+ agents and 40+ skills that form the heart of this toolset.

## Key Differences from Main/Upstream
This repository (specifically the `first-refactor-local-run` branch) has undergone a significant refactor to optimize for local use and focus on the core plugin:

1. **Lightweight Core**: Removed over 28,000 lines of code and configuration, including:
   - Peripheral plugins (e.g., `coding-tutor`).
   - CLI source code and legacy converters.
   - Extensive test fixtures and CI/CD workflows (`.github`).
   - Redundant documentation and project-level management files (`package.json`, `bun.lock`).
2. **Plugin-First Structure**: The repository is now centered around `plugins/compound-engineering/`, which contains the full suite of `ce-*` agents and skills.
3. **Optimized for Portability**: By stripping away the build system and multi-plugin management of the original repo, this version is easier to sync, install, and modify for custom local engineering workflows.
4. **Focused on `ce-setup`**: Retains the core interactive setup flow to diagnose environments and bootstrap project configurations.

## Philosophy
We maintain the core philosophy of the original project: **Each unit of engineering work should make subsequent units easier.** 

By focusing on high-leverage planning, review, and documentation through specialized AI agents, we aim to invert the traditional accumulation of technical debt into a compounding gain in productivity and quality.
