# api.botdirectory.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/api.botdirectory.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://api.botdirectory.ai/mcp` | 7 | [`c041565f993d`](915537df083b568ac87b.json) | 2026-12-12 |

## Tools at `https://api.botdirectory.ai/mcp`

- `get_bot`: `Get full details for a single bot listing on botdirectory.ai by its slug, including the full prompt (or description for share-only listings…`
- `get_bot_reviews`: `Read public community feedback and reviews for a specific bot listing on botdirectory.ai.`
- `get_updates`: `Fetch newly added bots from botdirectory.ai for recurring discovery or append-safe cursor synchronization. Start with cursor="start" to syn…`
- `list_categories`: `List all bot categories and top integrations with listing counts from botdirectory.ai so you know valid filter values before searching.`
- `search_bots`: `Search and filter ready-to-use AI agent prompts on botdirectory.ai by keyword, category, or integration. Returns matching bot summaries and…`
- `submit_bot`: `Submit a new bot prompt to botdirectory.ai. Validates the contribution contract and opens a public GitHub pull request. Requires an API key…`
- `submit_bot_review`: `Submit feedback or a review on an existing bot listing on botdirectory.ai. Requires an API key (Authorization: Bearer <token> or X-API-Key).`

## Changes

- None observed since we started watching.

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://api.botdirectory.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
