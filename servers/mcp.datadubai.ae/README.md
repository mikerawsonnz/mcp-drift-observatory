# mcp.datadubai.ae: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/mcp.datadubai.ae.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://mcp.datadubai.ae/mcp` | 6 | [`9db7afdc2a8b`](87a0215660d4325d2ccd.json) | 2026-12-01 |

## Tools at `https://mcp.datadubai.ae/mcp`

- `fetch`: `Fetch the full readable record for one project, community, developer or area by its id ("type:slug", e.g. "community:dubai-marina") — the s…`
- `get_entity`: `Get the full statistics record for one project, community, developer or area by slug (the last part of its page address, e.g. dubai-marina)…`
- `get_market_summary`: `Get the overall Dubai property market summary: sales count, median price and AED/sqft, year-on-year changes, off-plan share, bedroom and pr…`
- `get_monthly_report`: `Get the monthly Dubai property market report: key figures (sales, median price, AED/sqft, year-on-year), summary facts, top movers and a re…`
- `list_rankings`: `List top rankings. kind: rents (communities by median annual rent, AED), yields (communities by gross rental yield %), communities (by numb…`
- `search`: `Search Dubai projects, communities, developers and areas by name (case- and accent-insensitive, all query words must match; exact > prefix…`

## Changes

- 2026-12-01: [schema changed](../../deltas/2026-12-01/87a0215660d4325d2ccd.json): `35 field(s) changed`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://mcp.datadubai.ae/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
