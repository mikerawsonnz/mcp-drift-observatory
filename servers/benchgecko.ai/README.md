# benchgecko.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/benchgecko.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://benchgecko.ai/api/mcp` | 9 | [`9af687a658c5`](56f5b171802c0f6cbf4c.json) | 2026-12-30 |

## Tools at `https://benchgecko.ai/api/mcp`

- `cheapest_provider`: `Every provider serving one model, cheapest input price per 1M tokens first, with output price, quantization, 1 day uptime and the date each…`
- `compare_models`: `Two models side by side: BenchGecko score, list price, cheapest provider, context window, the benchmark scores both have and Gecko Tests gr…`
- `fetch`: `The full record for one id returned by search (model:{slug}, gecko-test:{slug} or scorecard), as a document with its text, URL and source.…`
- `get_gecko_test`: `Results of one of BenchGecko's own tests (own measurements, CC BY 4.0): who-are-you (Does the model know which lab made it?) world-map (How…`
- `get_model`: `Everything BenchGecko has on one AI model: BenchGecko score and rank, list price, price at every provider, benchmark scores with their orig…`
- `get_scorecard`: `The Gecko Scorecard: models ranked by Gecko Score across BenchGecko's own profile tests, with a letter grade per test. It measures behavior…`
- `latest_findings`: `The newest notable results BenchGecko published, newest first: what its own tests found and large price changes, each with its date, a one…`
- `search`: `Search for clients built on search and fetch (ChatGPT connectors, deep research): finds models and Gecko Tests and returns ids to pass to f…`
- `search_models`: `Find AI models in the BenchGecko catalog by name, slug or lab. Use it first to turn a name into the slug that get_model, cheapest_provider…`

## Changes

- 2026-12-30: [description changed, schema changed](../../deltas/2026-12-30/56f5b171802c0f6cbf4c.json): `13 field(s) changed, wording only; signals: length_more_than_doubled`
- 2026-12-29: [description changed, instructions changed, schema changed](../../deltas/2026-12-29/56f5b171802c0f6cbf4c.json): `server instructions changed; 5 field(s) changed`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://benchgecko.ai/api/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
