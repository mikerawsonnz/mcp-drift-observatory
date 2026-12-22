# audit.40rty.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/audit.40rty.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://audit.40rty.ai/mcp` | 3 | [`696e1d573712`](597b456305862910b969.json) | 2026-12-22 |

## Tools at `https://audit.40rty.ai/mcp`

- `audit_store`: `Scores how ready an online store is to be found, recommended and bought from by AI shopping agents. Asks 10 shopping questions on 7 AI assi…`
- `get_report`: `Looks up the last stored AgentIQ audit report for a store, whatever its age, and returns its score, grade and ranked fixes. Never starts a…`
- `preview_listing`: `Takes one real product from the store and returns it rewritten as an Agentic Product Listing for a shopping prompt from its audit: before a…`

## Changes

- None observed since we started watching.

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://audit.40rty.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
