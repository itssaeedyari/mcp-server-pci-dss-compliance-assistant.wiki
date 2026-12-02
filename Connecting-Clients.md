# Connecting Clients

The server works with any MCP client that can start a local command over stdio. Build your dataset first ([Installation](Installation) step 2). Ready-made configs are in [`examples/`](https://github.com/itssaeedyari/mcp-server-pci-dss-compliance-assistant/tree/main/examples).

If your client's config file already lists other servers, **add** the `"pci-dss"` entry next to them instead of replacing the file.

| Client | Example | Where it goes |
|---|---|---|
| Claude Desktop | [`claude_desktop_config.json`](https://github.com/itssaeedyari/mcp-server-pci-dss-compliance-assistant/blob/main/examples/claude_desktop_config.json) | Settings > Developer > Edit Config |
| Cursor | [`cursor_mcp.json`](https://github.com/itssaeedyari/mcp-server-pci-dss-compliance-assistant/blob/main/examples/cursor_mcp.json) | `.cursor/mcp.json` (project) or `~/.cursor/mcp.json` |
| VS Code | [`vscode_mcp.json`](https://github.com/itssaeedyari/mcp-server-pci-dss-compliance-assistant/blob/main/examples/vscode_mcp.json) | `.vscode/mcp.json` (project), or **MCP: Open User Configuration** for every project |
| Claude Code | `claude mcp add pci-dss -- uvx mcp-server-pci-dss-compliance-assistant` | Run it in a terminal |
| Any client, via Docker | [`docker_mcp.json`](https://github.com/itssaeedyari/mcp-server-pci-dss-compliance-assistant/blob/main/examples/docker_mcp.json) | Your client's MCP config; see [Docker](#docker) |

## Claude Desktop

Config file:

| OS | Location |
|---|---|
| macOS | `~/Library/Application Support/Claude/claude_desktop_config.json` |
| Windows | `%APPDATA%\Claude\claude_desktop_config.json` |
| Linux | `~/.config/Claude/claude_desktop_config.json` |

You can also open it from Settings > Developer > Edit Config.

```json
{
  "mcpServers": {
    "pci-dss": {
      "command": "uvx",
      "args": ["mcp-server-pci-dss-compliance-assistant"]
    }
  }
}
```

Quit Claude Desktop completely and reopen it. `pci-dss` should appear with 11 tools.

## Cursor

Use `~/.cursor/mcp.json` for all projects, or `.cursor/mcp.json` inside one project. The content is the same as for Claude Desktop. Then open Cursor Settings, find the MCP section, check that `pci-dss` is enabled with 11 tools, and use the chat in **Agent** mode.

## VS Code

VS Code uses `"servers"` instead of `"mcpServers"` and needs `"type": "stdio"`. Put this in `.vscode/mcp.json` for one project, or run **MCP: Open User Configuration** from the Command Palette to use it in every project:

```json
{
  "servers": {
    "pci-dss": {
      "type": "stdio",
      "command": "uvx",
      "args": ["mcp-server-pci-dss-compliance-assistant"]
    }
  }
}
```

## Claude Code

```bash
claude mcp add pci-dss -- uvx mcp-server-pci-dss-compliance-assistant
```

## Docker

Use [`examples/docker_mcp.json`](https://github.com/itssaeedyari/mcp-server-pci-dss-compliance-assistant/blob/main/examples/docker_mcp.json) and replace both placeholder paths: your user data folder from [Installation](Installation#2-build-your-local-dataset) (where `pci-dss-mcp-build` wrote the dataset) and the project you want to audit. It runs `ghcr.io/itssaeedyari/mcp-server-pci-dss-compliance-assistant:latest` with no network, a read-only filesystem and no capabilities. In the chat, ask for `audit_directory` on `/workspace`.

## From a clone

If you [installed from source](Installation#install-from-source), start the server with `uv run` instead of `uvx`, and replace the path with the folder you cloned into:

```json
{
  "mcpServers": {
    "pci-dss": {
      "command": "uv",
      "args": ["run", "--directory", "/ABSOLUTE/PATH/TO/mcp-server-pci-dss-compliance-assistant", "pci-dss-mcp"]
    }
  }
}
```

## With the OWASP ASVS security assistant

To cover application security as well, add the companion server next to this one. See [Working with OWASP ASVS](Working-with-OWASP-ASVS).

```json
{
  "mcpServers": {
    "pci-dss": {
      "command": "uvx",
      "args": ["mcp-server-pci-dss-compliance-assistant"]
    },
    "asvs": {
      "command": "uvx",
      "args": ["mcp-server-asvs-security-assistant"]
    }
  }
}
```

## Tips

- **"Server failed to start" or "uvx: command not found":** desktop apps often do not see your shell's `PATH`. Use the full path to `uvx` as `command` (`which uvx` on macOS/Linux, `where uvx` on Windows).
- **Windows paths:** use forward slashes or escaped backslashes, e.g. `"C:/Users/you/mcp-server-pci-dss-compliance-assistant"`.
- **You do not need to name the tools.** Ask normally, such as *"Is this Dockerfile OK for our payment service?"*. If an assistant answers from memory instead of using the tools, add this once as a standing instruction (Cursor: Settings > Rules > User Rules; Claude Desktop: profile preferences or a Project's instructions):

  > For questions about PCI DSS, payment card data, SAQs, or reviews of payment-related code and configuration, use the pci-dss MCP tools and cite the requirement IDs they return.

- **Approvals:** clients usually ask before each tool call. All tools are read-only, so you can allow them permanently if your client offers that.

## Testing without a chat app

The [MCP Inspector](https://github.com/modelcontextprotocol/inspector) lets you call the tools by hand:

```bash
npx @modelcontextprotocol/inspector uvx mcp-server-pci-dss-compliance-assistant                              # web UI
npx @modelcontextprotocol/inspector --cli uvx mcp-server-pci-dss-compliance-assistant --method tools/list    # CLI
```
