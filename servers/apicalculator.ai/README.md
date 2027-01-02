# apicalculator.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/apicalculator.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://apicalculator.ai/mcp` | 10 | [`42c03203d0fb`](caab712e9278474c56d7.json) | 2027-01-02 |

## Tools at `https://apicalculator.ai/mcp`

- `ask`: `Ask a price question in plain words, in any language, and get a short answer written from our own data, with seller, date and source link f…`
- `cheapest`: `The lowest published price for a product, and the cheapest verified price when a verified seller holds it (or, if product is omitted, the c…`
- `compare`: `Every seller's published price for one product, grouped by size or tier, lowest first, each with source URL and date read.`
- `deals`: `Sales running now at sellers we read (public, from the seller's own page). Sales are kept apart from the regular-price rankings; each has a…`
- `estimate_monthly_cost`: `Monthly cost of a use at every seller of one product. Video: clips and seconds per clip. LLM: millions of input and output tokens. Image an…`
- `list_categories`: `List every API category on apicalculator.ai with the number of products and sellers, the unit prices are quoted in, and its 10 cheapest pro…`
- `new_models`: `New and upcoming AI models: released in the last 60 days and announced as coming soon. Dates are the maker's own words only (otherwise 'ann…`
- `price_changes`: `Recent price changes we recorded (new price read twice, source linked). Optionally one category.`
- `search_products`: `Find products by model or maker name (for example 'flux', 'claude haiku', 'whisper'), in one category or all. Returns id, name, maker, cate…`
- `studios`: `Subscription plans of AI studios (video, image, voice, music, avatar apps): monthly price, credits, what one clip/image/minute costs on eac…`

## Changes

- None observed since we started watching.

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://apicalculator.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
