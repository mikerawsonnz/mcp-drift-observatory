# api.arknode.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/api.arknode.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://api.arknode.ai/mcp` | 4 | [`851f7ae6ac40`](710a36e5fa2837949fa3.json) | 2026-12-08 |

## Tools at `https://api.arknode.ai/mcp`

- `get_account`: `Check the Ark wallet balance, today's spend and daily cap for the API key in use. Free.`
- `list_services`: `List every Ark Node AI service with its price in sats. Free, no key needed.`
- `run_service`: `Run one Ark Node AI service and return the result. PAID: charged in sats from the user's Ark wallet (see list_services for prices), refunde…`
- `translate`: `Translate text into an African or world language (Kiswahili 'sw', Amharic 'am', Hausa 'ha', Yoruba 'yo', Zulu 'zu', Somali 'so', French 'fr…`

## Changes

- None observed since we started watching.

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://api.arknode.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
