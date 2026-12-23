# api.amavie.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/api.amavie.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://api.amavie.ai/mcp` | 4 | [`b1c67ea5881c`](0a0d6430a3ea1b15bbef.json) | 2026-12-23 |

## Tools at `https://api.amavie.ai/mcp`

- `chat_with_character`: `Sends the user’s message to an Amavie character and returns the character’s own reply, written by Amavie. Use this when the user wants to t…`
- `get_character`: `Shows one Amavie character by @handle or amavie.ai profile link: who they are, where they live, and links to their profile, a chat and a ro…`
- `search_characters`: `Finds Amavie’s own AI characters by name, personality, occupation, place or mood, in any language (for example “a detective in Tokyo”, “a c…`
- `search_scenes`: `Finds ready-made roleplay scenes on Amavie by theme or genre (for example “a heist on a moon base”, “a mystery in a haunted lighthouse” or…`

## Changes

- 2026-12-23: [count changed, description changed, instructions changed, schema changed, tool added](../../deltas/2026-12-23/0a0d6430a3ea1b15bbef.json): `1 tool(s) added; server instructions changed; 9 field(s) changed`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://api.amavie.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
