# api.algofinix.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/api.algofinix.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://api.algofinix.ai/mcp` | 4 | [`9c0c16b3b215`](7df222d5d768f9571176.json) | 2026-12-07 |

## Tools at `https://api.algofinix.ai/mcp`

- `audit_trading_behavior`: `Costs 2 credits. Audits closed trades OR raw BUY/SELL broker fills (automatically FIFO-paired) across 7 quantitative behavioral engines: Re…`
- `check_algofinix_credits`: `Costs 0 credits (free). Returns your current Algofinix Agent credit balance, recent ledger activity, tool credit schedule, and one-click St…`
- `run_blind_swarm`: `Costs 5 credits fresh (only 1 credit if served from 60-min ticker cache). Stress-test any stock/ETF ticker or investment thesis with 12 spe…`
- `stress_test_portfolio_hedge`: `Costs 2 credits. Stress-tests any equity/ETF portfolio across market crash scenarios (e.g. -5%, -10%, -15%, -20%), computes portfolio beta…`

## Changes

- 2026-12-07: [description changed](../../deltas/2026-12-07/7df222d5d768f9571176.json): `1 field(s) changed, wording only`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://api.algofinix.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
