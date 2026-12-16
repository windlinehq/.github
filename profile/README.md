![Windline](./header.png)

# Windline

Windline is a malleable plugin runtime for building agents, built with Bun and TypeScript. Core loads plugins, matches scopes defined in `@windline/sdk`, and carries events. Plugins own their behavior and data.

## Repositories

- [core](https://github.com/windlinehq/core): Plugin runtime, CLI, and `@windline/sdk`
- [agent](https://github.com/windlinehq/agent): `agent@1` scope provider for projects, sessions, runs, and tool approvals
- [claudecode](https://github.com/windlinehq/claudecode): `inference@1` provider for Claude Code
- [codex](https://github.com/windlinehq/codex): `inference@1` provider for Codex CLI
- [devin](https://github.com/windlinehq/devin): `inference@1` provider for Devin CLI
- [opencode](https://github.com/windlinehq/opencode): `inference@1` provider for OpenCode

## Install

Requires Git and [Bun](https://bun.sh/).

macOS and Linux:

```sh
curl -fsSL https://raw.githubusercontent.com/windlinehq/core/main/install.sh | bash
```

Windows (PowerShell):

```powershell
irm https://raw.githubusercontent.com/windlinehq/core/main/install.ps1 | iex
```

## License

Windline is licensed under the [AGPL-3.0](https://github.com/windlinehq/core/blob/main/LICENSE).
