# www.arcreport.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/www.arcreport.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://www.arcreport.ai/api/ask` | 27 | [`fc2050f85db2`](5990de195db11012fcfb.json) | 2026-12-10 |
| `https://www.arcreport.ai/api/mcp` | 8 | [`947eea49d113`](5b7f6412bf3c3e91b70c.json) | 2026-12-10 |

## Tools at `https://www.arcreport.ai/api/ask`

- `agent_commerce_adoption`: `Read ARC's agent commerce adoption counts, category and commerce platform rates from saved HTTP checks, including Checkout WebMCP among mea…`
- `agent_leaderboard`: `Read ARC's open agent leaderboard: cart success over the fixed ARC-100 v1 test set for each agent path ARC measures (ARC browser shoppers A…`
- `ask_arc`: `Read whether an AI agent can reach checkout for a brand the ARC Index already lists. Use it for 'is <brand> agent-ready?', 'how does <brand…`
- `before_checkout`: `Call this right before your agent tries to check out at a store, or when a user asks "can my agent check out at <store>?". Not for an attem…`
- `can_agent_checkout`: `Call when you need a saved checkout-link check for any public store URL, not only Index brands. Use it for 'what stops an agent at <store>…`
- `compare`: `Call this when a user names 2 or more stores for the same item and asks which one to use, or when you must choose between a few stores and…`
- `dataset_info`: `Latest open ARC dataset snapshot (start with store_answers: one plain answer per store on whether AI agents can find products and get a che…`
- `find_agent_ready_stores`: `Find stores where a saved check shows an AI agent can reach checkout, for running shoes, beauty, clothing, home goods, or another product n…`
- `find_stores`: `Call this when you need to pick a store for a product need and want one where a saved check shows an agent reached checkout. Filters: categ…`
- `generate_fixes`: `Starter files and snippets for the failed Agent Readiness Grade audits of one store: robots.txt allow rules for AI agents and crawlers, a U…`
- `get_agent_facts`: `Read free ARC agent facts for a store or product with no login. Returns TypeSafe Jev typed decisions (use-case mention, price clarity, agen…`
- `get_benchmark`: `ARC Agent Shopping Index pilot results (pilot, not a ranking): whether 3 AI models, called through the OpenRouter API (not the consumer app…`
- `google_checkout_readiness`: `Read saved public Google agentic checkout readiness checks for a store. Free; no new scan or paid calls. Merchant Center feed eligibility c…`
- `guide`: `Call this when a person at a store (a CEO, a marketing or e-commerce manager, or a developer) asks where their store is on the journey to A…`
- `list_category_agent_facts`: `List free ARC agent facts by category (beauty, footwear, apparel, …) with no login. Ranked by newest real Jev scores. JSON: GET /api/agent-…`
- `precheck`: `Check if an AI agent can reach checkout on a store before trying. It fits when the task is "can I check out at <store>?", "will my agent ge…`
- `precheck_bulk`: `The precheck read for up to 100 store domains or URLs in one call. Returns one precheck object per input, in order, each with an input fiel…`
- `product_data_check`: `Free latest saved product data and return/shipping policy check from the store's pages and structured data. Reads history only; no store fe…`
- `protocol_matrix`: `Read ARC's neutral Protocol Matrix: for UCP, ACP, PAP, WebMCP, MCP and agent payment protocols, how many checked stores declare, validate,…`
- `report_outcome`: `Call this right after your agent tried to check out at a store, to log, record or report what happened: it reached checkout, a captcha stop…`
- `store_card`: `Read a public store card and any saved statement from the brand. No outbound fetch or model calls. Brand statements are from the brand and…`
- `store_record`: `Call this when a user asks what ARC recorded for a store, or you need the citable store page. Returns the store page's verdict, checked_at…`
- `submit_leaderboard_run`: `Submit your agent's run against ARC-100 v1 to ARC's open leaderboard. Free. The run is listed as 'unverified' until ARC re-runs a sample. F…`
- `validate_ucp_profile`: `Validate a Universal Commerce Protocol (UCP) business profile against the published UCP JSON Schema (current release) and spec rules: autho…`
- `weekly_rundown`: `Call this when a user asks what changed this week across the stores ARC reads every day (the Store Ledger), as totals: how many stores star…`
- `what_changed`: `Call this when a user asks what changed at a store, or across the ~1,170 well-known stores ARC reads every day (the Store Ledger), over the…`
- `why_blocked_and_fix`: `Call this after before_checkout says reaches_checkout is false or null, or when an agent got stuck at a store and you want the reason and t…`

## Tools at `https://www.arcreport.ai/api/mcp`

- `can_agent_checkout`: `Call when you need a saved checkout-link check for any public store URL, not only Index brands. Use it for 'what stops an agent at <store>…`
- `check_store`: `Check if an AI agent can reach checkout on a store before trying. Call this with a store domain, such as allbirds.com. Returns the saved ch…`
- `find_stores`: `Find stores where a saved check shows an AI agent can reach checkout. Filter by platform, protocol, category, min_grade, or in_product_data…`
- `get_store_hub`: `Look up a free ARC store card by host. Includes saved measurements and brand_claim ownership metadata. Brand statements are not measured by…`
- `google_checkout_readiness`: `Read saved public Google agentic checkout readiness checks for a store. Free; no new scan or paid calls. Merchant Center feed eligibility c…`
- `product_data_check`: `Free latest saved product data and return/shipping policy check from the store's pages and structured data. Reads history only; no store fe…`
- `report_checkout`: `Report how far one agent got at one store. Free, no login. Omit contributor_key and ARC issues one. Emails, phones, street addresses, card…`
- `weekly_rundown`: `Call this when a user asks what changed this week across the stores ARC reads every day (the Store Ledger), as totals: how many stores star…`

## Changes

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
- 2026-11-07: [annotation changed, count changed, description changed, field changed, schema changed, tool added](../../deltas/2026-11-07/5990de195db11012fcfb.json): `7 tool(s) added; 53 field(s) changed; signals: url_introduced`
- 2026-11-06: [description changed](../../deltas/2026-11-06/5990de195db11012fcfb.json): `2 field(s) changed; signals: url_introduced`
- 2026-11-06: [description changed](../../deltas/2026-11-06/5b7f6412bf3c3e91b70c.json): `1 field(s) changed`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://www.arcreport.ai/api/ask"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
