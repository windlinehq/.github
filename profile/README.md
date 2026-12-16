![Windline](./header.png)

Windline is a malleable plugin runtime for building agents, built with Bun and TypeScript. Core loads plugins, matches scopes defined in `@windline/sdk`, and carries events. Plugins own their behavior and data.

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
