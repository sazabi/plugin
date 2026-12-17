# sazabi-plugin

Sazabi for AI coding agents: investigate production incidents, query logs, and run the Sazabi agent through the Sazabi MCP server.

## Supported tools

| Tool | Status |
| --- | --- |
| [Claude Code](https://docs.anthropic.com/en/docs/claude-code) | Supported |
| [Cursor](https://cursor.com) | Supported |
| [OpenAI Codex](https://openai.com/codex/) | Supported |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli) | Supported |
| [Antigravity](https://antigravity.google) | Supported |
| [GitHub Copilot CLI](https://docs.github.com/en/copilot/concepts/agents/about-plugins), [VS Code](https://code.visualstudio.com/docs/agent-customization/agent-plugins), [Kimi Code](https://kimi.com), [Grok Build](https://x.ai/cli) | Supported through `npx plugins add` |

## Installation

```bash
npx plugins add sazabi/plugin
```

That's it. [`plugins`](https://github.com/vercel-labs/plugins) finds every supported agent installed on your machine and installs this plugin into each one, including its MCP server. Sign-in happens in your browser on first use.

### Claude Code

```text
/plugin marketplace add sazabi/plugin
/plugin install sazabi@sazabi
```

Then run `/mcp` and authenticate the `sazabi` server.

### Cursor

Install **Sazabi** from the Cursor Marketplace, then start the sign-in from **Cursor Settings > MCP**. From the CLI: `cursor-agent mcp login sazabi`.

### Codex

```sh
codex plugin marketplace add sazabi/plugin
codex plugin add sazabi@sazabi
```

Then start the `sazabi` MCP server from `/mcp`.

### Gemini CLI

```sh
gemini extensions install https://github.com/sazabi/plugin
```

Then run `/mcp auth sazabi` in a session.

### Antigravity

```sh
agy plugin install https://github.com/sazabi/plugin
```

Run the same command again to update. `agy plugin uninstall sazabi` removes it.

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

## What it does

[Sazabi](https://www.sazabi.com) is an AI observability platform. Its agents investigate your production logs and issues, find the root cause, and help you fix problems faster.

The plugin connects your agent to the Sazabi MCP server at `https://mcp.sazabi.com/mcp`. Sign-in uses OAuth in your browser, where you pick the organization and project the connection may access. No API key is needed.

With it, your agent can query and search logs, list and manage issues, start and follow Sazabi agent threads, and reach the rest of the Sazabi API through the `search` and `execute` tools.

## Learn more

- [Sazabi](https://www.sazabi.com)
- [Sazabi docs](https://docs.sazabi.com)

Contact: rut@sazabi.ai

## License

MIT
