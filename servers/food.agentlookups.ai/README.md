# food.agentlookups.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/food.agentlookups.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://food.agentlookups.ai/mcp` | 6 | [`12a49b361990`](72c9802eb6cf77d035cc.json) | 2026-12-15 |

## Tools at `https://food.agentlookups.ai/mcp`

- `additive_status`: `Returns where an additive is allowed, restricted, banned or requires a warning (US FDA, EU, and US states such as California, West Virginia…`
- `check_product`: `Looks up one US packaged food by barcode (UPC/EAN/GTIN), id, or name, and returns what is known about it: lab results by chemical (with kin…`
- `chemical_sources`: `For one contaminant (lead, cadmium, mercury, arsenic-total, arsenic-inorganic, perchlorate, a phthalate such as dehp or dbp, a substitute s…`
- `compare_products`: `Lines up two to five products (by id) chemical by chemical, using each product's own lab results where they exist and FDA's typical level f…`
- `food_category`: `For a kind of food (a category slug such as milk, rice, baby-infant-foods-beverages, cereal, water), returns FDA's typical levels of metals…`
- `interpret_test_result`: `Places a person's urine or blood test result among CDC NHANES population percentiles (newest survey cycle loaded), for everyone or one age…`

## Changes

- 2026-12-15: [description changed](../../deltas/2026-12-15/72c9802eb6cf77d035cc.json): `1 field(s) changed, wording only`
- 2026-12-08: [description changed, instructions changed](../../deltas/2026-12-08/72c9802eb6cf77d035cc.json): `server instructions changed; 1 field(s) changed`
- 2026-10-13: [description changed](../../deltas/2026-10-13/72c9802eb6cf77d035cc.json): `1 field(s) changed`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://food.agentlookups.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
