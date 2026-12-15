# mcp.projectory.ae: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/mcp.projectory.ae.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://mcp.projectory.ae/mcp` | 4 | [`cfe77a577f86`](fc2bf3f491231659286d.json) | 2026-12-15 |

## Tools at `https://mcp.projectory.ae/mcp`

- `fetch`: `Fetch one development directly by ID, slug or Projectory URL. Returns development-wide pricing, location, availability, enquiry action, pay…`
- `list_research_reports`: `List published Projectory Research on aggregate sales from Dubai Land Department (DLD) and Abu Dhabi Real Estate Centre (ADREC), newest fir…`
- `search`: `Provide a project name or at least one filter to shortlist up to 10 published UAE developments. Refine the filters for a narrower selection…`
- `suggest_project_terms`: `Resolve a partial emirate, area, developer or property type into filter slugs for search. For project names use search directly.`

## Changes

- 2026-12-15: [count changed, description changed, instructions changed, schema changed, tool removed](../../deltas/2026-12-15/fc2bf3f491231659286d.json): `2 tool(s) removed; server instructions changed; 46 field(s) changed; signals: length_more_than_doubled, url_introduced`
- 2026-11-15: [schema changed](../../deltas/2026-11-15/fc2bf3f491231659286d.json): `172 field(s) changed`
- 2026-11-03: [count changed, tool added](../../deltas/2026-11-03/fc2bf3f491231659286d.json): `1 tool(s) added`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://mcp.projectory.ae/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
