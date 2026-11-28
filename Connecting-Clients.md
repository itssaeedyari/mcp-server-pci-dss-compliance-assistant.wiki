# Connecting Clients

The server works with any MCP client that can start a local command over stdio. Ready-made configs are in [`examples/`](https://github.com/itssaeedyari/mcp-server-pci-dss-compliance-assistant/tree/main/examples).

In every config below, replace `/ABSOLUTE/PATH/TO/mcp-server-pci-dss-compliance-assistant` with the folder you cloned into. If the file already lists other servers, **add** the `"pci-dss"` entry next to them instead of replacing the file.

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
      "command": "uv",
      "args": ["run", "--directory", "/ABSOLUTE/PATH/TO/mcp-server-pci-dss-compliance-assistant", "pci-dss-mcp"]
    }
  }
}
```

Quit Claude Desktop completely and reopen it. `pci-dss` should appear with 11 tools.

## Cursor

Use `~/.cursor/mcp.json` for all projects, or `.cursor/mcp.json` inside one project. The content is the same as for Claude Desktop. Then open Cursor Settings, find the MCP section, check that `pci-dss` is enabled with 11 tools, and use the chat in **Agent** mode.

## VS Code

Copy [`examples/vscode_mcp.json`](https://github.com/itssaeedyari/mcp-server-pci-dss-compliance-assistant/blob/main/examples/vscode_mcp.json) to `.vscode/mcp.json` in this repository. It uses `${workspaceFolder}`, so there is no path to edit:

```json
{
  "servers": {
    "pci-dss": {
      "type": "stdio",
      "command": "uv",
      "args": ["run", "--directory", "${workspaceFolder}", "pci-dss-mcp"]
    }
  }
}
```

This makes the server available only while this repository is open. To use it in your own projects, run **MCP: Open User Configuration** from the Command Palette and add the same `"pci-dss"` entry, with the absolute path to your clone in place of `${workspaceFolder}`.

## Docker

Build the image first (`docker build -t pci-dss-mcp .`), then use [`examples/docker_mcp.json`](https://github.com/itssaeedyari/mcp-server-pci-dss-compliance-assistant/blob/main/examples/docker_mcp.json) and replace both placeholder paths: your `data/processed` folder and the project you want to audit.

## Tips

- **"Server failed to start" or "uv: command not found":** desktop apps often do not see your shell's `PATH`. Use the full path to uv as `command` (`which uv` on macOS/Linux, `where uv` on Windows).
- **Windows paths:** use forward slashes or escaped backslashes, e.g. `"C:/Users/you/mcp-server-pci-dss-compliance-assistant"`.
- **You do not need to name the tools.** Ask normally, such as *"Is this Dockerfile OK for our payment service?"*. If an assistant answers from memory instead of using the tools, add this once as a standing instruction (Cursor: Settings > Rules > User Rules; Claude Desktop: profile preferences or a Project's instructions):

  > For questions about PCI DSS, payment card data, SAQs, or reviews of payment-related code and configuration, use the pci-dss MCP tools and cite the requirement IDs they return.

- **Approvals:** clients usually ask before each tool call. All tools are read-only, so you can allow them permanently if your client offers that.

## Testing without a chat app

The [MCP Inspector](https://github.com/modelcontextprotocol/inspector) lets you call the tools by hand:

```bash
npx @modelcontextprotocol/inspector uv run pci-dss-mcp                              # web UI
npx @modelcontextprotocol/inspector --cli uv run pci-dss-mcp --method tools/list    # CLI
```
