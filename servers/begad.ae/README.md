# begad.ae: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/begad.ae.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://begad.ae/api/agent/mcp` | 11 | [`e011d72ebdab`](b051366d4714f1033609.json) | 2026-11-30 |

## Tools at `https://begad.ae/api/agent/mcp`

- `compare_products`: `Side-by-side details for 2 to 5 products, and which in-stock one is cheapest.`
- `create_cart`: `Check products and quantities and return a cart link. When the person opens it the items go into their own Begad cart and they check out th…`
- `get_delivery_options`: `Delivery fee, free-delivery threshold, delivery time and payment methods for a set of products to an emirate. Tells you when a seller does…`
- `get_product`: `Full details of one product: description, all photos, options (size, colour), stock, seller, delivery, returns, warranty and recent reviews.`
- `get_store`: `One seller store (description, verified brand, popular products), or the list of stores when store is left out.`
- `get_store_policies`: `How delivery, payment, returns and the lowest-price promise work at Begad, with links to the full policies.`
- `list_brands`: `Brands with products in stock, most products first, optionally filtered by name.`
- `list_categories`: `Begad's departments, or the subcategories of one, with slugs and product counts. Use the slug as search_products.category.`
- `list_deals`: `Deal campaigns running now with their end time, and the biggest discounts in stock.`
- `search_products`: `Search Begad's catalogue with the store's own search (English or Arabic, synonyms, spelling fixes). Returns products with price in AED (VAT…`
- `track_shipment`: `Delivery status and history of a Begad shipment number (SHP-...).`

## Changes

- None observed since we started watching.

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://begad.ae/api/agent/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
