# www.arcreport.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/www.arcreport.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://www.arcreport.ai/api/ask` | 27 | [`b71b4911e6c9`](5990de195db11012fcfb.json) | 2026-12-25 |
| `https://www.arcreport.ai/api/mcp` | 8 | [`01e175878ed4`](5b7f6412bf3c3e91b70c.json) | 2026-12-25 |

## Tools at `https://www.arcreport.ai/api/ask`

- `agent_commerce_adoption`: `Count agent commerce adoption across ARC's sample, by category and commerce platform. Use this when asked how many stores support agents, n…`
- `agent_leaderboard`: `Rank shopping agents, not stores, on ARC's open leaderboard. Use this when the question is which agent does best; for the 3-model pilot use…`
- `ask_arc`: `Answer a free-text question about AI agent checkout, or look up a brand by name on the ARC Index. Use this when you have plain words, a bra…`
- `before_checkout`: `Decide if a store's checkout has current evidence before your agent tries it. Use this when a user asks "can my agent check out at <store>?…`
- `can_agent_checkout`: `Inspect the agent-catalog HTTP lane alone for one public homepage or product URL: catalog, product, checkout link, UCP profile, blocks and…`
- `compare`: `Choose between 2 to 10 named stores: the one where an agent is most likely to reach checkout. Use this when a user names 2 or more stores f…`
- `dataset_info`: `Get the download links for ARC's latest open dataset snapshot (CSV and Parquet). Use this when you want the raw files to analyze yourself.…`
- `find_agent_ready_stores`: `List every row behind find_stores: each store whose saved check returned a checkout link in the last thirty days, with grade, grade expiry…`
- `find_stores`: `Pick a few stores for a product need where a saved check shows an agent reached checkout. Use this when no store is named yet and you want…`
- `generate_fixes`: `Draft starter files and snippets for the failed Agent Readiness Grade audits of one store: robots.txt allow rules for AI agents and crawler…`
- `get_agent_facts`: `Score one store or product page with ARC's typed agent facts, each with a confidence. Use this when you want a page judged for agents (pric…`
- `get_benchmark`: `Read the ARC Agent Shopping Index pilot results (pilot, not a ranking): whether 3 AI models, called through the OpenRouter API (not the con…`
- `google_checkout_readiness`: `Pre-check one store against Google's agentic checkout from saved public evidence: UCP profile, return window, shipping and product data. Us…`
- `guide`: `Advise a person who runs a store on its stage in the journey to AI assistants and the next 3 steps. Use this when a CEO, a marketing or e-c…`
- `list_category_agent_facts`: `List typed agent facts for every store in one category (beauty, footwear, apparel, …). Use this when you compare a category's stores on age…`
- `precheck`: `Return the full saved precheck record for one store: every route, blocker and receipt field, the same JSON as GET /api/precheck. Use this w…`
- `precheck_bulk`: `Screen a list of up to 100 store domains in one call: one precheck record each, in input order, with no pick. Use this when you batch-check…`
- `product_data_check`: `Read one store's saved product data and return and shipping policy check, from its pages and structured data. Use this when asked whether a…`
- `protocol_matrix`: `Break down store support per agentic commerce protocol (UCP, ACP, PAP, WebMCP, MCP, agent payments): how many checked stores declare, valid…`
- `report_outcome`: `Log one checkout attempt your agent already made at one store: it reached checkout, a captcha stopped it, it got as far as shipping, anythi…`
- `store_card`: `Show one store's public card: badge, platform, claim links and any saved statement from the brand. Use this when a user wants what the bran…`
- `store_record`: `Cite what ARC published about one store: its store page verdict, dated readings and fix, with page links. Use this when a user asks what AR…`
- `submit_leaderboard_run`: `Submit your agent's run against ARC-100 v1 to ARC's open leaderboard. Use this when you ran the whole test set. To read the leaderboard use…`
- `validate_ucp_profile`: `Validate one Universal Commerce Protocol (UCP) business profile against the published UCP JSON Schema (current release) and spec rules: aut…`
- `weekly_rundown`: `Tally the newest 7 days of measured changes per change kind across the stores in ARC's Store Ledger. Use this when a user asks what changed…`
- `what_changed`: `List dated changes at one store, or across the ~1,230 well-known stores in ARC's Store Ledger, over up to 7 calendar days ending on the new…`
- `why_blocked_and_fix`: `Diagnose why an agent cannot reach checkout at one store, with the fix recorded on its store page. Use this when before_checkout says reach…`

## Tools at `https://www.arcreport.ai/api/mcp`

- `can_agent_checkout`: `Call when you need a saved checkout-link check for any public store URL, not only Index brands. It returns the plain-HTTP checkout check al…`
- `check_store`: `Check if an AI agent can reach checkout on a store before trying. Call this with a store domain, such as allbirds.com. For the plain-HTTP c…`
- `find_stores`: `Find stores where a saved check shows an AI agent can reach checkout. For one named store use check_store. Filter by platform, protocol, ca…`
- `get_store_hub`: `Look up a free ARC store card by host. For whether an agent can reach checkout there use check_store. Includes saved measurements and brand…`
- `google_checkout_readiness`: `Read saved public Google agentic checkout readiness checks for a store. For product data and policies use product_data_check; for the gener…`
- `product_data_check`: `Read the latest saved product data and return/shipping policy check for one store, from its pages and structured data. For whether an agent…`
- `report_checkout`: `Report how far one agent got at one store, after the attempt. Before an attempt use check_store (before_checkout on /api/ask). Free, no log…`
- `weekly_rundown`: `Call this when a user asks what changed this week across the stores in ARC's Store Ledger, as totals per change kind. For the changes at on…`

## Changes

- 2026-12-25: [description changed, instructions changed](../../deltas/2026-12-25/5b7f6412bf3c3e91b70c.json): `server instructions changed; 2 field(s) changed`
- 2026-12-25: [annotation changed, description changed, field changed](../../deltas/2026-12-25/5990de195db11012fcfb.json): `29 field(s) changed, wording only`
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

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://www.arcreport.ai/api/ask"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
