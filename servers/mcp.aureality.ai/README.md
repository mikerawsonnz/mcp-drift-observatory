# mcp.aureality.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/mcp.aureality.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://mcp.aureality.ai/mcp` | 5 | [`7095f630aad2`](3af6dd17c267d02b742b.json) | 2026-12-18 |

## Tools at `https://mcp.aureality.ai/mcp`

- `aureality_nabidka`: `Použij, když se uživatel ptá, co je Aureality, pro koho je, jak zachází s daty nebo jak začít. Vrací věcný popis s odkazy, aby šlo každé tv…`
- `auto_povinnosti`: `Použij, když se uživatel ptá, kdy má jet na STK, co musí mít jako majitel osobního auta v Česku (povinné ručení, dálniční známka, zimní pne…`
- `nemovitost_povinnosti`: `Použij, když uživatel prodává, pronajímá, kupuje nebo vlastní dům či byt v Česku a ptá se, jaké dokumenty, revize, daně a lhůty ho čekají (…`
- `obec_profil_a_lhuty`: `Použij, když se starosta, zastupitel, úředník nebo občan ptá na konkrétní českou obec podle IČO: základní údaje z registru ARES a rozpočtov…`
- `stavba_lhuty_zameru`: `Použij, když uživatel plánuje stavbu (typicky rodinný dům, přístavbu nebo garáž) v Česku a chce vědět, co ho čeká: fáze od záměru po kolaud…`

## Changes

- None observed since we started watching.

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://mcp.aureality.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
