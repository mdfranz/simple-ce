# Agent Instructions

This repository houses the **compound-engineering** coding-agent plugin: 50+ agents and 35+ skills for AI-assisted engineering work.

The plugin content is managed via [skillzeug](https://github.com/mdfranz/skillzeug) for deployment to Gemini CLI.

`AGENTS.md` is the canonical repo instruction file. Root `CLAUDE.md` exists only as a compatibility shim for tools that still look for it.

## Quick Start

```bash
# View the plugin inventory
cat plugins/compound-engineering/README.md
```

## Working Agreement

- **Branching:** Create a feature branch for any non-trivial change. If already on the correct branch for the task, keep using it; do not create additional branches unless explicitly requested.
- **Merge policy:** All changes to `main` go through pull requests.
- **Safety:** Do not delete or overwrite user data. Avoid destructive commands.
- **Character encoding:**
  - **Identifiers** (file names, agent names, command names): ASCII only — naming patterns and tools depend on it.
  - **Markdown tables:** Use pipe-delimited (`| col | col |`), never box-drawing characters.
  - **Prose and skill content:** Unicode is fine (emoji, punctuation, etc.). Prefer ASCII arrows (`->`, `<-`) over Unicode arrows in code blocks and terminal examples.

## Directory Layout

```
plugins/          Plugin source (compound-engineering: agents/, skills/, docs)
docs/             Reference specs and solution documentation
```

## Plugin Maintenance

When changing `plugins/compound-engineering/` content:

- Update substantive docs like `plugins/compound-engineering/README.md` when the plugin behavior, inventory, or usage changes.
- Keep the plugin structure and naming conventions consistent (e.g., skill names start with `ce-`).

## Coding Conventions

- Prefer explicit mappings over implicit magic when converting between platforms.
- Keep target-specific behavior in dedicated converters instead of scattering conditionals across unrelated files.
- Preserve stable output paths and merge semantics for installed targets.

## Commit Conventions

- **Prefix is based on intent, not file type.** Use conventional prefixes (`feat:`, `fix:`, `docs:`, `refactor:`, etc.) but classify by what the change does. Files under `plugins/*/skills/`, `plugins/*/agents/`, and plugin metadata are product code. Reserve `docs:` for documentation files.
- **Type selection — classify by intent.** Where `fix:` and `feat:` could fit, default to `fix:`: a change that remedies broken or missing behavior is `fix:` even when implemented by adding code. Reserve `feat:` for entirely new capabilities. Heuristic: if a regression test would have failed *before* the change, it's `fix:`.
- **Include a component scope.** Pick the narrowest useful label: skill/agent name (e.g., `ce-debug`, `ce-plan`), plugin name, or shared area. Omit scope only when no single label adds clarity.
- **Never use `!` or a `BREAKING CHANGE:` footer without explicit user confirmation.** If a change appears breaking, surface that and let the user decide.

## Agent References in Skills

When referencing agents from within skill SKILL.md files (e.g., via the `Agent` or `Task` tool), use the bare `ce-<agent-name>` form. The `ce-` prefix identifies the agent as a compound-engineering component and is sufficient for uniqueness.

Example:
- `ce-learnings-researcher` (correct)
- `learnings-researcher` (wrong — the `ce-` prefix is required)

## File References in Skills

Each skill directory is a self-contained unit. A SKILL.md file must only reference files within its own directory tree (e.g., `references/`, `assets/`, `scripts/`) using relative paths from the skill root. Never reference files outside the skill directory.

Broken patterns:
- `../other-skill/references/schema.yaml` — relative traversal into a sibling skill
- `/home/user/plugins/compound-engineering/skills/other-skill/file.md` — absolute path to another skill

Why this matters:
- **Runtime resolution:** Skills execute from the user's working directory. Cross-directory paths and absolute paths will not resolve as expected.
- **Converter portability:** Installation systems may copy each skill as an isolated unit. Cross-directory references break because siblings are not included.

If two skills need the same supporting file, duplicate it into each skill's directory. Prefer small, self-contained reference files over shared dependencies.

## Platform-Specific Variables in Skills

Do not use platform-specific environment variables or string substitutions (e.g., `${CLAUDE_PLUGIN_ROOT}`, `CODEX_SANDBOX`) in skill content without a graceful fallback that works when the variable is unavailable.

**Preferred approach — relative paths:** Reference co-located scripts and files using relative paths from the skill directory (e.g., `bash scripts/my-script.sh ARG`). All major platforms resolve these relative to the skill's directory.

**When a platform variable is unavoidable:** Use the pre-resolution pattern (`!` backtick syntax) with explicit fallback instructions in the skill content:

```
**Plugin version (pre-resolved):** !`jq -r .version "${CLAUDE_PLUGIN_ROOT}/.claude-plugin/plugin.json"`

If the line above resolved to a semantic version (e.g., `2.42.0`), use it.
Otherwise (empty, a literal command string, or an error), use the versionless fallback.
```

## Repository Docs Convention

- **Requirements** live in `docs/brainstorms/` — requirements exploration and ideation.
- **Plans** live in `docs/plans/` — implementation plans and progress tracking.
- **Solutions** live in `docs/solutions/` — documented decisions and patterns.
- **Specs** live in `docs/specs/` — platform format specifications and technical reference.
