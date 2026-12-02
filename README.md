# Sazabi for Cursor

[Sazabi](https://sazabi.ai) is an AI observability platform. Its agents investigate your production logs and issues, find the root cause, and help you fix problems faster.

This plugin connects Cursor to the Sazabi MCP server, so you can work with your Sazabi projects without leaving the editor.

## What you get

Through one remote MCP server (`sazabi`, at `https://mcp.sazabi.com/mcp`), Cursor can:

- Query and search your logs
- List, read, and manage issues
- Start and follow Sazabi agent threads
- Use the rest of the Sazabi API through the `search` and `execute` tools

## Install

1. Install the plugin from the Cursor Marketplace.
2. Open **Cursor Settings > MCP**. The `sazabi` server will show as needing authentication.
3. Start the sign-in from the server's entry. Your browser opens, you choose which organization and project the connection may access, and Cursor acts as you.

No API key is needed. From the Cursor CLI, run `cursor-agent mcp login sazabi`.

### Manual setup

If you prefer to configure the server yourself, add this to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "sazabi": {
      "type": "http",
      "url": "https://mcp.sazabi.com/mcp"
    }
  }
}
```

## Learn more

- [Sazabi](https://sazabi.ai)
- [Sazabi docs](https://docs.sazabi.com)

Contact: rut@sazabi.ai

## License

MIT
