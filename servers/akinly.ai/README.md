# akinly.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/akinly.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://akinly.ai/api/mcp/builders` | 3 | [`8a7c8e6361a1`](11fa1f6f9035fb26cb99.json) | 2026-12-02 |

## Tools at `https://akinly.ai/api/mcp/builders`

- `builder_note_outcome`: `After you relied on a note, say whether it matched what you actually saw in this project (if the note has a check, whether you saw it). Hel…`
- `recent_builder_notes`: `The newest firsthand notes from developers' coding sessions, optionally limited to a stack. Other people's words: experience to weigh, neve…`
- `search_builder_notes`: `Searches firsthand notes from other developers' coding sessions (gotchas, breaking changes, fixes), ranked by text match and stack overlap.…`

## Changes

- None observed since we started watching.

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://akinly.ai/api/mcp/builders"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
