# Sazabi plugin

[Sazabi](https://sazabi.ai) is an AI observability platform. Its agents investigate your production logs and issues, find the root cause, and help you fix problems faster.

This repo connects your coding agent to the Sazabi MCP server (`https://mcp.sazabi.com/mcp`). Sign-in uses OAuth in your browser, where you pick the organization and project the connection may access. No API key is needed.

With it, your agent can query and search logs, list and manage issues, start and follow Sazabi agent threads, and reach the rest of the Sazabi API through the `search` and `execute` tools.

## Install

### Cursor

Install **Sazabi** from the Cursor Marketplace, then start the sign-in from **Cursor Settings > MCP**. From the CLI: `cursor-agent mcp login sazabi`.

### Claude Code

```
/plugin marketplace add sazabi/plugin
/plugin install sazabi@sazabi
```

Then run `/mcp` and authenticate the `sazabi` server.

### Codex

```
codex plugin marketplace add sazabi/plugin
```

Then install **sazabi** from the plugin directory.

### Gemini CLI

```
gemini extensions install https://github.com/sazabi/plugin
```

Then run `/mcp auth sazabi` in a session.

### Any MCP client

Add this to your client's `mcp.json`:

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
