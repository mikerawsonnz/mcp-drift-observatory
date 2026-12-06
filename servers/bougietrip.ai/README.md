# bougietrip.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/bougietrip.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://bougietrip.ai/api/mcp` | 4 | [`78212714a080`](00d9a4c87055d705d335.json) | 2026-12-06 |

## Tools at `https://bougietrip.ai/api/mcp`

- `check_perks`: `Lists published offers that mention possible perks, such as upgrades or credits. Perks are not guaranteed.`
- `get_deal`: `Returns the published details for one public offer ID: available public conditions, dates, deadline, price basis, and links.`
- `request_this_price`: `Returns the official quote form URL for a published offer, or the general form if no active offer is selected. Does not submit a request, b…`
- `search_deals`: `Searches published Bougietrip travel offers by destination, month, trip type, or maximum published price. Returns IDs, dates, offer links a…`

## Changes

- None observed since we started watching.

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://bougietrip.ai/api/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
