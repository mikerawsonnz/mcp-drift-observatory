# mcp.boostsale.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/mcp.boostsale.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://mcp.boostsale.ai/free` | 2 | [`91a5d2421a2e`](c1c5a3766feefcf9d938.json) | 2027-01-02 |

## Tools at `https://mcp.boostsale.ai/free`

- `check_cold_email`: `Checks the text of a cold (first-contact) business email against the rules that get replies and avoid spam filters: length, subject line, l…`
- `check_email_health`: `Checks whether email sent from a domain is set up to reach inboxes: its SPF, DKIM and DMARC records, its mail servers (MX) and whether it i…`

## Changes

- 2027-01-02: [instructions changed](../../deltas/2027-01-02/c1c5a3766feefcf9d938.json): `server instructions changed`
- 2027-01-01: [instructions changed](../../deltas/2027-01-01/c1c5a3766feefcf9d938.json): `server instructions changed`
- 2026-12-24: [field changed, schema changed](../../deltas/2026-12-24/c1c5a3766feefcf9d938.json): `4 field(s) changed; signals: url_introduced`
- 2026-12-12: [instructions changed](../../deltas/2026-12-12/c1c5a3766feefcf9d938.json): `server instructions changed`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://mcp.boostsale.ai/free"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
