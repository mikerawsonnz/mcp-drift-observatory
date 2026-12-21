# mcp.ovation.ae: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/mcp.ovation.ae.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://mcp.ovation.ae/mcp` | 11 | [`810547e495db`](15da461563e2f0eb1275.json) | 2026-12-21 |

## Tools at `https://mcp.ovation.ae/mcp`

- `area_insights`: `Summarise a UAE area or emirate's off-plan projects on Ovation's map (Dubai, Abu Dhabi or Ras Al Khaimah): how many are on sale, the develo…`
- `book_call`: `Request a 15-minute consultation call with Ovation Properties at a time from list_call_slots. This does NOT book the call: it creates a pen…`
- `compare_projects`: `Compare two or three UAE off-plan projects (Dubai, Abu Dhabi or Ras Al Khaimah) side by side: developer, area, emirate, handover, payment p…`
- `get_latest_launches`: `List Dubai's newest off-plan launches tracked by Ovation Properties, newest verified launch date first: project, developer, area, launch da…`
- `get_project`: `Get one UAE off-plan project's details (Dubai, Abu Dhabi or Ras Al Khaimah): developer, area, emirate, sale status, handover, payment plan,…`
- `get_request_status`: `Check the status of a call or interest request made with book_call or register_interest: awaiting the buyer's confirmation, confirmed and s…`
- `list_call_slots`: `List free times for a 15-minute consultation call with Ovation Properties (Dubai time). Pick one and pass its start to book_call. Read-only.`
- `list_market_guides`: `List Ovation Properties' latest Dubai real estate blog posts and area guides on ovation.ae, newest first, with title, date, short summary a…`
- `register_interest`: `Register a buyer's interest in a Dubai off-plan project or area with Ovation Properties, so the sales team gets in touch. This does NOT sub…`
- `search_projects`: `Find UAE off-plan projects across Dubai, Abu Dhabi and Ras Al Khaimah by area or emirate, developer, bedrooms, budget (AED), handover year…`
- `station_insights`: `List Dubai off-plan projects within a distance (default 2 km) of a Dubai Metro station, nearest first, with the distance, exact prices by b…`

## Changes

- 2026-12-21: [description changed, field changed, instructions changed, schema changed](../../deltas/2026-12-21/15da461563e2f0eb1275.json): `server instructions changed; 7 field(s) changed; signals: length_more_than_doubled, url_introduced`
- 2026-12-19: [count changed, instructions changed, tool added](../../deltas/2026-12-19/15da461563e2f0eb1275.json): `2 tool(s) added; server instructions changed; signals: url_introduced`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://mcp.ovation.ae/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
