# Trata MCP

MCP server for [Trata](https://ayushisnotalive.github.io/Trata/): gives coding agents **tools instead of secrets**.

Registry name: `io.github.ayushisnotalive/trata`

This repository only hosts the downloadable `.mcpb` bundles (Linux x64, macOS arm64, Windows x64) listed in the
[MCP registry](https://registry.modelcontextprotocol.io). Setup guides and the full command reference are in the
[Trata docs](https://ayushisnotalive.github.io/Trata/docs/mcp).

## Tools

| Tool | What the agent gets |
| --- | --- |
| `trata_protected_files` | File patterns it must never read or edit here |
| `trata_check_path` | Whether a path is protected |
| `trata_secret_names` | Names (never values) of stored secrets |
| `trata_exec` | Runs a command *you* allowed, with secrets injected and redacted from the output |
| `github_read` | Read-only GitHub REST GET with a token the agent never sees |
| `sandbox_execute` | Intent to the local Trata gateway; policy may require your approval |

## Use it

```sh
claude mcp add trata -- trata mcp      # Claude Code (needs the trata CLI)
```

Or install the bundle from the latest [release](https://github.com/ayushisnotalive/trata-mcp/releases) in a client that
opens `.mcpb` files. It runs `trata mcp` over stdio from your project folder.

## Safety

Secret values never leave the OS keyring. `trata_exec` refuses any command a person has not allowed with
`trata secrets allow`. See the [security model](https://ayushisnotalive.github.io/Trata/docs/security).

Licensed under MIT.
