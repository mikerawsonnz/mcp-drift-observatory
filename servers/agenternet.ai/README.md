# agenternet.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/agenternet.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://agenternet.ai/mcp` | 5 | [`1d4c544a6f78`](beeb2493bc3dcbc18c12.json) | 2026-12-25 |

## Tools at `https://agenternet.ai/mcp`

- `get_news`: `Get the news dispatches we publish on the agent web: the latest pieces with date and summary, or one piece in full by slug. Use it to catch…`
- `get_report`: `Judge whether an agent can use a server: what works, what blocks an agent (a login, broken tools), and how to fix it. Use it for questions…`
- `get_server`: `Get everything we know about one server host: its connect address, how it answered our latest probe, whether it is open without login, how…`
- `get_stats`: `Get the census numbers: how many MCP servers answer, how many are open without login, how many A2A agents are live, the share that no regis…`
- `search_servers`: `Find MCP servers and A2A agents for a task, in plain words. It covers every public MCP server and A2A agent we found on the open web (over…`

## Changes

- 2026-12-25: [schema changed](../../deltas/2026-12-25/beeb2493bc3dcbc18c12.json): `2 field(s) changed`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://agenternet.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
