# www.logico.ae: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/www.logico.ae.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://www.logico.ae/mcp` | 4 | [`85c0f6d12e6d`](39b1b610b92f89349bad.json) | 2027-01-02 |

## Tools at `https://www.logico.ae/mcp`

- `book_meeting`: `Books a 30-minute video call with the Logico team and emails the confirmation to the person. Call it only after the person approved the tim…`
- `get_company_info`: `What Logico Digital Labs does: services, clients, how it works, common questions, contact details and links.`
- `get_free_times`: `Times free for a 30-minute video call with the Logico team. Use one of the returned start values in book_meeting.`
- `send_message`: `Sends a message to the Logico team, who reply by email within two business days. The person gets a copy. Call it only after the person appr…`

## Changes

- None observed since we started watching.

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://www.logico.ae/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
