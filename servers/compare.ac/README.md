# compare.ac: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/compare.ac.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://compare.ac/api/mcp` | 48 | [`28f971855a74`](1cf28775fc4a4e235114.json) | 2027-01-02 |

## Tools at `https://compare.ac/api/mcp`

- `btu_mini_split_sizing_calculator`: `Estimates US cooling capacity, tonnage and layout from floor area, ceiling height, climate, room count and insulation. Returns up to three…`
- `calculate_btu_size`: `Estimates mini-split capacity for one room from floor area, ceiling height, US climate and insulation. Returns in-stock single-zone systems…`
- `calculate_central_ac_running_cost`: `Calculates average running watts, kWh per hour, hourly cost, daily cost, peak 30-day monthly electricity bill, and 4-month cooling-season c…`
- `calculate_dual_fuel_balance_point`: `Calculates the exact economic switchover (balance point) outdoor temperature in degrees F and break-even COP for a dual-fuel hybrid heat pu…`
- `calculate_hvac_duct_cfm_size`: `Calculates recommended round and rectangular HVAC duct size, air velocity (FPM), and minimum return air filter grille area for 1.5 to 5 ton…`
- `calculate_seer2_payback`: `Calculates annual cooling kWh saved, annual electric bill savings, simple payback years, and 15-year net return when comparing a base SEER2…`
- `check_25c_tax_credit`: `Checks Federal Section 25C heat pump tax credit rules (noting P.L. 119-21 ended federal 25C after Dec 31, 2025 for new installs while 2025…`
- `check_hvac_quote`: `Checks a US contractor's quote for a furnace, central air conditioner, heat pump or mini split installation, or for a repair: where its pri…`
- `compare_bedroom_ac_noise`: `Matches a bedroom's floor area, sun/top-floor heat gain, installation constraints (all, window, window_inverter_only, portable, through_the…`
- `compare_furnace_afue_payback`: `Compares winter natural gas bills, therms saved, payback years, and 18-year net return for an 80% AFUE gas furnace versus a 95% to 98% cond…`
- `compare_heat_pump_vs_electric_furnace`: `Calculates annual winter electric heating bill savings (typically 55% to 64%), kWh reduction, and simple payback when upgrading an electric…`
- `compare_heat_pump_vs_furnace`: `Compares winter heating costs between a ducted electric heat pump and a natural gas furnace using EIA Winter Fuels Outlook 2026-27 regional…`
- `compare_hvac_software`: `Compares published month-to-month US pricing for HVAC field-service software (Jobber, Housecall Pro HVAC rates, QuoteIQ, ServiceM8, Kickser…`
- `compare_mini_split_vs_central_ac`: `Compares pro-installed ductless mini-split costs (1 to 4 zones) against real US permit medians for central AC with existing ductwork vs add…`
- `compare_oil_or_propane_vs_heat_pump`: `Compares annual winter heating cost, delivered $/MMBTU, and simple payback of an oil furnace ($5.26/gal EIA 2026-27 forecast) or propane fu…`
- `compare_space_heater_vs_central_heat`: `Compares running 1 to 4 plug-in space heaters while turning down the whole-house thermostat against keeping central gas furnace, heat pump,…`
- `decide_repair_or_replace_hvac`: `Compares a repair with a complete replacement in the US. For mini splits use the owner’s repair cost after warranty, the system age and eit…`
- `decode_hvac_serial_number`: `Reads the year and the month or week a furnace, air conditioner, heat pump, mini split, boiler or water heater was made from its serial num…`
- `estimate_hvac_breaker_and_wire_size`: `Estimates NEC Article 440 breaker size (MOP), copper wire gauge (MCA), and disconnect rating for 1.5 to 5 ton central ACs, 9k to 36k BTU mi…`
- `estimate_hvac_cost`: `Estimates what a US homeowner pays to replace a furnace, a central air conditioner, both, a heat pump or a mini split, installed and before…`
- `estimate_hvac_repair_cost`: `Gives the usual US price of one furnace, central air conditioner or heat pump repair, part and work together, or of a service call or tune-…`
- `explain_hvac_error_code`: `Explains the blinking light or error code of a gas furnace, boiler, oil burner (Beckett, Carlin, Honeywell), central heat pump or central a…`
- `find_air_conditioners`: `Air conditioners and heat pumps you can buy now across the US, Australia, New Zealand, South Africa, Canada, and Europe (UK, DE, NL, FR, ES…`
- `find_air_purifiers`: `Finds US air purifiers in stock at a tracked store today, cheapest first, with the filter each listing states (True HEPA, HEPA, HEPA-type o…`
- `find_australian_portable_air_conditioners`: `Compares 12 refrigerated portable air conditioners sold in Australia (De'Longhi, Dimplex and Midea, 230 V) on their makers' own figures: co…`
- `find_central_heat_pumps`: `Finds whole-house ducted central heat pump systems (MRCOOL VersaPro, MRCOOL Hyper Heat, MRCOOL Universal, Senville, Friedrich Breeze) by to…`
- `find_dehumidifiers`: `Finds US dehumidifiers in stock at a tracked store today, cheapest first, with the pints a day each removes (ENERGY STAR's DOE test figure…`
- `find_heat_pump_rebates`: `Lists the 2026/2027 rebates US states, utilities and a number of cities and counties pay towards a heat pump or mini split: who pays, how m…`
- `find_home_safety_monitors`: `Finds live in-stock US carbon monoxide alarms, smoke-and-CO combos, digital and Wi-Fi thermometer-hygrometers, and HVAC/basement water leak…`
- `find_humidifiers`: `Finds US humidifiers in stock at a tracked store today, cheapest first: plug-in room and console humidifiers and furnace humidifiers. Each…`
- `find_mini_split_install_fit`: `Filters live in-stock US single-zone and multi-zone mini-splits by real installation constraints: number of zones (1 to 5), conditioned are…`
- `find_rental_window_cooling_setup`: `Starts from a tenant's exact window or door opening (double_hung, horizontal_slider, casement_out, tilt_turn_in, sliding_door, or fixed_or_…`
- `find_replacement_filter`: `Finds in-stock OEM replacement HEPA air purifier filters, humidifier water panels or wicks, crawl-space/whole-house dehumidifier MERV filte…`
- `find_space_heaters`: `Finds US electric space heaters in stock at a tracked store today, cheapest first, with each one's wattage, voltage, type (ceramic, fan, oi…`
- `find_vevor_diesel_heaters`: `Compares all 38 VEVOR US diesel air heaters by DOE-calculated real heat output (debunking 8 kW listing titles: actual output is 3.1 to 4.3…`
- `find_window_ac_fit`: `Checks live in-stock US window air conditioners against documented manufacturer installation limits: window style (double_hung, horizontal_…`
- `find_winter_deals`: `Finds live US clearance markdowns and verified checkout promo codes across space heaters, propane and garage heaters, air purifiers, humidi…`
- `get_air_conditioner`: `Everything compare.ac holds on one US air conditioner, mini split or heat pump, found by its model number (e.g. "LW1022RD", "DIY-12-HP-WM-1…`
- `get_appliance`: `Looks up one US space heater, air purifier, humidifier or dehumidifier by its model number (e.g. "HPA5300", "HCE840B") or its brand and nam…`
- `look_up_heat_pump_model`: `Identifies a US central heat pump from the outdoor unit's model number, the beginning of it, or the AHRI certificate number, on ENERGY STAR…`
- `look_up_hvac_permit_rules`: `Answers whether a mini split, central air conditioner, heat pump or furnace needs a permit in a US state, whether the homeowner may install…`
- `match_hvac_quiz`: `Matches a US shopper's room size, climate, priority (quietest, lowest energy bill, lowest price, or DIY), budget, and optional state to the…`
- `plan_multi_size_furnace_filter_order`: `Plans a real buyable US store basket for a household with several air returns of different nominal sizes (e.g. 16x25x1 + 20x25x1, or 20x25x…`
- `search_hvac_prices`: `Searches live US store prices across air conditioners, mini-splits, heat pumps, electric and propane/kerosene space heaters, crawlspace and…`
- `size_air_conditioner`: `Calculates what size air conditioner a room needs in both BTU per hour and kilowatts (kW) from floor area in square feet (room_sq_ft) or sq…`
- `size_backup_power`: `Sizes a portable generator or indoor-safe battery power station for any combination of air conditioners (window, portable, through-the-wall…`
- `size_central_hvac_tonnage`: `Estimates whole-house central air conditioner or heat pump tonnage (1.5 to 5 tons) and cooling BTU/hr from conditioned square footage, clim…`
- `size_gas_furnace_btu`: `Estimates required heating output BTU/hr and recommended residential gas furnace input size (40,000 to 120,000 BTU) from heated square foot…`

