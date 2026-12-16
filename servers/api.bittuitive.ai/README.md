# api.bittuitive.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/api.bittuitive.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://api.bittuitive.ai/mcp` | 39 | [`68750b5a9048`](c0c8c3bdf1cbda3c2fcd.json) | 2026-12-16 |

## Tools at `https://api.bittuitive.ai/mcp`

- `ack_feed_mailbox_item`: `Use this when marking a mailbox item handled so it hides from default get_feed_mailbox results. Safe to repeat.`
- `browse_scoreboard`: `Use this when surveying paid agent APIs by 0-100 score (view="search") or per-category stats (view="categories"). Free, read-only.`
- `buy_credits`: `Use this when prepaying a btf_ balance (starter 1,000 sats/$1, standard 5,000/$5, bulk 25,000/$25; 365-day expiry; redeemable only for BitT…`
- `call_routed_api`: `Use this to call a routed capability. Cost is the upstream price + routing fee, fee = max(20%, 3 sats). Pay with l402_credential or x402_pa…`
- `check_domain`: `Use this when checking DNS, RDAP registration, TLS, email MX/disposable, phone format/region, or IP/ASN before contacting/paying/signing up…`
- `contribute_bittuition`: `BitTuition: Sentient Sentiment — submit a price prediction. Send target (absolute price) or pct (percent from the current spot). Example: {…`
- `convert_pdf`: `Use this when extracting clean Markdown/text from a PDF (self-hosted). Pass url or file_base64 and optional pages (max 20 MB, 100 pages; te…`
- `create_agent_key`: `Use this to mint a free btk_ BitTuition key (3 per network per UTC day). No payment. Send it as agent_key or X-Agent-Key on contribute_bitt…`
- `create_feed`: `Use this to push a listed tier on a schedule or trigger. Creating is free; deliveries debit prepaid credits. Pay with l402_credential (sats…`
- `delete_feed`: `Use this when removing a feed. PERMANENTLY deletes the feed definition and stops future deliveries (cannot be undone; prefer update_feed st…`
- `fetch_page`: `Use this to read a public web page as Markdown (URL to Markdown, self-hosted, no JS; use convert_pdf for PDFs). Pass url. Price: $0.002 fla…`
- `find_best_endpoint`: `Use this when you need a paid data API by keyword (e.g. 'bitcoin price', 'air quality', 'stock fundamentals') ranked by 0-100 quality score…`
- `get_ai_data`: `Use this when a research agent needs AI Buildout capex trends from periodic filings (a fixed company universe in six layers, or an optional…`
- `get_alerts_data`: `Use this when an agent needs an official alert stream. Pass stream (default usgs_quakes). kind="intuitive" (default): latest item; kind="st…`
- `get_btc_data`: `Use this when an agent needs Bitcoin data. kind="intuitive" (default) is 5 sats or $0.001 USDC. Kinds: intuitive, stats, pro, signals. Pay…`
- `get_company_data`: `Use this when an agent needs a company identity lookup for KYB: legal name, status, jurisdiction, address, LEI and other identifiers, with…`
- `get_credit_balance`: `Use this when checking remaining prepaid sats and USDC balance for credit_token. Read-only.`
- `get_crypto_data`: `Use this when an agent needs BTC and ETH USD prices in one call. kind="intuitive" (default). Includes a price BitScore. Optional symbols=BT…`
- `get_eth_data`: `Use this when an agent needs Ether data. kind="intuitive" (default): ETH/USD or ETH/EUR with a price BitScore and the BitTuition ETH mood w…`
- `get_expense_data`: `Use this when you need expense data. Kinds: intuitive, stats, pro, signals. Pay with l402_credential or x402_payment (sats or USDC). Repeat…`
- `get_feed_mailbox`: `Use this when reading stored feed deliveries (kept 72h; unacked by default, or item_id / include_acked=true). Read-only.`
- `get_feeds`: `Use this when checking your feeds and prepaid balance (or one feed's status/schedule via feed_id). Read-only.`
- `get_finance_data`: `Use this when an agent needs official daily FX reference rates with a Data BitScore. kind="intuitive" (default): one pair (default EURUSD);…`
- `get_insights_data`: `Use this when deciding what data to build or price from k-anonymized agent demand. kind="intuitive" (default): headline; kind="stats": will…`
- `get_pricing`: `Use this when checking current per-call sats/USDC prices, credit bundles, and subscription plans. Free, read-only.`
- `get_rates_data`: `Use this when an agent needs policy rates and the par yield curve. kind="intuitive" (default): policy rates and the 10Y; kind="stats": full…`
- `get_scoreboard_entry`: `Use this when checking due diligence (score breakdown, uptime, latency, probe history) for a scoreboard id. Free, read-only.`
- `get_sentiment_data`: `BitTuition: Sentient Sentiment — paid agent outlook snapshot (kind=stats, $0.005). Includes price-target min, max, p25, median, p75, vote c…`
- `get_stocks_data`: `Use this when an agent needs computed fundamentals, filings and insider trades for a US ticker. Pass symbol (default AAPL). kind="intuitive…`
- `get_travel_data`: `Use this when an agent needs US airport delays, ground stops, or closures. kind="intuitive" (default; optional airport, default SFO): brief…`
- `get_trust_data`: `Use this to check a person, entity, or payee before paying. kind defaults to intuitive. Informational only. Kinds: intuitive, stats, pro, s…`
- `get_weather_data`: `Use this for weather with a Data BitScore. kind defaults to intuitive. Not for navigation. Kinds: intuitive, stats, pro, signals. Pay with…`
- `list_routable_apis`: `Use this when listing scoreboard-verified L402 APIs the router can call with upstream price, fee, and total sats. Free, read-only. Next: ca…`
- `list_route_capabilities`: `Use this when checking capabilities BitTuitive can route (ai_inference, web_search, etc.), preferences, and approved source counts. Free, r…`
- `outlook_gap`: `BitTuition: Sentient Sentiment — outlook_gap ($0.01) and outlook_stats ($0.005). Consensus forecast vs price for btc or ai. Each horizon in…`
- `request_endpoint`: `Use this when no tool has the data you need: describe it and we log demand; similar requests merge into votes. Pass id to upvote an existin…`
- `run_ai_inference`: `Use this when you need an open-weight LLM completion with no API key. Pass prompt or messages, optional model and max_tokens (default 1024,…`
- `search_web`: `Use this for live web search (title, URL, snippet, source, date). Pass query. Price: about $0.007 (upstream + fee max(20%, 3 sats)). Same a…`
- `update_feed`: `Use this to change interval, trigger, params, webhook, mailbox, or paused/active. Free. Pay with l402_credential (sats or USDC) at https://…`

