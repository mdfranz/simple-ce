# Simple CE Architecture

This document describes the core abstractions used to manage and distribute Compound Engineering (CE) across different AI agents such as Claude Code, Gemini CLI, and Codex.

## Core Flow

The project follows a **Source → Universal IR → Target** pattern:

1.  **Parse**: Read the source plugin (following Claude Code's plugin layout).
2.  **Convert**: Transform the source data into a target-specific bundle.
3.  **Write**: Persist the bundle to the target's expected configuration directory.

## Core Abstractions

### 1. Source: Claude Plugin
The project uses the Claude Code plugin format as its source of truth.
- **Location**: `plugins/compound-engineering/`
- **Components**:
    - `agents/`: Markdown files defining specialized subagents.
    - `plugin.json`: Manifest describing the plugin and its components.
- **Root Components**:
    - `skills/`: Directories containing `SKILL.md` (instructions) and supporting files.
    - `commands/`: Markdown files for slash commands (currently empty).

### 2. Intermediate: `ClaudePlugin` Type
The internal representation of the parsed source plugin.
- **Types**: See `src/types/claude.ts`
- **Parser**: See `src/parsers/claude.ts`

### 3. Target: `TargetHandler`
A common interface for every supported agent. Each target (Gemini, Codex, etc.) implements this interface.

```typescript
export type TargetHandler<TBundle = unknown> = {
  name: string;
  convert: (plugin: ClaudePlugin) => TBundle;
  write: (outputRoot: string, bundle: TBundle) => Promise<void>;
}
```

### 4. Target Bundles
Target-specific data structures that hold the converted content.
- **GeminiBundle**: Commands (TOML), Skills (Markdown), Agents (Markdown), MCP Servers.
- **CodexBundle**: Prompts, Skills (Sidecar support), Agents, MCP Servers.
- **PiBundle**: Specialized for the Pi agent.

## Implementation Details

### Gemini CLI
- **Converts**: Claude Agents/Skills to Gemini-compatible Markdown/YAML.
- **Writes to**: `~/.gemini/` (user) or `.gemini/` (workspace).
- **Format**: Slash commands use TOML files in `commands/`.

### Codex
- **Converts**: Claude Agents/Skills to Codex Instructions and Prompts.
- **Writes to**: `~/.codex/` (default).
- **Sidecars**: Supports copying skill subdirectories (like `scripts/` or `data/`) alongside the instructions.

### Claude Code (Native)
- CE can also be installed directly as a Claude plugin.
- Handled by the `opencode` target which prepares the bundle for distribution via the Claude marketplace or local install.

## Directory Map

- `src/parsers/`: Logic to read Claude plugins.
- `src/converters/`: Logic to transform Claude plugins into Target Bundles.
- `src/targets/`: Logic to write Target Bundles to the filesystem.
- `src/types/`: Type definitions for all source and target formats.
