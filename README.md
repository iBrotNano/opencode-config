# OpenCode Configuration

This repository provides a reusable OpenCode configuration for mainly development-focused workflows. It defines global agent roles, command entry points, reusable skills, CLI behavior, permissions, and local service integration. The configuration is intended to be used as a shared, version-controlled OpenCode setup rather than as a standalone application.

## What Is Included

The repository separates configuration concerns as follows:

- Agent definitions that describe specialized roles and permissions.
- Commands that provide named entry points for common development workflows.
- Skills that supply reusable instructions and supporting reference material.
- OpenCode settings for the CLI and core runtime.
- Repository-wide instructions and the license.

## Repository Structure

```text
opencode-config/
|-- AGENTS.md
|-- README.md
|-- LICENSE
|-- cli.json
|-- opencode.jsonc
|-- agents/
|-- commands/
`-- skills/
```

## File and Directory Purposes

### Root Files

- `AGENTS.md` defines the repository-wide global workflow: work phases, responsibility boundaries, artifact handoff expectations, and completion criteria.
- `cli.json` configures the OpenCode CLI, including the matrix theme, terminal interaction, prompt behavior, session display, tabs, notifications, and media replay options.
- `opencode.jsonc` defines core runtime settings, including the default agent, media limits, automatic compaction, a local Ornith provider as example for locally provided LLMs, shell and external-directory permissions, MCP server configuration, instruction files, worktree location, and formatter behavior.
- `LICENSE` applies the MIT License to the repository.
- `README.md` documents the repository and how to install or reuse the configuration.

### `agents/`

`agents/` contains Markdown agent definitions. Each definition records role instructions and, where applicable, execution mode and permissions. These files provide the reusable role definitions used by the OpenCode workflow.

### `commands/`

`commands/` contains Markdown command definitions. A command is a named entry point that maps arguments and an assigned agent or workflow to a specific task.

### `skills/`

`skills/` contains reusable SKILL files and supporting templates or references. Each skill directory may include an `SKILL.md` entry file, an optional `agents/openai.yaml` metadata file, and task-specific templates or guidance.

## Configuration Scope

OpenCode configuration can be used at multiple levels: repository-local configuration affects a specific project, while files placed in the user's global OpenCode configuration directory apply across projects. This repository is structured for placement in the global OpenCode directory. That means it is a general configuration which can be further specified for individual projects by adding or overriding settings in the repository-local configuration.

On Windows, the current global configuration location is:

```text
C:\Users\<Username>\.config\opencode
```

## Back Up Existing Configuration

Before installing or replacing this configuration, back up the complete existing OpenCode directory. A timestamped copy prevents overwriting a working setup and preserves it for rollback.

From PowerShell:

```powershell
$source = Join-Path $env:USERPROFILE ".config\opencode"
$backup = Join-Path $env:USERPROFILE ".config\opencode-backup-$((Get-Date).ToString('yyyyMMdd-HHmmss'))"
Copy-Item -Path $source -Destination $backup -Recurse
```

If the destination already exists or the backup command reports conflicts, choose a new timestamp and run it again; do not merge or overwrite files until the backup is verified.

## Install and Update

To use this repository as the global configuration:

1. Clone or copy this repository to `C:\Users\<Username>\.config\opencode`.
2. Verify that `opencode.jsonc`, `cli.json`, `AGENTS.md`, `agents\`, `commands\`, and `skills\` are in the expected locations.
3. Review local machine-specific settings before starting OpenCode. In particular, verify provider URLs, API keys, paths, and service configuration.
4. Update changes in the repository and copy or merge them into the active configuration only after creating a backup.

To update an existing installation without deleting files, synchronize only the directories and settings you intend to change. Preserve local additions and merge conflicts deliberately rather than replacing the entire directory.

## License

This repository is licensed under the MIT License. See [LICENSE](LICENSE).
