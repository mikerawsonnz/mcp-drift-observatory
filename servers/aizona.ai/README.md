# aizona.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/aizona.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://aizona.ai/mcp` | 10 | [`af296a5d4115`](b03a888ff3229aff3e64.json) | 2026-12-26 |

## Tools at `https://aizona.ai/mcp`

- `create_quote_handoff_url`: `Build a canonical https://aizona.ai/request-quote URL with trade and optional city, ZIP, business and a short issue summary. Read-only: no…`
- `diagnose_home_issue`: `Backward-compatible alias of get_safe_first_steps. Match a plain-language HVAC or plumbing problem to AIZona's guides: urgency, safety step…`
- `get_business_profile`: `One AIZona business record by owner-site domain or id (entity:owner-site:{domain}).`
- `get_icm_context`: `Markdown for an AIZona page by path: directory, directory/hvac, directory/hvac/mesa (or us/az/mesa/hvac), directory/business/{domain}, fix/…`
- `get_local_demand_signals`: `Active public weather, air-quality, aggregate permit, and annual utility-baseline demand signals for a US market (default Arizona / Phoenix…`
- `get_local_regulations`: `General information (not legal advice) on Arizona HOA topics (e.g. hoa-fines-arizona) or the ROC handyman exemption, with statute links che…`
- `get_safe_first_steps`: `Match a plain-language home problem to AIZona's reviewed guides. Every response includes a life-safety stop: gas smell, fire, carbon monoxi…`
- `list_coverage`: `Trades and cities AIZona covers, with license-record counts and as-of dates.`
- `search_verified_pros`: `Find licensed contractors (Arizona ROC records) for a trade in a Phoenix-area city or ZIP. Returns license class, status and as-of date. AI…`
- `verify_contractor_license`: `Look up an Arizona ROC license number (or a business id) in AIZona's ROC snapshot. Returns status, class, as-of date and the ROC lookup URL…`

## Changes

- None observed since we started watching.

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://aizona.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
