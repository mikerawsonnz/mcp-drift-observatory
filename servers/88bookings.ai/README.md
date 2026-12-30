# 88bookings.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/88bookings.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://88bookings.ai/mcp` | 4 | [`71fd7cd94ece`](5e165ad08d0495c48d29.json) | 2026-12-30 |

## Tools at `https://88bookings.ai/mcp`

- `get_platform_stats`: `Quick overview of 88bookings.ai: number of active public venues, categories, cities/metro areas and states covered.`
- `get_venue_details`: `Get full public details for one venue by its slug or id: description, address, suburb/city/state, categories, services with prices (AUD) an…`
- `list_categories_and_cities`: `List the beauty & wellness categories on 88bookings.ai with venue counts, popular services, and covered Australian cities/metro areas and s…`
- `search_venues`: `Search Australian beauty & wellness venues on 88bookings.ai by free-text query, category (e.g. massage, nails, lashes, brows, hair, waxing,…`

## Changes

- 2026-12-30: [annotation changed](../../deltas/2026-12-30/5e165ad08d0495c48d29.json): `4 field(s) changed`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://88bookings.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
