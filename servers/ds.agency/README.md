# ds.agency: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/ds.agency.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://ds.agency/mcp` | 6 | [`3aac7c837082`](f573c9736a517820090f.json) | 2026-12-31 |

## Tools at `https://ds.agency/mcp`

- `external_references`: `Get dated reference prices in USD per million input/output tokens, rental offers [GPU, GB, USD/hour], benchmark scores (%) and latency with…`
- `find_models`: `Rank paid text models by USD cost. Specify input and output tokens PER CALL, number of calls, and optionally minimum context, provider and…`
- `get_indexes`: `Get daily cost and context indexes for up to 90 days.`
- `list_providers`: `List provider prefixes and current listing counts.`
- `model_details`: `Get the last observed USD rates, ranges, first and last dates, pricing changes and listing status for a model ID.`
- `price_history`: `Look up a model ID over the last 1 to 90 UTC days. Missing prices are null.`

## Changes

- None observed since we started watching.

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://ds.agency/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
