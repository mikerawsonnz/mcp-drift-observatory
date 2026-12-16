# www.transfersco.africa: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/www.transfersco.africa.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://www.transfersco.africa/v1/mcp/public` | 3 | [`b487bce07018`](4456ca3e05c1f2720631.json) | 2026-12-16 |

## Tools at `https://www.transfersco.africa/v1/mcp/public`

- `find_tours`: `Search TransfersCO's guided tours and day experiences across Africa — safari and game drives, Victoria Falls, Cape Town and the Winelands,…`
- `quote_car_hire`: `Get TransfersCO's self-drive car-hire rates — one all-in price per vehicle class across the SADC countries (South Africa, Namibia, Botswana…`
- `quote_transfer`: `Get TransfersCO's fixed, all-in price for a private car between two places anywhere in the world — airport pickups and drop-offs, hotel-to-…`

## Changes

- 2026-12-16: [description changed, instructions changed](../../deltas/2026-12-16/4456ca3e05c1f2720631.json): `server instructions changed; 1 field(s) changed`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://www.transfersco.africa/v1/mcp/public"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
