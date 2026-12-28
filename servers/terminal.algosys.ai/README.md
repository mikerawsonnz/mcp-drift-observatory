# terminal.algosys.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/terminal.algosys.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://terminal.algosys.ai/mcp` | 28 | [`fa02867f8518`](8941f38e8a6c36156e58.json) | 2026-12-28 |

## Tools at `https://terminal.algosys.ai/mcp`

- `altseason_index`: `Altseason index (0-100): how many top altcoins outperformed BTC over 90 days.`
- `dominance`: `BTC and ETH dominance: their share of the total crypto market cap.`
- `fear_greed`: `Crypto Fear & Greed index: value 0-100 and classification.`
- `fear_greed_algosys`: `AlgoSys Fear & Greed index built from our own data: six scored components (BTC momentum, volatility, funding, taker flow, open interest, li…`
- `fear_greed_history`: `Daily history of the alternative.me Fear & Greed index since 2018 next to the Binance BTC/USDT daily close.`
- `fee_funding_calculator`: `Trading cost of a perpetual position: entry and exit fees by exchange and maker share, funding over the holding time at the current rate of…`
- `footprint_profile`: `Footprint and volume profile of BTC or ETH perpetuals (Binance, Bybit, OKX, Bitget) on 15m or 1h bars: per bar buy/sell USD, delta and POC;…`
- `funding_arbitrage`: `Funding and perp-perp arbitrage opportunities between exchanges (long one venue, short another) with net annualised yield.`
- `funding_extremes`: `Coins with the most extreme positive and negative funding rates right now.`
- `funding_overview`: `Funding rates across 16 exchanges: market funding temperature, share of positive rates, largest cross-exchange spreads.`
- `funding_signals`: `Current funding-based signals with their historical hit rate.`
- `hyperliquid_whales_coin`: `Hyperliquid whale positions in one coin: long vs short USD and wallets, average entries, nearest whale liquidation on each side, largest po…`
- `liquidation_heatmap`: `Liquidation heatmap model over 90 days or 1 year (Binance candles): strongest live liquidation clusters above price (shorts) and below (lon…`
- `liquidations`: `Largest futures liquidations (Binance, OKX, Bybit) in a time window plus today totals for longs and shorts.`
- `long_short_ratio`: `Long/short account ratio of top futures pairs (share of long accounts).`
- `market_candles`: `OHLCV candles of a USDT-M perpetual from Binance futures, oldest first: [openTime ms, open, high, low, close, volume]. Up to 500; lastCandl…`
- `market_orderbook`: `Top N order book levels [price, qty] of a USDT-M perpetual, best first, with spread and bid/ask totals. Binance: any listed contract; Bybit…`
- `market_overview`: `Crypto market snapshot: total market cap, 24h volume and change, BTC/ETH dominance, Fear & Greed, altseason index.`
- `market_tape`: `Recent USDT-M perpetual trades of $1,000 or more from Binance, Bybit, OKX and Bitget, newest first; side is the aggressor. Kept for the coi…`
- `open_interest_coin`: `Open interest of one coin on Binance USDT-M: OI in USD, OI change in coins over 4/24/72 h, price change, regime (new longs, short cover, ..…`
- `orderbook_heatmap`: `Order book heatmap of the last 24 hours (Binance, 5-minute columns) summarised as levels: strongest bid and ask walls with average USD, dis…`
- `positioning_history`: `Daily history of long/short ratio, taker buy/sell volume and open interest for a coin (archive since 2026-11).`
- `rsi_matrix`: `RSI(14) matrix of the top 300 perpetuals (Binance+Bybit+OKX by turnover) on 5m, 15m, 1h, 4h and 1d. Filter by timeframe and RSI above/below…`
- `scam_check`: `Check a website domain or wallet address against open phishing and scam databases and the US OFAC sanctions list.`
- `sector_rotation`: `Crypto sectors ranked by market-cap-weighted 24h change (rotation between sectors).`
- `token_check`: `Security check of a token contract via GoPlus: honeypot, taxes, mint/freeze rights, owner, top holders.`
- `top_coins`: `Top coins by market cap with price, 24h/7d change, volume, market cap and WEEX futures symbol.`
- `tradfi_contracts`: `Stocks, indices, metals and commodities traded as crypto perpetual contracts, with price and 24h change.`

## Changes

- None observed since we started watching.

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://terminal.algosys.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
