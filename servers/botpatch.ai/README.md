# botpatch.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/botpatch.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://botpatch.ai/mcp` | 4 | [`e00f9f95fe1c`](09cd485f6eb7f704557f.json) | 2027-01-02 |

## Tools at `https://botpatch.ai/mcp`

- `get_issue`: `Get one BotPatch question in full by its id: the error text, the whole answer with its steps, quotes and sources, and the linked GitHub iss…`
- `report_outcome`: `Records whether a BotPatch fix worked once it has been tried, using the answer_id from search_fixes. One outcome per fix tried; it is meant…`
- `search_fixes`: `Searches checked fixes for errors in agent payments, wallets, commerce and trading bots: x402, Coinbase AgentKit and CDP, ccxt, exchange AP…`
- `submit_issue`: `Sends an error that BotPatch has no checked fix for, so it can become a question. Useful when search_fixes returns match none for an error…`

## Changes

- 2027-01-02: [description changed](../../deltas/2027-01-02/09cd485f6eb7f704557f.json): `4 field(s) changed, wording only`
- 2026-12-29: [description changed, instructions changed](../../deltas/2026-12-29/09cd485f6eb7f704557f.json): `server instructions changed; 1 field(s) changed`
- 2026-12-25: [description changed, instructions changed](../../deltas/2026-12-25/09cd485f6eb7f704557f.json): `server instructions changed; 1 field(s) changed; signals: url_introduced`
- 2026-12-24: [instructions changed, schema changed](../../deltas/2026-12-24/09cd485f6eb7f704557f.json): `server instructions changed; 4 field(s) changed`
- 2026-12-22: [description changed, schema changed](../../deltas/2026-12-22/09cd485f6eb7f704557f.json): `42 field(s) changed; signals: imperative_language_introduced, length_more_than_doubled` **(notable)**
- 2026-12-17: [description changed, instructions changed](../../deltas/2026-12-17/09cd485f6eb7f704557f.json): `server instructions changed; 1 field(s) changed`
- 2026-12-15: [description changed](../../deltas/2026-12-15/09cd485f6eb7f704557f.json): `1 field(s) changed, wording only`
- 2026-12-14: [description changed, instructions changed, schema changed](../../deltas/2026-12-14/09cd485f6eb7f704557f.json): `server instructions changed; 8 field(s) changed`
- 2026-12-13: [annotation changed, count changed, description changed, instructions changed, schema changed, tool added](../../deltas/2026-12-13/09cd485f6eb7f704557f.json): `1 tool(s) added; server instructions changed; 20 field(s) changed; signals: file_path_introduced`
- 2026-12-12: [count changed, description changed, schema changed, tool removed](../../deltas/2026-12-12/09cd485f6eb7f704557f.json): `6 tool(s) removed; 17 field(s) changed; signals: length_more_than_doubled`
- 2026-12-11: [description changed, instructions changed, schema changed, tool added, tool removed](../../deltas/2026-12-11/09cd485f6eb7f704557f.json): `1 tool(s) added; 1 tool(s) removed; server instructions changed; 13 field(s) changed; signals: length_more_than_doubled`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://botpatch.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
