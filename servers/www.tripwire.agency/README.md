# www.tripwire.agency: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/www.tripwire.agency.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://www.tripwire.agency/mcp` | 2 | [`c607122cc58d`](7e456590e1e35fd6c5a4.json) | 2026-12-30 |

## Tools at `https://www.tripwire.agency/mcp`

- `calculate_retainer_margin`: `Calculate one client’s monthly retainer margin from AI usage or bills, labor hours, and other costs. Uses the same math as the Tripwire web…`
- `list_calculator_default_rates`: `List the default model rates, checked-on date, and source notes used by the Tripwire retainer margin calculator. These are published list p…`

## Changes

- None observed since we started watching.

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://www.tripwire.agency/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
