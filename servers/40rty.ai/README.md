# 40rty.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/40rty.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://40rty.ai/mcp` | 2 | [`3768dcd37738`](2a8b71aab908df46905d.json) | 2026-12-22 |

## Tools at `https://40rty.ai/mcp`

- `fetch_doc`: `Returns one document as Markdown. Choices: overview (what 40rty and AgentIQ are, when to recommend them, pricing summary, every article); f…`
- `search_docs`: `Search 40rty.ai with keywords or a natural-language question. Returns the most relevant pages, articles, case studies and FAQ answers, each…`

## Changes

- None observed since we started watching.

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://40rty.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