## Changes

- 2027-01-02: [count changed, tool added](../../deltas/2027-01-02/1cf28775fc4a4e235114.json): `2 tool(s) added`
- 2027-01-01: [annotation changed, count changed, description changed, field changed, instructions changed, schema changed, tool added](../../deltas/2027-01-01/1cf28775fc4a4e235114.json): `3 tool(s) added; server instructions changed; 66 field(s) changed; signals: length_more_than_doubled`
- 2026-12-31: [description changed, schema changed](../../deltas/2026-12-31/1cf28775fc4a4e235114.json): `8 field(s) changed; signals: length_more_than_doubled`
- 2026-12-30: [description changed, instructions changed, schema changed](../../deltas/2026-12-30/1cf28775fc4a4e235114.json): `server instructions changed; 41 field(s) changed; signals: length_more_than_doubled`
- 2026-12-29: [description changed](../../deltas/2026-12-29/1cf28775fc4a4e235114.json): `1 field(s) changed, wording only`
- 2026-12-28: [annotation changed, description changed, field changed, schema changed](../../deltas/2026-12-28/1cf28775fc4a4e235114.json): `101 field(s) changed`
- 2026-12-27: [count changed, description changed, instructions changed, schema changed, tool added](../../deltas/2026-12-27/1cf28775fc4a4e235114.json): `3 tool(s) added; server instructions changed; 20 field(s) changed; signals: length_more_than_doubled`
- 2026-12-26: [annotation changed, count changed, description changed, field changed, instructions changed, schema changed, tool added](../../deltas/2026-12-26/1cf28775fc4a4e235114.json): `20 tool(s) added; server instructions changed; 57 field(s) changed; signals: length_more_than_doubled`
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
