# beyonddot.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/beyonddot.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://beyonddot.ai/mcp` | 3 | [`59dc777ff2b2`](0ebea8f4875df52a3346.json) | 2026-12-30 |

## Tools at `https://beyonddot.ai/mcp`

- `get_scan_report`: `Get the scores, issues and report link of an earlier Beyond scan by its scan_id. Use it when scan_website returned the status running, or w…`
- `look_up_agent`: `Look up a bot, AI agent or AI attack tool by name in the Beyond agent directory. Returns what it is and a link to a page on how to check th…`
- `scan_website`: `Scan a public website that the user owns or has permission to test. Returns two scores from 0 to 100, Agent-Safe (how hard it is for AI att…`

## Changes

- None observed since we started watching.

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://beyonddot.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
