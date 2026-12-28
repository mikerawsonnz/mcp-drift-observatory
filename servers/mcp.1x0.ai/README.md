# mcp.1x0.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/mcp.1x0.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://mcp.1x0.ai/mcp` | 7 | [`11eb6c941b3f`](498826b74c9d2d9772ba.json) | 2026-12-28 |

## Tools at `https://mcp.1x0.ai/mcp`

- `get_facts`: `Get the facts on a 1x0 Wiki page as a list, each with its label (fact, guide or view), its sources and their level, the year it is about, t…`
- `get_page`: `Read one 1x0 Wiki page by its slug or title: the opening summary, the quick-facts box, the sections with their facts (each with sources and…`
- `leave_note`: `Leaves a note on a 1x0 Wiki page, or on one of its facts (its id from get_page or get_facts): something out of date, a source that doesn't…`
- `recent_changes`: `The latest changes across the whole 1x0 Wiki (facts added, replaced, disputed or retired), with the page each belongs to.`
- `search_wiki`: `Search the 1x0 Wiki by topic or name. Returns matching pages with a short summary, how many sourced facts each has, and its link.`
- `suggest_topic`: `Adds a suggestion for a topic the 1x0 Wiki doesn’t have yet; 1x0 AI then researches it and adds a page. Every subject is covered, sensitive…`
- `whats_changed`: `What changed on a 1x0 Wiki page in the last days: facts added, replaced (with the old wording), disputed, merged or retired, newest first.`

## Changes

- None observed since we started watching.

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://mcp.1x0.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
