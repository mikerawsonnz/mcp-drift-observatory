# mcp.ovation.ae: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/mcp.ovation.ae.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://mcp.ovation.ae/mcp` | 9 | [`decb9b8008b8`](15da461563e2f0eb1275.json) | 2026-12-10 |

## Tools at `https://mcp.ovation.ae/mcp`

- `area_insights`: `Summarise a Dubai area's off-plan projects on Ovation's map: how many are on sale, the developers, the lowest from-price, the lowest exact…`
- `book_call`: `Request a 15-minute consultation call with Ovation Properties at a time from list_call_slots. This does NOT book the call: it creates a pen…`
- `compare_projects`: `Compare two or three Dubai off-plan projects side by side: developer, area, handover, payment plan, from-price and exact prices by bedroom…`
- `get_project`: `Get one Dubai off-plan project's details: developer, area, sale status, handover, payment plan, from-price and exact prices by bedroom coun…`
- `get_request_status`: `Check the status of a call or interest request made with book_call or register_interest: awaiting the buyer's confirmation, confirmed and s…`
- `list_call_slots`: `List free times for a 15-minute consultation call with Ovation Properties (Dubai time). Pick one and pass its start to book_call. Read-only.`
- `register_interest`: `Register a buyer's interest in a Dubai off-plan project or area with Ovation Properties, so the sales team gets in touch. This does NOT sub…`
- `search_projects`: `Find Dubai off-plan projects by area, developer, bedrooms, budget (AED), handover year or quarter, sale status, property type, or distance…`
- `station_insights`: `List Dubai off-plan projects within a distance (default 2 km) of a Dubai Metro station, nearest first, with the distance, exact prices by b…`

## Changes

- None observed since we started watching.

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://mcp.ovation.ae/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
