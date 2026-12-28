# acutel.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/acutel.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://acutel.ai/mcp` | 7 | [`615fd0a38e8c`](5c5d785b2bbb738d6e45.json) | 2026-12-28 |

## Tools at `https://acutel.ai/mcp`

- `acutel_ask_analyst`: `Use this for any question about a startup, a company, a market, funding, jobs, pay, or whether to join, invest in or work with a startup. A…`
- `acutel_buy_credits_link`: `A link to buy chat credits (for more questions to Acutel's analyst) or report credits (each unlocks one startup's full report) on acutel.ai…`
- `acutel_get_account`: `The connected Acutel account: report credits left and when they expire, chat credits, free questions left, and the startups whose full repo…`
- `acutel_get_startup`: `A startup's overview from its Acutel report: what it does, its letter grades, its outlook and its closest peers. Someone signed out, or a r…`
- `acutel_search_startups`: `Find startups on Acutel by name or what they do, optionally in one market. Returns each one's name, a one-line description, its market and…`
- `acutel_unlock_link`: `A link to a startup's report on acutel.ai, where a report credit unlocks the full report. Nothing is bought here. In ChatGPT it points to A…`
- `acutel_unlock_report`: `Opens a startup's full report using one report credit the person already has, and it stays open to them. Two steps: the first call says wha…`

## Changes

- None observed since we started watching.

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://acutel.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
