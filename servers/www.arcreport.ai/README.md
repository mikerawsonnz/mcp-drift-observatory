# www.arcreport.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/www.arcreport.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://www.arcreport.ai/api/ask` | 27 | [`2d45085375f3`](5990de195db11012fcfb.json) | 2026-12-12 |
| `https://www.arcreport.ai/api/mcp` | 8 | [`08847f62ec30`](5b7f6412bf3c3e91b70c.json) | 2026-12-11 |

## Tools at `https://www.arcreport.ai/api/ask`

- `agent_commerce_adoption`: `Read ARC's agent commerce adoption counts, category and commerce platform rates from saved HTTP checks, including Checkout WebMCP among mea…`
- `agent_leaderboard`: `Read ARC's open agent leaderboard: cart success over the fixed ARC-100 v1 test set for each agent path ARC measures (ARC browser shoppers A…`
- `ask_arc`: `Ask ARC in plain words, or read whether an AI agent can reach checkout for a brand the ARC Index already lists. Use it for a free-text ques…`
- `before_checkout`: `Call this right before your agent tries to check out at a store, or when a user asks "can my agent check out at <store>?". Not for an attem…`
- `can_agent_checkout`: `Call when you need a saved checkout-link check for any public store URL, not only Index brands. It returns the plain-HTTP checkout check al…`
- `compare`: `Call this when a user names 2 or more stores for the same item and asks which one to use, or when you must choose between a few stores and…`
- `dataset_info`: `Get the download links for ARC's latest open dataset snapshot. For counts without a download use agent_commerce_adoption or protocol_matrix…`
- `find_agent_ready_stores`: `Find stores where a saved check shows an AI agent can reach checkout, for running shoes, beauty, clothing, home goods, or another product n…`
- `find_stores`: `Call this when you need to pick a store for a product need and want one where a saved check shows an agent reached checkout. When the user…`
- `generate_fixes`: `Draft starter files and snippets for the failed Agent Readiness Grade audits of one store: robots.txt allow rules for AI agents and crawler…`
- `get_agent_facts`: `Read free ARC agent facts for a store or product with no login. For many stores in one category use list_category_agent_facts; for product…`
- `get_benchmark`: `Read the ARC Agent Shopping Index pilot results (pilot, not a ranking): whether 3 AI models, called through the OpenRouter API (not the con…`
- `google_checkout_readiness`: `Read saved public Google agentic checkout readiness checks for a store. For product data and policies use product_data_check; for the gener…`
- `guide`: `Call this when a person at a store (a CEO, a marketing or e-commerce manager, or a developer) asks where their store is on the journey to A…`
- `list_category_agent_facts`: `List free ARC agent facts by category (beauty, footwear, apparel, …) with no login. For one store use get_agent_facts. Ranked by newest rea…`
- `precheck`: `Check if an AI agent can reach checkout on a store before trying, with the full saved record for one store. For the short answer right befo…`
- `precheck_bulk`: `Check up to 100 stores in one call: the precheck read for each store domain or URL. For one store use before_checkout or precheck; to pick…`
- `product_data_check`: `Read the latest saved product data and return/shipping policy check for one store, from its pages and structured data. For whether an agent…`
- `protocol_matrix`: `Read ARC's neutral Protocol Matrix: for UCP, ACP, PAP, WebMCP, MCP and agent payment protocols, how many checked stores declare, validate,…`
- `report_outcome`: `Call this right after your agent tried to check out at a store, to log, record or report what happened: it reached checkout, a captcha stop…`
- `store_card`: `Read a public store card and any saved statement from the brand. For what ARC measured at the store use store_record; for a checkout answer…`
- `store_record`: `Call this when a user asks what ARC recorded for a store, or you need the citable store page. For a go or no-go answer right before a check…`
- `submit_leaderboard_run`: `Submit your agent's run against ARC-100 v1 to ARC's open leaderboard. To read the leaderboard use agent_leaderboard; to report one checkout…`
- `validate_ucp_profile`: `Validate a Universal Commerce Protocol (UCP) business profile against the published UCP JSON Schema (current release) and spec rules: autho…`
- `weekly_rundown`: `Call this when a user asks what changed this week across the stores ARC reads every day (the Store Ledger), as totals per change kind. For…`
- `what_changed`: `Call this when a user asks what changed at a store, or across the ~1,214 well-known stores ARC reads every day (the Store Ledger), over the…`
- `why_blocked_and_fix`: `Call this after before_checkout says reaches_checkout is false or null, or when an agent got stuck at a store and you want the reason and t…`

## Tools at `https://www.arcreport.ai/api/mcp`

