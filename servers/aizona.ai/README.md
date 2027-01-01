# aizona.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/aizona.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://aizona.ai/mcp` | 11 | [`b1ba1f6765e4`](b03a888ff3229aff3e64.json) | 2027-01-01 |

## Tools at `https://aizona.ai/mcp`

- `create_quote_handoff_url`: `Build a canonical https://aizona.ai/request-quote URL with trade and optional city, ZIP, business and a short issue summary. Read-only: no…`
- `get_business_profile`: `One owner-site corroborated business profile: licenses, service-area cities, and public phone or hours when the profile page shows them. Us…`
- `get_home_problem_guide`: `Read one reviewed /fix guide by id: causes, safe steps, stop signs, and the page URL. Use list_home_problem_guides for ids, and get_safe_fi…`
- `get_local_demand_signals`: `Active public weather, air-quality, aggregate permit, and annual utility-baseline demand signals for a US market (default Arizona / Phoenix…`
- `get_local_regulations`: `General information (not legal advice) on Arizona HOA topics (e.g. hoa-fines-arizona) or the ROC handyman exemption, with statute links che…`
- `get_page_markdown`: `Markdown for one AIZona page by path. Use this to read a page, not to search contractors. Valid paths: directory, directory/methodology, fi…`
- `get_safe_first_steps`: `Match a plain-language home problem to safe first steps and one suggested trade search. Use get_home_problem_guide for the full reviewed gu…`
- `list_coverage`: `List covered trades and cities with license-record counts and the single ROC snapshot date. Use search_verified_pros to list contractors in…`
- `list_home_problem_guides`: `List reviewed /fix guide ids, trades, urgency, and page URLs. Use get_home_problem_guide to read one guide, and get_safe_first_steps to mat…`
- `search_verified_pros`: `Find licensed contractors for one trade in one Phoenix-area city or ZIP. Returns license class, status, and the ROC snapshot date. Use get_…`
- `verify_contractor_license`: `Check one Arizona ROC license number, or the licenses on one business id, against AIZona's ROC snapshot. Returns status, class, snapshot da…`

## Changes

- 2027-01-01: [count changed, description changed, instructions changed, schema changed, tool added, tool removed](../../deltas/2027-01-01/b03a888ff3229aff3e64.json): `1 tool(s) added; 2 tool(s) removed; server instructions changed; 83 field(s) changed; signals: length_more_than_doubled`
- 2026-12-30: [schema changed](../../deltas/2026-12-30/b03a888ff3229aff3e64.json): `7 field(s) changed`
- 2026-12-27: [count changed, description changed, instructions changed, schema changed, tool added](../../deltas/2026-12-27/b03a888ff3229aff3e64.json): `2 tool(s) added; server instructions changed; 363 field(s) changed; signals: length_more_than_doubled, url_introduced`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://aizona.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
