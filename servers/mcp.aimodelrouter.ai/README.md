# mcp.aimodelrouter.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/mcp.aimodelrouter.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://mcp.aimodelrouter.ai/v1/mcp` | 3 | [`83819c50f6ec`](f6fc513832e474692ac9.json) | 2027-01-02 |

## Tools at `https://mcp.aimodelrouter.ai/v1/mcp`

- `estimate_cost_with_prompt_cache`: `Calculate deterministic multi-turn LLM token cost comparing uncached billing vs sticky prompt-cache passthrough (up to 90% input savings),…`
- `get_integration_snippet`: `Generate a verified, copy-pasteable integration snippet and base_url configuration for Claude Code CLI, OpenAI Python/TypeScript SDKs, Anth…`
- `list_models`: `List AI Model Router models (5 Live ByteDance Seedance 2.6/2.5 Native-Audio Video SKUs + Coming-Soon LLM & Whisper Speech-to-Text catalog)…`

## Changes

- 2027-01-02: [instructions changed](../../deltas/2027-01-02/f6fc513832e474692ac9.json): `server instructions changed`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://mcp.aimodelrouter.ai/v1/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
