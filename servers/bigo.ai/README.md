# bigo.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/bigo.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://bigo.ai/mcp` | 14 | [`cc3eda033a2d`](80e34394bdd0a74e3acf.json) | 2026-12-23 |

## Tools at `https://bigo.ai/mcp`

- `analyze_source`: `Parse a restricted JavaScript scalar and canonical for-loop snippet into a symbolic workload and calculate conditional time upper bounds. S…`
- `analyze_workload`: `Calculate conditional asymptotic upper bounds from restricted JSON workloads, including explicit triangular counts and balanced halving rec…`
- `compare_algorithms`: `Compare two to four distinct algorithms from the same category with complexity, stability, space and assumptions. Does not rank unlike cost…`
- `compare_structures`: `Compare up to four structures, including method-specific complexity and tradeoffs.`
- `design_cache`: `Design an entry-bounded cache with eviction and expiration constraints.`
- `design_top_k`: `Recommend exact top-K architecture from explicit update, delete, rank, identity and memory requirements. Returns unsupported when constrain…`
- `list_algorithms`: `List searching and sorting algorithms with exact complexity assumptions, optional category and name/ID filter.`
- `list_structures`: `List catalog structures, optionally filter by core/composite and name or slug.`
- `lookup_algorithm`: `Get one algorithm's best, average and worst time, auxiliary space, assumptions, use cases and first-party/source links.`
- `lookup_implementation`: `Discover complete first-party runtime-tested data structure implementations. Filter by exact structure slug and/or lowercase language. Retu…`
- `lookup_language_collection`: `Look up documented or modeled operation-level collection complexity for a selected language and library version. Omit filters to discover a…`
- `lookup_structure`: `Get a structure's operation-specific complexity, worst case, assumptions and source links. Optionally select one operation by its anchor.`
- `recommend_algorithm`: `Choose a conventional search or sort algorithm for one explicitly defined workload. Alternatives may require different constraints. Not a g…`
- `recommend_structure`: `Select a conventional structure for a supported workload. Returns architecture, tradeoffs and limitations; not general-purpose synthesis.`

## Changes

- 2026-12-23: [count changed, description changed, schema changed, tool added](../../deltas/2026-12-23/80e34394bdd0a74e3acf.json): `2 tool(s) added; 23 field(s) changed`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://bigo.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
