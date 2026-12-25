# compare.ac: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/compare.ac.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://compare.ac/api/mcp` | 20 | [`5ccd3b640220`](1cf28775fc4a4e235114.json) | 2026-12-25 |

## Tools at `https://compare.ac/api/mcp`

- `btu_mini_split_sizing_calculator`: `Sizes any US space from square footage, ceiling height, climate zone, room count (1-4), and insulation grade to exact BTU load, SEER2 tonna…`
- `calculate_btu_size`: `Calculates exact mini-split and heat pump BTU capacity from room square footage, ceiling height, US climate zone, insulation quality, and c…`
- `check_25c_tax_credit`: `Checks Federal Section 25C heat pump tax credit rules (noting P.L. 119-21 ended federal 25C after Dec 31, 2025 for new installs while 2025…`
- `check_hvac_quote`: `Checks a US contractor's quote for a furnace, central air conditioner, heat pump or mini split installation: where its price falls among th…`
- `estimate_hvac_cost`: `Estimates what a US homeowner pays to replace a furnace, a central air conditioner, both, a heat pump or a mini split, installed and before…`
- `explain_hvac_error_code`: `Explains the blinking light or the error code of a gas furnace or a mini split heat pump from the makers' own manuals: what the unit report…`
- `find_air_conditioners`: `US air conditioners and heat pumps in stock at a tracked store today, cheapest first: window units, portables, through-the-wall units and m…`
- `find_air_purifiers`: `Finds US air purifiers in stock at a tracked store today, cheapest first, with the filter each listing states (True HEPA, HEPA, HEPA-type o…`
- `find_central_heat_pumps`: `Finds whole-house ducted central heat pump systems (MRCOOL VersaPro, MRCOOL Hyper Heat, MRCOOL Universal, Senville, Friedrich Breeze) by to…`
- `find_dehumidifiers`: `Finds US dehumidifiers in stock at a tracked store today, cheapest first, with the pints a day each removes (ENERGY STAR's DOE test figure…`
- `find_heat_pump_rebates`: `Lists the 2026/2027 rebates US states and utilities pay towards a heat pump or mini split: who pays, how much, for which equipment and inco…`
- `find_humidifiers`: `Finds US humidifiers in stock at a tracked store today, cheapest first: plug-in room and console humidifiers and furnace humidifiers. Each…`
- `find_replacement_filter`: `Finds in-stock OEM replacement HEPA air purifier filters, humidifier water panels or wicks, and whole-house furnace/central HVAC air filter…`
- `find_space_heaters`: `Finds US electric space heaters in stock at a tracked store today, cheapest first, with each one's wattage, voltage, type (ceramic, fan, oi…`
- `find_winter_deals`: `Finds live US clearance markdowns and verified checkout promo codes across space heaters, propane and garage heaters, air purifiers, humidi…`
- `get_air_conditioner`: `Everything compare.ac holds on one US air conditioner, mini split or heat pump, found by its model number (e.g. "LW1022RD", "DIY-12-HP-WM-1…`
- `get_appliance`: `Looks up one US space heater, air purifier, humidifier or dehumidifier by its model number (e.g. "HPA5300", "HCE840B") or its brand and nam…`
- `search_hvac_prices`: `Searches live US store prices across air conditioners, mini-splits, heat pumps, electric and propane/kerosene space heaters, crawlspace and…`
- `size_air_conditioner`: `Calculates what size air conditioner a room needs: the cooling capacity in BTU per hour for a room of a given floor area in square feet, on…`
- `size_backup_power`: `Sizes a portable generator or indoor-safe battery power station for any combination of air conditioners (window, portable, through-the-wall…`

## Changes

- 2026-12-25: [annotation changed, count changed, description changed, field changed, instructions changed, schema changed, tool added](../../deltas/2026-12-25/1cf28775fc4a4e235114.json): `3 tool(s) added; server instructions changed; 5 field(s) changed`
- 2026-12-24: [count changed, instructions changed, schema changed, tool added](../../deltas/2026-12-24/1cf28775fc4a4e235114.json): `3 tool(s) added; server instructions changed; 10 field(s) changed; signals: imperative_language_introduced, length_more_than_doubled` **(notable)**
- 2026-12-20: [count changed, description changed, instructions changed, schema changed, tool added](../../deltas/2026-12-20/1cf28775fc4a4e235114.json): `1 tool(s) added; server instructions changed; 8 field(s) changed`
- 2026-12-10: [count changed, tool added](../../deltas/2026-12-10/1cf28775fc4a4e235114.json): `5 tool(s) added`
- 2026-12-01: [count changed, description changed, schema changed, tool added](../../deltas/2026-12-01/1cf28775fc4a4e235114.json): `4 tool(s) added; 3 field(s) changed`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://compare.ac/api/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