- `can_agent_checkout`: `Call when you need a saved checkout-link check for any public store URL, not only Index brands. It returns the plain-HTTP checkout check al…`
- `check_store`: `Check if an AI agent can reach checkout on a store before trying. Call this with a store domain, such as allbirds.com. For the plain-HTTP c…`
- `find_stores`: `Find stores where a saved check shows an AI agent can reach checkout. For one named store use check_store. Filter by platform, protocol, ca…`
- `get_store_hub`: `Look up a free ARC store card by host. For whether an agent can reach checkout there use check_store. Includes saved measurements and brand…`
- `google_checkout_readiness`: `Read saved public Google agentic checkout readiness checks for a store. For product data and policies use product_data_check; for the gener…`
- `product_data_check`: `Read the latest saved product data and return/shipping policy check for one store, from its pages and structured data. For whether an agent…`
- `report_checkout`: `Report how far one agent got at one store, after the attempt. Before an attempt use check_store (before_checkout on /api/ask). Free, no log…`
- `weekly_rundown`: `Call this when a user asks what changed this week across the stores ARC reads every day (the Store Ledger), as totals per change kind. For…`

## Changes

- 2026-12-12: [description changed](../../deltas/2026-12-12/5990de195db11012fcfb.json): `1 field(s) changed, wording only`
- 2026-12-11: [annotation changed, description changed](../../deltas/2026-12-11/5b7f6412bf3c3e91b70c.json): `14 field(s) changed`
- 2026-12-11: [annotation changed, description changed, schema changed](../../deltas/2026-12-11/5990de195db11012fcfb.json): `130 field(s) changed`
- 2026-12-10: [instructions changed](../../deltas/2026-12-10/5b7f6412bf3c3e91b70c.json): `server instructions changed`
- 2026-12-10: [count changed, instructions changed, tool added](../../deltas/2026-12-10/5990de195db11012fcfb.json): `20 tool(s) added; server instructions changed; signals: url_introduced`
- 2026-12-09: [instructions changed](../../deltas/2026-12-09/5b7f6412bf3c3e91b70c.json): `server instructions changed`
- 2026-12-08: [annotation changed, description changed, field changed, instructions changed, schema changed](../../deltas/2026-12-08/5990de195db11012fcfb.json): `server instructions changed; 9 field(s) changed`
- 2026-12-08: [count changed, description changed, instructions changed, schema changed, tool added](../../deltas/2026-12-08/5b7f6412bf3c3e91b70c.json): `1 tool(s) added; server instructions changed; 9 field(s) changed`
- 2026-12-07: [description changed, schema changed](../../deltas/2026-12-07/5990de195db11012fcfb.json): `11 field(s) changed; signals: url_introduced`
- 2026-12-07: [annotation changed, count changed, description changed, schema changed, tool removed](../../deltas/2026-12-07/5b7f6412bf3c3e91b70c.json): `12 tool(s) removed; 17 field(s) changed`
- 2026-12-06: [description changed, schema changed](../../deltas/2026-12-06/5b7f6412bf3c3e91b70c.json): `8 field(s) changed`
- 2026-12-06: [schema changed](../../deltas/2026-12-06/5990de195db11012fcfb.json): `2 field(s) changed`
- 2026-11-26: [description changed](../../deltas/2026-11-26/5b7f6412bf3c3e91b70c.json): `1 field(s) changed`
- 2026-11-20: [description changed](../../deltas/2026-11-20/5990de195db11012fcfb.json): `2 field(s) changed`
- 2026-11-19: [description changed, schema changed](../../deltas/2026-11-19/5990de195db11012fcfb.json): `6 field(s) changed`
- 2026-11-17: [schema changed](../../deltas/2026-11-17/5b7f6412bf3c3e91b70c.json): `6 field(s) changed; signals: length_more_than_doubled`
- 2026-11-17: [count changed, description changed, schema changed, tool added](../../deltas/2026-11-17/5990de195db11012fcfb.json): `1 tool(s) added; 10 field(s) changed; signals: imperative_language_introduced, length_more_than_doubled` **(notable)**
- 2026-11-16: [description changed, schema changed](../../deltas/2026-11-16/5b7f6412bf3c3e91b70c.json): `6 field(s) changed`
- 2026-11-16: [count changed, description changed, schema changed, tool removed](../../deltas/2026-11-16/5990de195db11012fcfb.json): `19 tool(s) removed; 7 field(s) changed`
- 2026-11-07: [description changed, schema changed](../../deltas/2026-11-07/5b7f6412bf3c3e91b70c.json): `9 field(s) changed; signals: length_more_than_doubled`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://www.arcreport.ai/api/ask"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
