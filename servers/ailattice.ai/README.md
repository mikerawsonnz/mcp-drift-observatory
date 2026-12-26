# ailattice.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/ailattice.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://ailattice.ai/mcp` | 10 | [`a02eaf5a09d0`](d732db715a9d9572176c.json) | 2026-12-26 |

## Tools at `https://ailattice.ai/mcp`

- `al.changes.get`: `2026 AI supply chain change log: dated, sourced events that changed who depends on whom in the AI economy this year, such as deals, export…`
- `al.chokepoints.get`: `AI chokepoints and bottlenecks: the 12 places the AI build-out can be held up, including advanced packaging (CoWoS), high-bandwidth memory,…`
- `al.dataset.get`: `The full AI Lattice dataset (CC BY 4.0): 94 companies, grids and governments, 192 sourced relationships, 12 chokepoints, the AI money ledge…`
- `al.entity.get`: `AI supply chain lookup for one company: who it buys from and who it sells to across the AI value chain (power, chipmaking tools, chip facto…`
- `al.exposure.get`: `AI supply chain exposure and risk: walk upstream from any company (for example, who supplies Nvidia, or what OpenAI depends on) through sou…`
- `al.interface.get`: `AI distribution and reach: the front doors to AI (search, phone assistants, chat and social apps, office and coding tools), who owns each,…`
- `al.money.get`: `AI financing and capital flows: where an AI company's money comes from and where it goes (equity rounds, compute contracts, GPU and chip pu…`
- `al.path.find`: `Find the dependency chain between two companies in the AI economy, for example how Anthropic depends on ASML or how Microsoft depends on TS…`
- `al.permission.get`: `AI regulation and export controls as permissions: who needs approval to sell AI chips or models, build data centers or connect to the grid,…`
- `al.power.get`: `AI data center power: data-center sites with planned and running gigawatts and where their electricity comes from, chip and cloud deals siz…`

## Changes

- None observed since we started watching.

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://ailattice.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
