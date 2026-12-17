# app.hirevana.ae: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/app.hirevana.ae.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://app.hirevana.ae/mcp` | 3 | [`f58648326296`](01b3942735c6361b52ff.json) | 2026-12-17 |

## Tools at `https://app.hirevana.ae/mcp`

- `draft_job_post`: `Prepares a job post for an employer to finish on HireVAna. Saves nothing and publishes nothing: returns a link to HireVAna's post-a-job for…`
- `fetch`: `Full public details for one specialist profile, open job or article: an id from search, a profile slug, or a hirevana.ae profile, job or bl…`
- `search`: `Search HireVAna's publicly listed, identity-verified real estate specialists, its open job postings, or its published articles. kind defaul…`

## Changes

- 2026-12-17: [instructions changed, schema changed](../../deltas/2026-12-17/01b3942735c6361b52ff.json): `server instructions changed; 3 field(s) changed`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://app.hirevana.ae/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
