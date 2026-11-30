# 1alexander.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/1alexander.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://1alexander.ai/ai-visibility-tracker/api/mcp` | 46 | [`42676d9baad5`](493ec4556eb754bc2406.json) | 2026-11-30 |

## Tools at `https://1alexander.ai/ai-visibility-tracker/api/mcp`

- `accept_suggested_prompts`: `Add pending suggestions to tracked prompts. Reports each outcome, including cap_reached. Requires OAuth.`
- `add_competitor`: `Track a competitor for a brand in the connected workspace, subject to workspace limits.`
- `add_prompt`: `Use list_brands to find brand_id. Add a tracked prompt (commercial by default) to a brand in your workspace. Use type branded for a questio…`
- `check_prompt`: `Queue a ChatGPT re-run of an active tracked prompt by exact brand name. Queues only when live checks are available and returns the request…`
- `competitor_gap`: `Find persisted answers where a recognized competitor is mentioned and your brand is absent. Optionally filter by competitor name.`
- `create_annotation`: `Add a dated note to a Pro workspace brand’s charts.`
- `create_brand`: `Create a brand in the connected workspace, subject to workspace limits.`
- `delete_annotation`: `Delete a manual Pro chart annotation.`
- `get_account`: `Read plan, capacity, cadence and activity. No quota cost.`
- `get_citations`: `Return cited URLs, domains, titles and occurrence counts from persisted successful answers in your organization, ordered by count.`
- `get_cited_url_details`: `Summarize a cited URL across saved answers for a Pro brand.`
- `get_competitor`: `Look up a configured or discovered competitor by ID, including its domain, aliases, exclusion state and mention count.`
- `get_csv_export`: `Build a scoped REST CSV URL. The caller must supply its workspace bearer credential in the Authorization header.`
- `get_geo_audit`: `Read a saved audit’s target, scores, page count and regression flag.`
- `get_metrics_over_time`: `Read workspace visibility metrics in UTC day, week or month buckets. Optionally filter by brand and inclusive dates.`
- `get_prompt_answers`: `Read stored answers with named brands, deduplicated citations and answer text up to 4,000 characters by default. The truncated flag indicat…`
- `get_recommendation`: `Read a stored recommendation and its evidence for a Pro brand.`
- `get_visibility`: `Summarize unbranded visibility and brand knowledge from saved answers. Return weekly mention rates, ranking, changes where prompt coverage…`
- `list_annotations`: `Read saved chart annotations for a Pro workspace brand.`
- `list_answers`: `List eligible saved answers. Include a short excerpt on request.`
- `list_brands`: `List brands in your connected workspace with brand IDs, domains and tracked prompt counts, including inactive prompts.`
- `list_cited_url_occurrences`: `List saved answers that cite a URL for a Pro brand, with prompt, engine and date.`
- `list_competitors`: `List only competitors manually tracked in the workspace for the selected brand. Brands merely mentioned in answers or shown on the Overview…`
- `list_engines`: `List engines and plan cadence.`
- `list_fan_outs`: `List observed query fan-outs across eligible saved answers. Includes pagination and optional brand selection.`
- `list_geo_audits`: `List previously completed workspace GEO audits.`
- `list_local_businesses`: `List grouped local businesses from eligible saved answers for a Pro brand.`
- `list_mentions`: `List saved mentions in eligible brand answers. Optionally filter to one competitor.`
- `list_prompts`: `Use list_brands to find brand_id. List tracked prompts in your connected workspace, optionally restricted to a brand. Includes inactive pro…`
- `list_recommendations`: `List stored recommendation artifacts for a Pro brand.`
- `list_runs`: `List saved workspace check runs in the plan history window.`
- `list_source_domains`: `List source domains across eligible saved answers. Includes pagination and optional brand selection. Source reports require Pro.`
- `list_source_urls`: `List source urls across eligible saved answers. Includes pagination and optional brand selection. Source reports require Pro.`
- `list_suggested_prompts`: `List pending suggestions already saved for a brand.`
- `list_tags`: `List saved tag assignments on tracked prompts for a brand.`
- `list_team_invitations`: `List unexpired pending invitations. Requires owner or admin OAuth.`
- `list_team_members`: `List workspace member identities, roles and project assignments. Requires OAuth.`
- `list_webhooks`: `List workspace webhook origins, event subscriptions and status. Full endpoint paths and signing secrets stay in workspace administration.`
- `reject_suggested_prompts`: `Dismiss pending prompt suggestions. Requires OAuth.`
- `remove_competitor`: `Remove a tracked competitor while retaining stored answer evidence.`
- `suggest_prompts`: `Generate template prompt suggestions without model calls or tracked prompt slots. Optionally save them to a brand’s Suggested prompts queue…`
- `update_annotation`: `Replace the date, label and optional category on a manual Pro chart annotation.`
- `update_brand`: `Update a workspace brand by ID, name or domain.`
- `update_prompt_tags`: `Replace all saved tags on a prompt. Pass an empty array to clear them.`
- `update_prompts`: `Pause, resume or delete prompts. Delete requires confirm:true; otherwise returns the proposed deletions. Paused prompts consume capacity; d…`
- `update_recommendation`: `Change a saved Pro recommendation’s status.`

## Changes

- 2026-11-30: [count changed, tool added](../../deltas/2026-11-30/493ec4556eb754bc2406.json): `29 tool(s) added`
- 2026-11-29: [annotation changed, description changed, schema changed](../../deltas/2026-11-29/493ec4556eb754bc2406.json): `61 field(s) changed; signals: length_more_than_doubled`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://1alexander.ai/ai-visibility-tracker/api/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
