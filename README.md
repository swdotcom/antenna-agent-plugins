# antenna-agent-plugins

Antenna plugins for AI agent marketplaces. Each plugin connects an agent to the
[Antenna MCP server](https://docs.antenna.dev/mcp-server) at
`https://app.antenna.dev/api/mcp` (Streamable HTTP, OAuth with dynamic client
registration). No credentials are stored here: you sign in to Antenna and pick
your enterprise when you approve access.

| Agent | Plugin |
|---|---|
| Devin | [`plugins/devin`](plugins/devin) |

## Devin

Install **Antenna** from Devin's Marketplace, or install this plugin directly:

```bash
devin plugins install --local ./plugins/devin
```

The Marketplace lists `plugins/devin` pinned to a commit of this repository in
[CognitionAI/devin-marketplace](https://github.com/CognitionAI/devin-marketplace).
After a change here merges, open a PR there that bumps the `sha` in
`plugins/antenna/.devin-plugin/plugin.json`, or Marketplace users keep the old
version.
