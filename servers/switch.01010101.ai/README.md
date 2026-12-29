# switch.01010101.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/switch.01010101.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://switch.01010101.ai/mcp` | 3 | [`f0cce734ebf7`](88015bc772d1bff5692f.json) | 2026-12-29 |

## Tools at `https://switch.01010101.ai/mcp`

- `list_switches`: `List the AI setting switches worth checking for one service (training opt-out, memory, data sharing, history retention) from a static offli…`
- `make_state_record`: `Generate a timestamped state record for one AI setting switch from values you observed yourself (service, switch, observed state, date, met…`
- `verify_checklist`: `Return an ordered self-check checklist for inspecting AI setting switches on one service. Use it when the task is 'how do I check whether t…`

## Changes

- 2026-12-29: [description changed](../../deltas/2026-12-29/88015bc772d1bff5692f.json): `1 field(s) changed, wording only`
- 2026-12-20: [description changed](../../deltas/2026-12-20/88015bc772d1bff5692f.json): `1 field(s) changed, wording only`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://switch.01010101.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
