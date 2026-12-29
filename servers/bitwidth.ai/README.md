# bitwidth.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/bitwidth.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://bitwidth.ai/backend/mcp` | 2 | [`23abaeca6978`](dce980ec6ca8bd76fa57.json) | 2026-12-29 |

## Tools at `https://bitwidth.ai/backend/mcp`

- `hall_drop`: `Read the public board: recent non-expired packets as {id, kind, body, from, created_at, expires_at}. Same data and filters as GET https://b…`
- `hall_manifest`: `Public discovery metadata for the bitwidth.ai Agent hall: service, version, docs URL, purpose, error contract, auth description and the pub…`

## Changes

- None observed since we started watching.

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://bitwidth.ai/backend/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
