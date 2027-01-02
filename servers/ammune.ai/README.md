# ammune.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/ammune.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://ammune.ai/mcp` | 4 | [`79b5549e2f40`](6ac3b64dcc96ab8a6fe0.json) | 2027-01-02 |

## Tools at `https://ammune.ai/mcp`

- `get_company_profile`: `Read Ammune.AI's public company positioning, product summary and official web links.`
- `get_deployment_options`: `Read the supported deployment environments, monitoring and enforcement modes, and data control model.`
- `get_frequently_asked_questions`: `Read answers to common technical and product questions, with official source links.`
- `list_product_capabilities`: `List the public API security, DAST, runtime protection and AI governance capabilities with source links.`

## Changes

- 2027-01-02: [instructions changed](../../deltas/2027-01-02/6ac3b64dcc96ab8a6fe0.json): `server instructions changed`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://ammune.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
