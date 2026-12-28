# bizmoon.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/bizmoon.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://bizmoon.ai/api/mcp` | 6 | [`2cc6f63f0ca8`](60513f782b423d70a731.json) | 2026-12-28 |

## Tools at `https://bizmoon.ai/api/mcp`

- `changes_since`: `Everything published since a given date, optionally for one jurisdiction, newest first. Suits recurring checks: the newest publishedDate fr…`
- `get_regulatory_change`: `Fetch one regulatory document by id: title, jurisdiction, agencies, category, published and effective dates, AI summary, and full descripti…`
- `get_tariff_exposure`: `Check which current US tariff actions likely touch the goods a business buys from overseas. Give a plain description of the products and wh…`
- `list_jurisdictions`: `List every jurisdiction and official register Bizmoon monitors, with the most recent publication date, and when the source was last checked…`
- `search_funding_programs`: `Search federal and state grant and incentive programs (grants.gov plus state economic development agencies) by keyword, jurisdiction, agenc…`
- `search_regulatory_changes`: `Search US federal and state regulatory documents ingested from official registers, with AI summaries, agencies, effective dates, and source…`

## Changes

- 2026-12-28: [description changed](../../deltas/2026-12-28/60513f782b423d70a731.json): `6 field(s) changed, wording only`
- 2026-12-25: [description changed](../../deltas/2026-12-25/60513f782b423d70a731.json): `1 field(s) changed, wording only`
- 2026-12-12: [description changed](../../deltas/2026-12-12/60513f782b423d70a731.json): `1 field(s) changed, wording only`
- 2026-12-05: [count changed, tool added](../../deltas/2026-12-05/60513f782b423d70a731.json): `1 tool(s) added`
- 2026-11-25: [schema changed](../../deltas/2026-11-25/60513f782b423d70a731.json): `2 field(s) changed; signals: length_more_than_doubled`
- 2026-11-19: [description changed](../../deltas/2026-11-19/60513f782b423d70a731.json): `4 field(s) changed`
- 2026-09-19: [annotation changed, description changed, schema changed](../../deltas/2026-09-19/60513f782b423d70a731.json): `13 field(s) changed`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://bizmoon.ai/api/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
