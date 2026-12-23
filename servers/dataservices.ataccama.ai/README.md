# dataservices.ataccama.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/dataservices.ataccama.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://dataservices.ataccama.ai/mcp` | 9 | [`40afeca9675d`](7e1364b7d4f5926e09a8.json) | 2026-12-23 |

## Tools at `https://dataservices.ataccama.ai/mcp`

- `decide_review`: `Records the user's verdicts on review records (refs from get_job). Free.`
- `describe_service`: `Input fields, outputs, countries, price, charged statuses, records per call, limitations and sources of a service.`
- `estimate`: `Free. What a run gives and its max cost, from a sample. Before run when over run_directly_below_usd.`
- `find_service`: `Search 168 services (125 live) to standardise, validate, enrich, dedupe, look up, assess, protect or generate data.`
- `get_job`: `Job totals and cost; include_review: records in review (100 a page, review_offset) with a ref for decide_review. Finishes due pending recor…`
- `get_reference`: `Free. A list: reference.* (find_service area reference), own (list_, map_), ref.<table> or community.*; with version and sources.`
- `manage_list`: `Free. User's own code lists and mappings (draft, then publish). Start with action guide. create returns a secret list_key once: tell the us…`
- `marketplace`: `The user's own check or code book as a community service, from a JSON spec (no code). Only for a check the catalogue lacks: find_service fi…`
- `run`: `Over run_directly_below_usd: estimate, OK, max_spend_usd. Up to 500 records a call (rule services 5000); more: same job_id. review = a sugg…`

## Changes

- None observed since we started watching.

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://dataservices.ataccama.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
