# mcp.ovation.ae: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/mcp.ovation.ae.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://mcp.ovation.ae/mcp` | 18 | [`a3a2b68ef90b`](15da461563e2f0eb1275.json) | 2027-01-01 |

## Tools at `https://mcp.ovation.ae/mcp`

- `area_insights`: `Summarise a UAE area or emirate's off-plan projects on Ovation's map (Dubai, Abu Dhabi or Ras Al Khaimah): how many are on sale, the develo…`
- `book_call`: `Request a 15-minute consultation call with Ovation at a time from list_call_slots. This does NOT book the call: it creates a pending reques…`
- `compare_projects`: `Compare two or three UAE off-plan projects (Dubai, Abu Dhabi or Ras Al Khaimah) side by side: developer, area, emirate, handover, payment p…`
- `get_community`: `Get one Dubai villa or apartment community: developer, status, budget grade, price and its source, 2026 DLD sales, off-plan share, and the…`
- `get_dubai_2026_report`: `Ovation's Dubai 2026 Report: 15 findings on transaction values, top areas, price and rent changes, off-plan share, cash vs mortgage, budget…`
- `get_dubai_training`: `Ovation's Dubai in 20 Swipes guide: 20 topics covering the city's highways, business districts, industry, tourism, ready vs off-plan, villa…`
- `get_latest_launches`: `List Dubai's newest off-plan launches tracked by Ovation, newest verified launch date first: project, developer, area, launch date, startin…`
- `get_project`: `Get one UAE off-plan project's details (Dubai, Abu Dhabi or Ras Al Khaimah): developer, area, emirate, sale status, handover, payment plan,…`
- `get_project_brochure`: `Get the brochure and floor plans for one UAE off-plan project (Dubai, Abu Dhabi or Ras Al Khaimah). Give the project name or id. First, ask…`
- `get_request_status`: `Check the status of a call or interest request made with book_call or register_interest: awaiting the buyer's confirmation, confirmed and s…`
- `list_call_slots`: `List free times for a 15-minute consultation call with Ovation (Dubai time). Pick one and pass its start to book_call. Read-only. When you…`
- `list_freehold_areas`: `List the 152 Dubai freehold areas where non-UAE nationals can own property, grouped by part of Dubai (Central Dubai, Creek and East, Marina…`
- `list_market_guides`: `List Ovation's latest Dubai real estate blog posts and area guides on ovation.ae, newest first, with title, date, short summary and link. O…`
- `open_community_explorer`: `Open Ovation's interactive map of Dubai villa and apartment communities, shaded by budget grade. Use it when someone wants to see, browse o…`
- `register_interest`: `Register a buyer's interest in a UAE off-plan project or area with Ovation, so the sales team gets in touch. Ask the buyer for their name a…`
- `search_communities`: `Find Dubai villa and apartment communities from Ovation's community explorer. Filter by kind, budget grade (Entry, Mid, Premium, Luxury, Ul…`
- `search_projects`: `Find UAE off-plan projects across Dubai, Abu Dhabi and Ras Al Khaimah by area or emirate, developer, bedrooms, budget (AED), handover year…`
- `station_insights`: `List Dubai off-plan projects within a distance (default 2 km) of a Dubai Metro station, nearest first, with the distance, exact prices by b…`

## Changes

- 2027-01-01: [annotation changed, description changed, instructions changed, schema changed](../../deltas/2027-01-01/15da461563e2f0eb1275.json): `server instructions changed; 15 field(s) changed; signals: url_introduced`
- 2026-12-31: [count changed, description changed, instructions changed, schema changed, tool added](../../deltas/2026-12-31/15da461563e2f0eb1275.json): `1 tool(s) added; server instructions changed; 9 field(s) changed; signals: length_more_than_doubled`
- 2026-12-30: [count changed, description changed, instructions changed, tool added](../../deltas/2026-12-30/15da461563e2f0eb1275.json): `6 tool(s) added; server instructions changed; 11 field(s) changed; signals: url_introduced`
- 2026-12-21: [description changed, field changed, instructions changed, schema changed](../../deltas/2026-12-21/15da461563e2f0eb1275.json): `server instructions changed; 7 field(s) changed; signals: length_more_than_doubled, url_introduced`
- 2026-12-19: [count changed, instructions changed, tool added](../../deltas/2026-12-19/15da461563e2f0eb1275.json): `2 tool(s) added; server instructions changed; signals: url_introduced`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://mcp.ovation.ae/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
