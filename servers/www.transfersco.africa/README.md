# www.transfersco.africa: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/www.transfersco.africa.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://www.transfersco.africa/v1/mcp/public` | 4 | [`95e95c1d12d0`](4456ca3e05c1f2720631.json) | 2026-12-17 |

## Tools at `https://www.transfersco.africa/v1/mcp/public`

- `find_tours`: `Search TransfersCO's guided tours and day experiences in Africa — safaris and game drives, cultural and city tours, adventure activities an…`
- `quote_car_hire`: `Get TransfersCO's self-drive car-hire rates — one rate per vehicle class for the whole hire, with that class's excess, deposit and kilometr…`
- `quote_medical_transfer`: `Get TransfersCO's price for a planned, non-emergency medical transfer: a pre-booked journey to or from a hospital, clinic, care home or hom…`
- `quote_transfer`: `Get TransfersCO's fixed, all-in price for a private car between two places anywhere in the world — airport pickups and drop-offs, hotel-to-…`

## Changes

- 2026-12-17: [count changed, description changed, instructions changed, schema changed, tool added](../../deltas/2026-12-17/4456ca3e05c1f2720631.json): `1 tool(s) added; server instructions changed; 8 field(s) changed; signals: length_more_than_doubled`
- 2026-12-16: [description changed, instructions changed](../../deltas/2026-12-16/4456ca3e05c1f2720631.json): `server instructions changed; 1 field(s) changed`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://www.transfersco.africa/v1/mcp/public"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
