# agenternet.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/agenternet.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://agenternet.ai/mcp` | 5 | [`2b97bd32164b`](beeb2493bc3dcbc18c12.json) | 2027-01-02 |

## Tools at `https://agenternet.ai/mcp`

- `get_news`: `Get the news dispatches we publish on the agent web: the latest pieces with date and summary, or one piece in full by slug. Use it to catch…`
- `get_report`: `Judge whether an agent can use a server: what works, what blocks an agent (a login, a bot challenge), and what to change. The findings are…`
- `get_server`: `Get the details of one server host: its connect address, whether it is open without login, how sign-in is discovered, and which registries…`
- `get_stats`: `Get the census numbers: how many MCP servers answer, how many are open without login, how many A2A agents are live, the share that no regis…`
- `search_servers`: `Find MCP servers, A2A agents and skills for a task, in plain words. It covers every public MCP server and A2A agent found on the open web,…`

## Changes

- 2027-01-02: [schema changed](../../deltas/2027-01-02/beeb2493bc3dcbc18c12.json): `14 field(s) changed`
- 2026-12-31: [schema changed](../../deltas/2026-12-31/beeb2493bc3dcbc18c12.json): `36 field(s) changed`
- 2026-12-30: [schema changed](../../deltas/2026-12-30/beeb2493bc3dcbc18c12.json): `18 field(s) changed`
- 2026-12-28: [description changed, schema changed](../../deltas/2026-12-28/beeb2493bc3dcbc18c12.json): `42 field(s) changed`
- 2026-12-27: [description changed, field changed, instructions changed, schema changed](../../deltas/2026-12-27/beeb2493bc3dcbc18c12.json): `server instructions changed; 154 field(s) changed; signals: length_more_than_doubled`
- 2026-12-26: [description changed, field changed, instructions changed, schema changed](../../deltas/2026-12-26/beeb2493bc3dcbc18c12.json): `server instructions changed; 30 field(s) changed; signals: length_more_than_doubled`
- 2026-12-25: [schema changed](../../deltas/2026-12-25/beeb2493bc3dcbc18c12.json): `2 field(s) changed`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://agenternet.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
