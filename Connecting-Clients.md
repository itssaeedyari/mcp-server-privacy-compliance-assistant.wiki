# Connecting Clients

The server works with any MCP client that can start a local command over stdio. Ready-made configs are in [`examples/`](https://github.com/itssaeedyari/mcp-server-privacy-compliance-assistant/tree/main/examples). If a config file already lists other servers, **add** the `"privacy"` entry next to them instead of replacing the file.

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
    "privacy": {
      "command": "uvx",
      "args": ["mcp-server-privacy-compliance-assistant"]
    }
  }
}
```

Quit Claude Desktop completely and reopen it. `privacy` should appear with 5 tools.

## Cursor

Use `~/.cursor/mcp.json` for all projects, or `.cursor/mcp.json` inside one project. The content is the same as for Claude Desktop. Then open Cursor Settings, find the MCP section, check that `privacy` is enabled with 5 tools, and use the chat in **Agent** mode.

## VS Code

Add the server to `.vscode/mcp.json` in a project, or run **MCP: Open User Configuration** from the Command Palette to use it in every project:

```json
{
  "servers": {
    "privacy": {
      "type": "stdio",
      "command": "uvx",
      "args": ["mcp-server-privacy-compliance-assistant"]
    }
  }
}
```

## Claude Code

```bash
claude mcp add privacy -- uvx mcp-server-privacy-compliance-assistant
```

To make it available in every project, add `--scope user`: `claude mcp add --scope user privacy -- uvx mcp-server-privacy-compliance-assistant`.

## Docker

Use [`examples/docker_mcp.json`](https://github.com/itssaeedyari/mcp-server-privacy-compliance-assistant/blob/main/examples/docker_mcp.json). It runs the image with no network, a read-only filesystem and no mounted folders.

## With the OWASP ASVS and PCI DSS assistants

All three servers can run side by side in one client; see [Working with the Security Assistants](Working-with-the-Security-Assistants) and [`examples/all_servers.json`](https://github.com/itssaeedyari/mcp-server-privacy-compliance-assistant/blob/main/examples/all_servers.json).

## Tips

- **"Server failed to start" or "uvx: command not found":** desktop apps often do not see your shell's `PATH`. Use the full path to uvx as `command` (`which uvx` on macOS/Linux, `where uvx` on Windows).
- **You do not need to name the tools.** Ask normally, such as *"What does our cookie banner need for users in France and California?"* or *"Can we host our Brazilian customer data in Virginia?"*. If an assistant answers from memory instead of using the tools, add this once as a standing instruction (Cursor: Settings > Rules > User Rules; Claude Desktop: profile preferences or a Project's instructions):

  > For questions about personal data, consent, privacy notices, data subject requests, breach notification or moving data between countries, use the privacy MCP tools and quote the IDs, deadlines and source_url they return, with each deadline in the unit returned.

- **Codes:** `CA` is Canada and `US-CA` is California. `US` alone makes the assistant ask which state applies. Law names such as `GDPR`, `CCPA` and `LGPD`, and canonical IDs such as `PRIVACY:US-CA`, work wherever a code does.
- **Approvals:** clients usually ask before each tool call. All tools are read-only, so you can allow them permanently if your client offers that.

## Testing without a chat app

The [MCP Inspector](https://github.com/modelcontextprotocol/inspector) lets you call the tools by hand:

```bash
npx @modelcontextprotocol/inspector uvx mcp-server-privacy-compliance-assistant                              # web UI
npx @modelcontextprotocol/inspector --cli uvx mcp-server-privacy-compliance-assistant --method tools/list    # CLI
```
