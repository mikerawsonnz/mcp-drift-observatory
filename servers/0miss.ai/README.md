# 0miss.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/0miss.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://0miss.ai/mcp` | 4 | [`b87e7661ee8f`](0d6baddf7add46a68ae4.json) | 2026-12-03 |

## Tools at `https://0miss.ai/mcp`

- `estimate_missed_calls_cost`: `Estimates how much revenue a local business loses to unanswered calls (calls per week x share that wanted to book x average ticket), and wh…`
- `get_0miss_for_business_type`: `Returns how 0miss works for one type of business: the typical missed-call problems of that sector, how the assistant handles them, an examp…`
- `get_0miss_overview`: `0miss is an AI voice receptionist for local appointment businesses in Spain (salons, clinics, dentists, physios, vets, gyms, garages, spas)…`
- `get_0miss_pricing`: `Returns the current 0miss plans: monthly price in EUR (VAT included), included call minutes, what each plan adds, the free trial and what h…`

## Changes

- None observed since we started watching.

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://0miss.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