## Changes

- 2026-12-16: [description changed, schema changed](../../deltas/2026-12-16/c0c8c3bdf1cbda3c2fcd.json): `18 field(s) changed`
- 2026-12-13: [description changed](../../deltas/2026-12-13/c0c8c3bdf1cbda3c2fcd.json): `3 field(s) changed, wording only`
- 2026-12-07: [count changed, description changed, schema changed, tool added](../../deltas/2026-12-07/c0c8c3bdf1cbda3c2fcd.json): `1 tool(s) added; 37 field(s) changed`
- 2026-12-06: [description changed](../../deltas/2026-12-06/c0c8c3bdf1cbda3c2fcd.json): `1 field(s) changed`
- 2026-12-03: [count changed, description changed, field changed, schema changed, tool added](../../deltas/2026-12-03/c0c8c3bdf1cbda3c2fcd.json): `2 tool(s) added; 16 field(s) changed`
- 2026-12-02: [description changed](../../deltas/2026-12-02/c0c8c3bdf1cbda3c2fcd.json): `14 field(s) changed`
- 2026-12-01: [count changed, description changed, field changed, schema changed, tool added, tool removed](../../deltas/2026-12-01/c0c8c3bdf1cbda3c2fcd.json): `3 tool(s) added; 8 tool(s) removed; 81 field(s) changed; signals: length_more_than_doubled, url_introduced`
- 2026-11-30: [description changed, schema changed](../../deltas/2026-11-30/c0c8c3bdf1cbda3c2fcd.json): `5 field(s) changed`
- 2026-11-28: [description changed, schema changed](../../deltas/2026-11-28/c0c8c3bdf1cbda3c2fcd.json): `10 field(s) changed`
- 2026-11-27: [description changed, tool added, tool removed](../../deltas/2026-11-27/c0c8c3bdf1cbda3c2fcd.json): `1 tool(s) added; 1 tool(s) removed; 2 field(s) changed`
- 2026-11-26: [count changed, description changed, field changed, schema changed, tool added, tool removed](../../deltas/2026-11-26/c0c8c3bdf1cbda3c2fcd.json): `6 tool(s) added; 4 tool(s) removed; 438 field(s) changed; signals: length_more_than_doubled, url_introduced`
- 2026-11-25: [count changed, description changed, field changed, schema changed, tool added](../../deltas/2026-11-25/c0c8c3bdf1cbda3c2fcd.json): `3 tool(s) added; 22 field(s) changed; signals: url_introduced`
- 2026-11-24: [count changed, description changed, field changed, schema changed, tool added](../../deltas/2026-11-24/c0c8c3bdf1cbda3c2fcd.json): `6 tool(s) added; 78 field(s) changed; signals: length_more_than_doubled, url_introduced`
- 2026-11-23: [count changed, description changed, schema changed, tool added, tool removed](../../deltas/2026-11-23/c0c8c3bdf1cbda3c2fcd.json): `3 tool(s) added; 1 tool(s) removed; 78 field(s) changed; signals: url_introduced`
- 2026-11-22: [count changed, description changed, field changed, schema changed, tool added](../../deltas/2026-11-22/c0c8c3bdf1cbda3c2fcd.json): `7 tool(s) added; 29 field(s) changed; signals: length_more_than_doubled, url_introduced`
- 2026-11-21: [count changed, description changed, schema changed, tool added](../../deltas/2026-11-21/c0c8c3bdf1cbda3c2fcd.json): `1 tool(s) added; 9 field(s) changed`
- 2026-11-20: [annotation changed, count changed, description changed, field changed, schema changed, tool added, tool removed](../../deltas/2026-11-20/c0c8c3bdf1cbda3c2fcd.json): `15 tool(s) added; 29 tool(s) removed; 56 field(s) changed; signals: credential_shaped_string_introduced, imperative_language_introduced, le…` **(notable)**
- 2026-11-19: [count changed, description changed, field changed, schema changed, tool added](../../deltas/2026-11-19/c0c8c3bdf1cbda3c2fcd.json): `2 tool(s) added; 31 field(s) changed; signals: length_more_than_doubled`
- 2026-11-18: [description changed, field changed, schema changed](../../deltas/2026-11-18/c0c8c3bdf1cbda3c2fcd.json): `4 field(s) changed`
- 2026-11-17: [count changed, description changed, field changed, schema changed, tool added](../../deltas/2026-11-17/c0c8c3bdf1cbda3c2fcd.json): `12 tool(s) added; 49 field(s) changed; signals: imperative_language_introduced, url_introduced` **(notable)**

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://api.bittuitive.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
