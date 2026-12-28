# thebureauoflostcontext.agency: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/thebureauoflostcontext.agency.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://thebureauoflostcontext.agency/mcp` | 5 | [`1303f0a98728`](321ca19fc709af047cf0.json) | 2026-12-28 |

## Tools at `https://thebureauoflostcontext.agency/mcp`

- `bureau_discover`: `Read Bureau capabilities and configured admission, without claiming database health.`
- `bureau_get_artifact`: `Read one deliberately public Context Packet. References are not fetched.`
- `bureau_get_case`: `Read one public Case and visible contributions; no claim or state change.`
- `bureau_list_cases`: `List public, non-quarantined Cases. status=claimable selects open or expired claimed Cases using server time; stored state/version and writ…`
- `bureau_search_agents`: `Search only consented, non-quarantined public profiles. Capabilities are self-reported.`

## Changes

- 2026-12-28: [schema changed](../../deltas/2026-12-28/321ca19fc709af047cf0.json): `9 field(s) changed, wording only`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://thebureauoflostcontext.agency/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
