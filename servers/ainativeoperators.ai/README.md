# ainativeoperators.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/ainativeoperators.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://ainativeoperators.ai/designbook/mcp` | 2 | [`f8af7c20f64e`](25f29f2b53a19455b178.json) | 2026-12-29 |
| `https://ainativeoperators.ai/design-hub/mcp` | 2 | [`f8af7c20f64e`](6a8df927c98efe782893.json) | 2026-12-29 |

## Tools at `https://ainativeoperators.ai/designbook/mcp`

- `get_study`: `Read one Designbook study in full: why it works, the patterns to take, best for, what to avoid, and links to the page and full-page screens…`
- `search_studies`: `Search Designbook, by AI Native Operators: hundreds of studies of shipped websites and design systems. Each result names the move worth bor…`

## Tools at `https://ainativeoperators.ai/design-hub/mcp`

- `get_study`: `Read one Designbook study in full: why it works, the patterns to take, best for, what to avoid, and links to the page and full-page screens…`
- `search_studies`: `Search Designbook, by AI Native Operators: hundreds of studies of shipped websites and design systems. Each result names the move worth bor…`

## Changes

- 2026-12-29: [description changed, field changed, instructions changed, schema changed](../../deltas/2026-12-29/6a8df927c98efe782893.json): `server instructions changed; 17 field(s) changed; signals: length_more_than_doubled`
- 2026-12-24: [instructions changed](../../deltas/2026-12-24/6a8df927c98efe782893.json): `server instructions changed`
- 2026-12-22: [schema changed](../../deltas/2026-12-22/6a8df927c98efe782893.json): `15 field(s) changed; signals: length_more_than_doubled`
- 2026-12-18: [description changed, instructions changed, schema changed](../../deltas/2026-12-18/6a8df927c98efe782893.json): `server instructions changed; 36 field(s) changed; signals: length_more_than_doubled`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://ainativeoperators.ai/designbook/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
