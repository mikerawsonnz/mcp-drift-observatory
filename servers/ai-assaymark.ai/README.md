# ai-assaymark.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/ai-assaymark.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://ai-assaymark.ai/mcp` | 2 | [`799dcaea0798`](9e96e8d3012afa3374e7.json) | 2026-12-30 |

## Tools at `https://ai-assaymark.ai/mcp`

- `get_assessment`: `Get AssayMark's automated, evidence-weighed risk estimate for one server across seven axes, with when it was last assessed. Check a server…`
- `search_servers`: `Find agent protocol servers (MCP, A2A, x402 and more) that AssayMark has assessed, by name fragment, domain, or repository/package/endpoint…`

## Changes

- 2026-12-30: [description changed, schema changed](../../deltas/2026-12-30/9e96e8d3012afa3374e7.json): `2 field(s) changed, wording only; signals: length_more_than_doubled`
- 2026-12-27: [schema changed](../../deltas/2026-12-27/9e96e8d3012afa3374e7.json): `3 field(s) changed`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://ai-assaymark.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
