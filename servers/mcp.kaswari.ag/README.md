# mcp.kaswari.ag: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/mcp.kaswari.ag.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://mcp.kaswari.ag/ag` | 179 | [`44f3a6be1a13`](b78fc44936bbc1606569.json) | 2027-01-02 |

## Tools at `https://mcp.kaswari.ag/ag`

- `compare_parcels`: `Alias of kaswari_listing_comps_calc. Parcel comps for one listing.`
- `crop_formation_hits`: `Jobs already stored for one user. GET /api/v10/research/crop-formation/hits. Required query user_id. 0 outcome units.`
- `crop_formation_job`: `Any crop the caller names. POST /api/v10/research/crop-formation/job. Returns the live Grow, APSIM, ORYZA, and DSSAT record plus the typed…`
- `get_land_passport`: `Alias of kaswari_listing_payload. One listing record. Not a separate price.`
- `kaswari_ag_macro_examples`: `FAOSTAT macro example catalog. GET /api/v10/kaswari/public/ag-macro/examples. executable=false rows are not locked codes. 0 outcome units.`
- `kaswari_ag_macro_protocol`: `Public FAOSTAT protocol. GET /api/v10/kaswari/public/ag-macro/protocol. 0 outcome units.`
- `kaswari_ag_macro_query`: `FAOSTAT Fenix series. POST /api/v10/kaswari/developers/ag-macro/query. 1 outcome unit. Provenance faostat_fenix_v1. Requires a Bearer key.`
- `kaswari_agronomist_desk`: `One Victorian client note from the listing, climate, layers, grow zone, farm-twin catalog, and crop-twin bodies. Prints only figures those…`
- `kaswari_ask_protocol`: `Ask dock wire protocol. GET /api/v10/kaswari/public/ask/protocol. Not the developer API door.`
- `kaswari_ask_turn`: `Programmatic Ask turn. POST /api/v10/kaswari/developers/ask/turn. question is required. visual_cards use kaswari_ask_visual_card/v1. Requir…`
- `kaswari_au_ic_memo`: `AU IC memo fields. GET /api/v10/kaswari/developers/listings/{listing_id}/au-ic-memo. Requires a Bearer key.`
- `kaswari_au_kafi`: `KAFI series. GET /api/v10/kaswari/developers/au-research/kafi. state is required. Requires a Bearer key.`
- `kaswari_au_research_capabilities`: `AU research capability file. GET /api/v10/kaswari/developers/au-research/capabilities. Scope rnd:au_research:read. 0 outcome units. csiro_a…`
- `kaswari_au_research_protocol`: `AU research protocol. GET /api/v10/kaswari/developers/au-research/protocol. Distillery research routes stay closed. Requires a Bearer key.`
- `kaswari_au_research_source_registry`: `AU research source registry. GET /api/v10/kaswari/developers/au-research/source-registry. Scope rnd:au_research:read. 0 outcome units.`
- `kaswari_climate_directory_discover`: `Lexical offer search. GET /api/v10/kaswari/developers/climate-directory/discover. Scope climate:discover. Query keys q, iso, demand_class,…`
- `kaswari_climate_directory_ingest`: `POST /api/v10/kaswari/developers/climate-directory/ingest. The handler returns 422 receive_path_refused. The directory does not create metr…`
- `kaswari_climate_directory_offer`: `One climate offer. GET /api/v10/kaswari/developers/climate-directory/offers/{layer_id}. 1 outcome unit.`
- `kaswari_climate_directory_protocol`: `Climate directory protocol. GET /api/v10/kaswari/climate-directory/protocol. The handler takes no developer key. 0 outcome units.`
- `kaswari_climate_directory_risk_solutions`: `Climate directory risk-solution list. GET /api/v10/kaswari/climate-directory/ag-risk-solutions. 0 outcome units.`
- `kaswari_climate_directory_sample`: `Point sample. POST /api/v10/kaswari/developers/climate-directory/sample. Scope climate:retrieve. Body keeps layer_id or offer_id, lat, and…`
- `kaswari_cn_ag_land_sheet`: `China ag-land sheet. POST /api/v10/kaswari/cn-lands/ag-land-sheet. Body is flat, or the same keys inside land. 土地承包经营权 and 土地经营权 are farmla…`
- `kaswari_cn_plot_reading`: `China plot file. GET /api/v10/kaswari/cn-lands/plot-reading. Query keys lat and lng. SoilGrids clay, sand, and pH, and the 2023 Open-Meteo…`
- `kaswari_compliance_check`: `Listing compliance envelope. Bearer kk_live_ or kk_test_. GET /api/v1/agentforce/listings/{listing_id}/compliance. listing_id is required.…`
- `kaswari_de_dual_use_protocol`: `Germany dual-use protocol. GET /api/v10/kaswari/de-dual-use/protocol. The handler takes no developer key. 0 outcome units.`
- `kaswari_developer_ag_macro_protocol`: `Keyed FAOSTAT protocol. GET /api/v10/kaswari/developers/ag-macro/protocol. 0 outcome units.`
- `kaswari_developer_ag_macro_series`: `Structured FAOSTAT series. GET /api/v10/kaswari/developers/ag-macro/series. Scope ag_macro:read. Required query keys domain, area, item, el…`
- `kaswari_developer_apsim`: `Same crop-twin envelope as kaswari_run_crop_simulation. POST /api/v10/kaswari/developers/simulation/apsim. latitude and longitude are requi…`
- `kaswari_developer_changelog`: `API changelog. GET /api/v10/kaswari/public/developers/changelog.`
- `kaswari_developer_errors`: `Stable error catalog. GET /api/v10/kaswari/public/developers/errors. 0 outcome units.`
- `kaswari_developer_events_ping`: `Signed developer.ping event. POST /api/v10/kaswari/developers/events/ping. Empty body. 0 outcome units. signature is present when KASWARI_D…`
- `kaswari_developer_events_spec`: `Signed developer event contract. GET /api/v10/kaswari/public/developers/events. 0 outcome units.`
- `kaswari_developer_events_verify`: `Check a Kaswari-Signature. POST /api/v10/kaswari/developers/events/verify. Required signature. Optional body string or payload object. 503…`
- `kaswari_developer_harness_report`: `POST /api/v10/kaswari/developers/harness-reports. The same kk_live_ or kk_test_ bearer maps the report to that key, organization, and user.…`
- `kaswari_developer_india_land_contract`: `Keyed India land contract. GET /api/v10/kaswari/developers/india-land/contract. 0 outcome units.`
- `kaswari_developer_india_land_crosscheck`: `Keyed India land crosscheck. POST /api/v10/kaswari/developers/india-land/crosscheck. Body is the JSON the handler already parses. The first…`
- `kaswari_developer_india_land_dashboard`: `Keyed India land dashboard. POST /api/v10/kaswari/developers/india-land/dashboard. 5 outcome units. title_guarantee is false.`
- `kaswari_developer_india_land_dashboard_contract`: `Keyed India land dashboard contract. GET /api/v10/kaswari/developers/india-land/dashboard/contract. 0 outcome units.`
- `kaswari_developer_india_land_findings`: `Keyed India land findings. GET /api/v10/kaswari/developers/india-land/findings. 1 outcome unit. title_guarantee is false.`
- `kaswari_developer_india_land_promote`: `Keyed India land promote. POST /api/v10/kaswari/developers/india-land/promote. Body is the JSON the handler already parses. The first call…`
- `kaswari_developer_india_land_protocol`: `Keyed India land protocol. GET /api/v10/kaswari/developers/india-land/protocol. Scope rnd:india_land:read. 0 outcome units. title_guarantee…`
- `kaswari_developer_listing_irr`: `Stored IRR and cap rate on the listing file. GET /api/v10/kaswari/developers/listings/{listing_id}/irr. Scope calc:irr. 5 outcome units. Wh…`
- `kaswari_developer_listings_search`: `Same catalog as public listing search. GET /api/v10/kaswari/developers/listings/search. Scope listings:search. q is the substring field. ft…`
- `kaswari_developer_me`: `Key identity, scopes, and remaining daily outcome units. GET /api/v10/kaswari/developers/me. Requires a Bearer key.`
- `kaswari_developer_parcel_evidence_packet`: `One stored packet. GET /api/v10/kaswari/developers/parcel-evidence/packets/{packet_id}. Scope rnd:parcel_evidence:read. packet_id is a UUID…`
- `kaswari_developer_parcel_evidence_protocol`: `Keyed parcel-evidence protocol. GET /api/v10/kaswari/developers/parcel-evidence/protocol. 0 outcome units.`
- `kaswari_developer_pipeline`: `CRM pipeline snapshot. GET /api/v10/kaswari/developers/pipeline. Distinct from the Agentforce pipeline tool. Requires a Bearer key.`
- `kaswari_developer_regional_comps`: `Regional comps analytics. GET /api/v10/kaswari/developers/comps. region is required. lookback_months is sent only when the caller sets it.…`
- `kaswari_developer_scopes`: `Mintable scope catalog. GET /api/v10/kaswari/public/developers/scopes. 0 outcome units.`
- `kaswari_developer_territory_heatmap`: `Tenant territory heatmap. GET /api/v10/kaswari/developers/territory/{region}/heatmap. metric and resolution are omitted unless the caller s…`
- `kaswari_developer_usage`: `Today's outcome-unit usage. GET /api/v10/kaswari/developers/usage. 0 additional units. Requires a Bearer key.`
- `kaswari_developers_protocol`: `Developer platform wire protocol. GET /api/v10/kaswari/public/developers/protocol. The catalog is REST and MCP. 0 outcome units.`
- `kaswari_enterprise_desk`: `GET /api/v10/kaswari/public/enterprise/desk. Query listing_slug and decision_key. Optional country is TH, SG, IN, or US. Purchase stays fal…`
- `kaswari_enterprise_global_agroforestry`: `Global agroforestry meeting file. GET /api/v10/kaswari/listing-underwriting/global-agroforestry. Purchase stays false. Recording is not a p…`
- `kaswari_enterprise_india_agroforestry`: `India agroforestry meeting file. GET /api/v10/kaswari/listing-underwriting/india-agroforestry. 0 outcome units.`
- `kaswari_enterprise_meeting`: `Enterprise meeting file. GET /api/v10/kaswari/marketplace/enterprise-meeting. An empty surface reads the index. 0 outcome units.`
- `kaswari_enterprise_meeting_page`: `One enterprise meeting page. GET /api/v10/kaswari/marketplace/enterprise-meeting/{id}. id is the page id. 0 outcome units.`
- `kaswari_enterprise_meeting_room`: `Enterprise meeting room. GET /api/v10/kaswari/marketplace/meeting-room. An empty surface reads the index. 0 outcome units.`
- `kaswari_enterprise_us_agroforestry`: `US agroforestry meeting file. GET /api/v10/kaswari/listing-underwriting/us-agroforestry. Purchase stays false. Recording is not adoption. 0…`
- `kaswari_farm_twin_catalog`: `Farm twin structure catalog. GET /api/v10/kaswari/developers/farm-twin/catalog. Requires a Bearer key.`
- and 119 more in [b78fc44936bbc1606569.json](b78fc44936bbc1606569.json)

## Changes

- 2027-01-02: [count changed, instructions changed, tool added](../../deltas/2027-01-02/b78fc44936bbc1606569.json): `10 tool(s) added; server instructions changed`
- 2026-12-31: [count changed, description changed, schema changed, tool added](../../deltas/2026-12-31/b78fc44936bbc1606569.json): `2 tool(s) added; 5 field(s) changed`
- 2026-12-18: [description changed](../../deltas/2026-12-18/b78fc44936bbc1606569.json): `2 field(s) changed, wording only`
- 2026-12-15: [annotation changed, count changed, description changed, instructions changed, schema changed, tool added, tool removed](../../deltas/2026-12-15/b78fc44936bbc1606569.json): `1 tool(s) added; 10 tool(s) removed; server instructions changed; 54 field(s) changed; signals: length_more_than_doubled, url_introduced`
- 2026-12-07: [count changed, description changed, schema changed, tool added](../../deltas/2026-12-07/b78fc44936bbc1606569.json): `49 tool(s) added; 46 field(s) changed; signals: length_more_than_doubled, url_introduced`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://mcp.kaswari.ag/ag"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
