# almutun.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/almutun.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://almutun.ai/mcp` | 2 | [`02b0a469ec57`](eb9b0ebb9c2ce4ed5845.json) | 2026-12-23 |

## Tools at `https://almutun.ai/mcp`

- `fetch`: `Read one page of the Almutun library as Markdown. Give the address from a search result or from a link in another page, or build one: /qura…`
- `search`: `Search the Almutun library of classical Islamic texts. Ask in Arabic for the fullest results (a question in English or another language sti…`

## Changes

- 2026-12-23: [instructions changed](../../deltas/2026-12-23/eb9b0ebb9c2ce4ed5845.json): `server instructions changed`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://almutun.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
