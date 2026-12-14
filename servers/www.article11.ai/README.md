# www.article11.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/www.article11.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://www.article11.ai/mcp` | 7 | [`c69ab43c6afb`](449ada76675c87ba279e.json) | 2026-12-14 |

## Tools at `https://www.article11.ai/mcp`

- `a11_read_agent_gateway`: `Return handshake, query, and receipt contract metadata.`
- `a11_read_health`: `Return live request-time health metadata.`
- `a11_read_manifest`: `Return the Worker-owned public surface manifest.`
- `a11_read_nodes`: `Return the buyer-safe public node roster.`
- `a11_read_openapi`: `Return the canonical OpenAPI location and version metadata.`
- `a11_read_rules`: `Browse the 47 published Constitution 2.0 articles, read one exact article, or search public keywords. Returns exact text, citations and sou…`
- `a11_read_status`: `Return constitutional identity and public operating surfaces.`

## Changes

- None observed since we started watching.

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://www.article11.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
