# agenticcart.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/agenticcart.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://agenticcart.ai/mcp` | 25 | [`15c3e8280405`](d13e47321fee0fdc800c.json) | 2026-12-12 |

## Tools at `https://agenticcart.ai/mcp`

- `check_acp_feed`: `Grade a product feed against the Agentic Commerce Protocol (ACP) / OpenAI product feed specification, which governs whether a catalog can b…`
- `check_llms_txt`: `Fetch a website's /llms.txt and check it against the llmstxt.org format: the H1 title, the summary block, the link sections, whether the li…`
- `check_merchant_feed`: `Validate a product feed against the Google Merchant Center product specification. Takes the feed URL (XML or JSON) and returns a 0-100 scor…`
- `check_product`: `Audit a single product page for how well AI shopping assistants can read and recommend it. Takes the product page URL and returns a 0-100 s…`
- `check_store_readiness`: `Audit any public online store for AI and agent readiness. Takes the store homepage URL and returns a 0-100 score with concrete findings: wh…`
- `edit_ai_seo_product`: `Correct what AI SEO found for one product before it goes into feeds, the assistants or the shop: set or remove attributes (by key, e.g. col…`
- `get_account`: `The signed-in merchant's AgenticCart plan, trial, and usage against the plan limits (stores, AI storefronts, products, chat interactions th…`
- `get_ai_apps`: `The store's own app for ChatGPT and connector for Claude (its MCP server on the store's own web address): the address and whether it is liv…`
- `get_ai_seo_product`: `One product's AI SEO: what shows now in search, feeds and the assistants (category, each attribute and the short description, each marked a…`
- `get_ai_seo_status`: `AI SEO of a store: whether it is on and in which mode, how many products are optimized, in progress, failed or changed in the shop since, h…`
- `get_catalog_status`: `Health of a store's catalog in AgenticCart: active products, products in the AI index, products over the plan limit, when the catalog last…`
- `get_insights`: `What AI assistants did for the store over the last days: visits, carts, checkouts, orders and revenue per source (ChatGPT, Claude, Gemini,…`
- `get_merchant_center_status`: `For a store connected to Google Merchant Center through AgenticCart: the connected account, whether AgenticCart's data source is in it, and…`
- `get_product`: `One product as the shop sends it to AgenticCart: title, brand, category, description, attributes, prices, availability, every variant with…`
- `list_ai_seo_products`: `A store's products by AI SEO state, 25 per page: optimized, not reviewed yet, changed in the shop since, edited by the merchant, set back t…`
- `list_stores`: `Every store in the merchant's AgenticCart account with its store_id, web address, platform (WooCommerce, Shopify, feed, shop address), acti…`
- `mark_ai_seo_reviewed`: `Mark products as reviewed after the merchant checked their AI SEO values (up to 200, one store). They leave the "not reviewed" list; nothin…`
- `report_problem`: `Send AgenticCart a report when one of its tools failed, returned something that looks wrong, or the user is missing a feature. Works withou…`
- `reset_ai_seo_product`: `Go back for one product: to = "shop_data" shows only the shop's own data (AI values and edits stop showing, nothing is deleted), "ai_result…`
- `run_ai_seo`: `Start AI SEO for chosen products (up to 100 at once, from one store), e.g. new products in manual mode or products the shop changed since.…`
- `search_google_categories`: `Find Google product categories (the taxonomy AI SEO and the feeds use) by words in any language, e.g. "running shoes" or "Kaffeemaschine".…`
- `search_store_products`: `Search and filter a store's products as AgenticCart has them: by words in the title or brand, SKU or GTIN, by availability or by AI index s…`
- `set_ai_seo`: `Turn AI SEO on or off for a store, and choose the mode: "all" optimizes every product and new ones automatically (uses the month's AI budge…`
- `undo_ai_seo_write_back`: `Remove AI SEO values AgenticCart wrote into the WooCommerce or Shopify store, and drop the ones still waiting. A value the merchant changed…`
- `write_back_ai_seo`: `Write AI SEO results into the merchant's WooCommerce or Shopify store. WooCommerce groups: attributes, brand, seo_description (needs Yoast…`

## Changes

- 2026-12-12: [count changed, field changed, instructions changed, tool added](../../deltas/2026-12-12/d13e47321fee0fdc800c.json): `20 tool(s) added; server instructions changed; 5 field(s) changed; signals: length_more_than_doubled`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://agenticcart.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
