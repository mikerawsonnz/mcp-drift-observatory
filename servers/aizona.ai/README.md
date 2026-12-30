# aizona.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/aizona.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://aizona.ai/mcp` | 12 | [`3ce7163e711b`](b03a888ff3229aff3e64.json) | 2026-12-30 |

## Tools at `https://aizona.ai/mcp`

- `create_quote_handoff_url`: `Build a canonical https://aizona.ai/request-quote URL with trade and optional city, ZIP, business and a short issue summary. Read-only: no…`
- `diagnose_home_issue`: `Backward-compatible alias of get_safe_first_steps. Match a plain-language home problem to AIZona's guides: urgency, safety steps, trade and…`
- `get_business_profile`: `One AIZona business record by owner-site domain or id (entity:owner-site:{domain}).`
- `get_home_problem_guide`: `Return one reviewed /fix guide by id, including safe steps, stop signs, and the canonical URL. Emergency guides include life_safety_stop an…`
- `get_icm_context`: `Markdown for an AIZona page by path. Valid paths: directory, directory/methodology, fix, directory/hvac, directory/plumbing, directory/roof…`
- `get_local_demand_signals`: `Active public weather, air-quality, aggregate permit, and annual utility-baseline demand signals for a US market (default Arizona / Phoenix…`
- `get_local_regulations`: `General information (not legal advice) on Arizona HOA topics (e.g. hoa-fines-arizona) or the ROC handyman exemption, with statute links che…`
- `get_safe_first_steps`: `Match a plain-language home problem to AIZona's reviewed guides. Every response includes a life-safety stop: gas smell, fire, carbon monoxi…`
- `list_coverage`: `Trades and cities AIZona covers, with license-record counts and as-of dates.`
- `list_home_problem_guides`: `List AIZona's reviewed /fix home-problem guides with trade, urgency, and canonical URL. No prices.`
- `search_verified_pros`: `Find licensed contractors (Arizona ROC records) for a trade in a Phoenix-area city or ZIP. Returns license class, status and as-of date. AI…`
- `verify_contractor_license`: `Look up an Arizona ROC license number (or a business id) in AIZona's ROC snapshot. Returns status, class, as-of date and the ROC lookup URL…`

## Changes

- 2026-12-30: [schema changed](../../deltas/2026-12-30/b03a888ff3229aff3e64.json): `7 field(s) changed`
- 2026-12-27: [count changed, description changed, instructions changed, schema changed, tool added](../../deltas/2026-12-27/b03a888ff3229aff3e64.json): `2 tool(s) added; server instructions changed; 363 field(s) changed; signals: length_more_than_doubled, url_introduced`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://aizona.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
