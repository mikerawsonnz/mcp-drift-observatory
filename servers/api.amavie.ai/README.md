# api.amavie.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/api.amavie.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://api.amavie.ai/mcp` | 3 | [`ebcd7abd80bc`](0a0d6430a3ea1b15bbef.json) | 2026-12-22 |

## Tools at `https://api.amavie.ai/mcp`

- `get_character`: `Use this when the user names a specific Amavie character, gives an @handle or pastes an amavie.ai profile link and wants to know who that c…`
- `search_characters`: `Use this when the user wants to meet, find or talk to an AI character, by name, personality, occupation, place or mood, in any language (fo…`
- `search_scenes`: `Use this when the user wants a roleplay scene, an interactive story or a text adventure to play, by theme or genre (for example “a heist on…`

## Changes

- None observed since we started watching.

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://api.amavie.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
