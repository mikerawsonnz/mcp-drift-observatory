# mcp.agentgates.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/mcp.agentgates.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://mcp.agentgates.ai/compute` | 3 | [`2ea49d105c28`](8e123eb71203886e049b.json) | 2026-12-30 |

## Tools at `https://mcp.agentgates.ai/compute`

- `compute_docs`: `Returns the Agentgates compute docs, read live (markdown written for an agent to follow in one pass): the plans with live prices, how to pa…`
- `compute_plans`: `Lists the computers Agentgates rents to agents, by the hour (by the minute on a plan whose card carries minMinutes): confidential ones (Int…`
- `compute_quote`: `Gets the exact price of one machine without paying: sends the create request with no payment and returns the API's HTTP 402 offer, one leg…`

## Changes

- 2026-12-30: [instructions changed](../../deltas/2026-12-30/8e123eb71203886e049b.json): `server instructions changed`
- 2026-12-29: [instructions changed](../../deltas/2026-12-29/8e123eb71203886e049b.json): `server instructions changed`
- 2026-12-28: [instructions changed](../../deltas/2026-12-28/8e123eb71203886e049b.json): `server instructions changed; signals: url_introduced`
- 2026-12-27: [instructions changed](../../deltas/2026-12-27/8e123eb71203886e049b.json): `server instructions changed; signals: url_introduced`
- 2026-12-26: [instructions changed](../../deltas/2026-12-26/8e123eb71203886e049b.json): `server instructions changed`
- 2026-12-17: [instructions changed](../../deltas/2026-12-17/8e123eb71203886e049b.json): `server instructions changed`
- 2026-12-16: [instructions changed, schema changed](../../deltas/2026-12-16/8e123eb71203886e049b.json): `server instructions changed; 2 field(s) changed`
- 2026-12-15: [instructions changed](../../deltas/2026-12-15/8e123eb71203886e049b.json): `server instructions changed`
- 2026-12-14: [description changed, instructions changed, schema changed](../../deltas/2026-12-14/8e123eb71203886e049b.json): `server instructions changed; 18 field(s) changed`
- 2026-12-13: [description changed, instructions changed, schema changed](../../deltas/2026-12-13/8e123eb71203886e049b.json): `server instructions changed; 8 field(s) changed`
- 2026-12-10: [instructions changed](../../deltas/2026-12-10/8e123eb71203886e049b.json): `server instructions changed`
- 2026-11-20: [schema changed](../../deltas/2026-11-20/8e123eb71203886e049b.json): `17 field(s) changed; signals: credential_shaped_string_introduced` **(notable)**
- 2026-11-19: [schema changed](../../deltas/2026-11-19/8e123eb71203886e049b.json): `3 field(s) changed`
- 2026-11-18: [schema changed](../../deltas/2026-11-18/8e123eb71203886e049b.json): `30 field(s) changed`
- 2026-11-13: [description changed, schema changed](../../deltas/2026-11-13/8e123eb71203886e049b.json): `11 field(s) changed; signals: length_more_than_doubled`
- 2026-11-12: [annotation changed, description changed, field changed, schema changed](../../deltas/2026-11-12/8e123eb71203886e049b.json): `26 field(s) changed`
- 2026-11-11: [schema changed](../../deltas/2026-11-11/8e123eb71203886e049b.json): `7 field(s) changed`
- 2026-11-07: [description changed, schema changed](../../deltas/2026-11-07/8e123eb71203886e049b.json): `7 field(s) changed`
- 2026-11-06: [description changed, schema changed](../../deltas/2026-11-06/8e123eb71203886e049b.json): `47 field(s) changed`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://mcp.agentgates.ai/compute"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
