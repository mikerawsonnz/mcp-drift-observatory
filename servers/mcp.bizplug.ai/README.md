# mcp.bizplug.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/mcp.bizplug.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://mcp.bizplug.ai/plugin/consulting/rethink-labs` | 8 | [`13376819034a`](ff5e5c4ed171481cae91.json) | 2027-01-02 |

## Tools at `https://mcp.bizplug.ai/plugin/consulting/rethink-labs`

- `activity_step`: `Run one tool of one of Rethink Labs's activities, for this chat. readiness-check/get_check_questions: Return the questions of the business'…`
- `find_call_slots`: `List the discovery calls this firm offers and its open times on a day, from its published hours. Creates nothing.`
- `get_business_info`: `Answer one specific question about this consulting & professional services business using only its published profile: practice areas, proce…`
- `get_call_status`: `Look up a discovery call request sent with this plugin, by the reference it returned when it was sent (BP- and six letters or digits, e.g.…`
- `get_contact`: `Return the business's published contact details and opening hours for anything the other tools cannot do.`
- `open_activity`: `Show one of Rethink Labs's activities in the card: readiness-check (AI readiness check: Eight questions, a score out of 100 and where to st…`
- `request_discovery_call`: `Send a discovery call request at an open time to the firm. The firm confirms the call.`
- `show_menu`: `Show the overview of this business: a menu of everything the customer can see and do here, each with a short title, a one-line description…`

## Changes

- 2027-01-02: [field changed](../../deltas/2027-01-02/ff5e5c4ed171481cae91.json): `10 field(s) changed`
- 2026-12-31: [field changed](../../deltas/2026-12-31/ff5e5c4ed171481cae91.json): `10 field(s) changed`
- 2026-12-30: [description changed, field changed, instructions changed, schema changed](../../deltas/2026-12-30/ff5e5c4ed171481cae91.json): `server instructions changed; 15 field(s) changed; signals: length_more_than_doubled`
- 2026-12-29: [field changed](../../deltas/2026-12-29/ff5e5c4ed171481cae91.json): `10 field(s) changed`
- 2026-12-28: [count changed, field changed, instructions changed, tool added](../../deltas/2026-12-28/ff5e5c4ed171481cae91.json): `2 tool(s) added; server instructions changed; 8 field(s) changed`
- 2026-12-26: [field changed](../../deltas/2026-12-26/ff5e5c4ed171481cae91.json): `8 field(s) changed`
- 2026-12-25: [field changed](../../deltas/2026-12-25/ff5e5c4ed171481cae91.json): `8 field(s) changed`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://mcp.bizplug.ai/plugin/consulting/rethink-labs"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
