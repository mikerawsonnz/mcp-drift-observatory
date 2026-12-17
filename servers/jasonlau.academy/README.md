# jasonlau.academy: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/jasonlau.academy.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://jasonlau.academy/mcp` | 6 | [`747024b74760`](15337cee6b084a9a8e15.json) | 2026-12-17 |

## Tools at `https://jasonlau.academy/mcp`

- `fetch`: `Returns the full text of one search result from jasonlau.academy, with its title, URL and metadata. Pass an id exactly as search returned i…`
- `get_ai_tool_age_limits`: `Minimum ages, rules for under 18s and Hong Kong availability for 12 AI tools (ChatGPT, Claude, Gemini, Copilot, Replit, Cursor and more), f…`
- `get_class_info`: `Facts about Jason Lau's vibe coding (AI app building) classes for teens in Hong Kong: who they are for, what teens build, the tools used, t…`
- `list_guides`: `Lists Jason Lau's guides and writing for parents of teens learning to build with AI, with URLs and one line summaries, in English and Tradi…`
- `search`: `Searches jasonlau.academy (class information, the AI tool age limits guide, site facts, and guides and writing for parents, in English and…`
- `send_enquiry`: `Passes a class enquiry to Jason Lau by email, the same way as the enquiry form on jasonlau.academy. Use only when a parent (or a student ag…`

## Changes

- 2026-12-17: [description changed, instructions changed, schema changed](../../deltas/2026-12-17/15337cee6b084a9a8e15.json): `server instructions changed; 5 field(s) changed`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://jasonlau.academy/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
