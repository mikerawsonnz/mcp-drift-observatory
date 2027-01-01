# 1alexander.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/1alexander.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://1alexander.ai/watchfire/api/mcp` | 64 | [`e1b860e29c05`](40420f710163e847f061.json) | 2027-01-01 |
| `https://1alexander.ai/ai-visibility-tracker/api/mcp` | 64 | [`e1b860e29c05`](493ec4556eb754bc2406.json) | 2027-01-01 |
| `https://1alexander.ai/watchfire/mcp` | 64 | [`e1b860e29c05`](c4caa8da979b3a49058f.json) | 2027-01-01 |

## Tools at `https://1alexander.ai/watchfire/api/mcp`

- `accept_suggested_prompts`: `Add pending suggestions to tracked prompts. Reports each outcome, including cap_reached. Requires OAuth.`
- `add_competitor`: `Track a competitor for a brand in the connected workspace, subject to workspace limits.`
- `add_prompt`: `Use list_brands to find brand_id. Add a tracked prompt (commercial by default) to a brand in your workspace. Use type branded for a questio…`
- `check_prompt`: `Queue a ChatGPT re-run of an active tracked prompt by exact brand name. Queues only when live checks are available and returns the request…`
- `compare_geo_audit_runs`: `Compare scores and changed check statuses between two saved GEO audits.`
- `competitor_gap`: `Find persisted answers where a recognized competitor is mentioned and your brand is absent. Optionally filter by competitor name.`
- `create_action`: `Add an action to a brand’s Actions page as to do. Nobody is assigned and no email is sent.`
- `create_annotation`: `Add a dated note to a Pro workspace brand’s charts.`
- `create_brand`: `Create a brand in the connected workspace, subject to workspace limits.`
- `delete_annotation`: `Delete a manual Pro chart annotation.`
- `get_account`: `Read plan, capacity, cadence and activity. No quota cost.`
- `get_ai_model_position_distribution`: `Return Models position buckets by engine and the window covered by the eligible saved answers.`
- `get_ai_overview_results`: `List eligible saved Google AI Overview checks and whether an overview was shown. Requires Pro.`
- `get_answer`: `Read one eligible saved answer with an optional short excerpt and captured provider evidence (markdown, pages read, organic search results,…`
- `get_citations`: `Return cited URLs, domains, titles and occurrence counts from persisted successful answers in your organization, ordered by count.`
- `get_cited_url_content`: `Read cached visible text for a cited URL on a Pro brand.`
- `get_cited_url_details`: `Summarize a cited URL across saved answers for a Pro brand.`
- `get_competitor`: `Look up a configured or discovered competitor by ID, including its domain, aliases, exclusion state and mention count.`
- `get_csv_export`: `Build a scoped REST CSV URL. The caller must supply its workspace bearer credential in the Authorization header.`
- `get_declined_answers`: `Summarize attempted and declined answers in a brand’s plan history window.`
- `get_geo_audit`: `Read a saved audit’s target, scores, page count and regression flag.`
- `get_mentions_by_citing_domain`: `List saved answers and their mentions for a citing hostname or HTTP(S) URL, matched by exact normalized hostname. Requires Pro.`
- `get_metrics_over_time`: `Read workspace visibility metrics in day, week or month buckets using the workspace timezone (defaults to UTC, or pass a timezone name such…`
- `get_prompt_answers`: `Read stored answers with named brands, deduplicated citations and answer text up to 4,000 characters by default. The truncated flag indicat…`
- `get_recommendation`: `Read a stored recommendation and its evidence for a Pro brand.`
- `get_top_sources`: `Rank cited domains by the share of eligible saved answers citing them, with distinct URL counts, top engines and the answer window. Require…`
- `get_visibility`: `Summarize non-branded visibility and brand knowledge from saved answers. Return weekly mention rates, ranking, changes where prompt coverag…`
- `list_actions`: `List the actions on the Actions page that a teammate accepted or added, nearest due date first. Suggestions nobody has accepted are left ou…`
- `list_annotations`: `Read saved chart annotations for a Pro workspace brand.`
- `list_answers`: `List eligible saved answers. Include a short excerpt on request.`
- `list_archived_prompts`: `List archived prompts and their archive dates in the workspace or a selected brand.`
- `list_brands`: `List brands in your connected workspace with brand IDs, domains and tracked prompt counts, including inactive prompts.`
- `list_cited_url_occurrences`: `List saved answers that cite a URL for a Pro brand, with prompt, engine and date.`
- `list_competitors`: `List only competitors manually tracked in the workspace for the selected brand. Brands merely mentioned in answers or shown on the Overview…`
- `list_engines`: `List engines and plan cadence.`
- `list_fan_outs`: `List observed query fan-outs across eligible saved answers. Includes pagination and optional brand selection.`
- `list_geo_audit_findings`: `List saved page and site-wide findings from one GEO audit run.`
- `list_geo_audits`: `List previously completed workspace GEO audits.`
- `list_goals`: `List each active brand's mention rate goal, used as source goal (how often answers cite its own site) and drop warning with its rates over…`
- `list_local_businesses`: `List grouped local businesses from eligible saved answers for a Pro brand.`
- `list_locales`: `List supported countries and languages from the tracked-prompt market catalog.`
- `list_mentions`: `List saved mentions in eligible brand answers. Optionally filter to one competitor.`
- `list_page_changes`: `List a brand's own pages that AI answers started citing (won), stopped citing (lost), cite more or cite fewer times than in the equally lon…`
- `list_prompts`: `Use list_brands to find brand_id. List tracked prompts in your connected workspace, optionally restricted to a brand. Includes inactive pro…`
- `list_recommendations`: `List stored recommendation artifacts for a Pro brand.`
- `list_runs`: `List saved workspace check runs in the plan history window.`
- `list_source_domains`: `List source domains across eligible saved answers. Includes pagination and optional brand selection. Source reports require Pro.`
- `list_source_urls`: `List source urls across eligible saved answers. Includes pagination and optional brand selection. Source reports require Pro.`
- `list_suggested_prompts`: `List pending suggestions already saved for a brand.`
- `list_tags`: `List saved tag assignments on tracked prompts for a brand.`
- `list_team_invitations`: `List unexpired pending invitations. Requires owner or admin OAuth.`
- `list_team_members`: `List workspace member identities, roles and project assignments. Requires OAuth.`
- `list_url_lists`: `List saved URL lists for a Pro brand.`
- `list_webhooks`: `List workspace webhook origins, event subscriptions and status. Full endpoint paths and signing secrets stay in workspace administration.`
- `reject_suggested_prompts`: `Dismiss pending prompt suggestions. Requires OAuth.`
- `remove_competitor`: `Remove a tracked competitor while retaining stored answer evidence.`
- `restore_prompts`: `Restore archived prompts as paused. Each restored prompt uses a slot. If a workspace or brand cap would be exceeded, none are restored.`
- `suggest_prompts`: `Generate template prompt suggestions without model calls or tracked prompt slots. Optionally save them to a brand’s Suggested prompts queue…`
- `update_action`: `Change the status, due date, priority, title or description of an action from list_actions. Fields you omit stay as they are. Only actions…`
- `update_annotation`: `Replace the date, label and optional category on a manual Pro chart annotation.`
- and 4 more in [40420f710163e847f061.json](40420f710163e847f061.json)

## Tools at `https://1alexander.ai/ai-visibility-tracker/api/mcp`

- `accept_suggested_prompts`: `Add pending suggestions to tracked prompts. Reports each outcome, including cap_reached. Requires OAuth.`
- `add_competitor`: `Track a competitor for a brand in the connected workspace, subject to workspace limits.`
- `add_prompt`: `Use list_brands to find brand_id. Add a tracked prompt (commercial by default) to a brand in your workspace. Use type branded for a questio…`
- `check_prompt`: `Queue a ChatGPT re-run of an active tracked prompt by exact brand name. Queues only when live checks are available and returns the request…`
- `compare_geo_audit_runs`: `Compare scores and changed check statuses between two saved GEO audits.`
- `competitor_gap`: `Find persisted answers where a recognized competitor is mentioned and your brand is absent. Optionally filter by competitor name.`
- `create_action`: `Add an action to a brand’s Actions page as to do. Nobody is assigned and no email is sent.`
- `create_annotation`: `Add a dated note to a Pro workspace brand’s charts.`
- `create_brand`: `Create a brand in the connected workspace, subject to workspace limits.`
- `delete_annotation`: `Delete a manual Pro chart annotation.`
- `get_account`: `Read plan, capacity, cadence and activity. No quota cost.`
- `get_ai_model_position_distribution`: `Return Models position buckets by engine and the window covered by the eligible saved answers.`
- `get_ai_overview_results`: `List eligible saved Google AI Overview checks and whether an overview was shown. Requires Pro.`
- `get_answer`: `Read one eligible saved answer with an optional short excerpt and captured provider evidence (markdown, pages read, organic search results,…`
- `get_citations`: `Return cited URLs, domains, titles and occurrence counts from persisted successful answers in your organization, ordered by count.`
- `get_cited_url_content`: `Read cached visible text for a cited URL on a Pro brand.`
- `get_cited_url_details`: `Summarize a cited URL across saved answers for a Pro brand.`
- `get_competitor`: `Look up a configured or discovered competitor by ID, including its domain, aliases, exclusion state and mention count.`
- `get_csv_export`: `Build a scoped REST CSV URL. The caller must supply its workspace bearer credential in the Authorization header.`
- `get_declined_answers`: `Summarize attempted and declined answers in a brand’s plan history window.`
- `get_geo_audit`: `Read a saved audit’s target, scores, page count and regression flag.`
- `get_mentions_by_citing_domain`: `List saved answers and their mentions for a citing hostname or HTTP(S) URL, matched by exact normalized hostname. Requires Pro.`
- `get_metrics_over_time`: `Read workspace visibility metrics in day, week or month buckets using the workspace timezone (defaults to UTC, or pass a timezone name such…`
- `get_prompt_answers`: `Read stored answers with named brands, deduplicated citations and answer text up to 4,000 characters by default. The truncated flag indicat…`
- `get_recommendation`: `Read a stored recommendation and its evidence for a Pro brand.`
- `get_top_sources`: `Rank cited domains by the share of eligible saved answers citing them, with distinct URL counts, top engines and the answer window. Require…`
- `get_visibility`: `Summarize non-branded visibility and brand knowledge from saved answers. Return weekly mention rates, ranking, changes where prompt coverag…`
- `list_actions`: `List the actions on the Actions page that a teammate accepted or added, nearest due date first. Suggestions nobody has accepted are left ou…`
- `list_annotations`: `Read saved chart annotations for a Pro workspace brand.`
- `list_answers`: `List eligible saved answers. Include a short excerpt on request.`
- `list_archived_prompts`: `List archived prompts and their archive dates in the workspace or a selected brand.`
- `list_brands`: `List brands in your connected workspace with brand IDs, domains and tracked prompt counts, including inactive prompts.`
- `list_cited_url_occurrences`: `List saved answers that cite a URL for a Pro brand, with prompt, engine and date.`
- `list_competitors`: `List only competitors manually tracked in the workspace for the selected brand. Brands merely mentioned in answers or shown on the Overview…`
- `list_engines`: `List engines and plan cadence.`
- `list_fan_outs`: `List observed query fan-outs across eligible saved answers. Includes pagination and optional brand selection.`
- `list_geo_audit_findings`: `List saved page and site-wide findings from one GEO audit run.`
- `list_geo_audits`: `List previously completed workspace GEO audits.`
- `list_goals`: `List each active brand's mention rate goal, used as source goal (how often answers cite its own site) and drop warning with its rates over…`
- `list_local_businesses`: `List grouped local businesses from eligible saved answers for a Pro brand.`
- `list_locales`: `List supported countries and languages from the tracked-prompt market catalog.`
- `list_mentions`: `List saved mentions in eligible brand answers. Optionally filter to one competitor.`
- `list_page_changes`: `List a brand's own pages that AI answers started citing (won), stopped citing (lost), cite more or cite fewer times than in the equally lon…`
- `list_prompts`: `Use list_brands to find brand_id. List tracked prompts in your connected workspace, optionally restricted to a brand. Includes inactive pro…`
- `list_recommendations`: `List stored recommendation artifacts for a Pro brand.`
- `list_runs`: `List saved workspace check runs in the plan history window.`
- `list_source_domains`: `List source domains across eligible saved answers. Includes pagination and optional brand selection. Source reports require Pro.`
- `list_source_urls`: `List source urls across eligible saved answers. Includes pagination and optional brand selection. Source reports require Pro.`
- `list_suggested_prompts`: `List pending suggestions already saved for a brand.`
- `list_tags`: `List saved tag assignments on tracked prompts for a brand.`
- `list_team_invitations`: `List unexpired pending invitations. Requires owner or admin OAuth.`
- `list_team_members`: `List workspace member identities, roles and project assignments. Requires OAuth.`
- `list_url_lists`: `List saved URL lists for a Pro brand.`
- `list_webhooks`: `List workspace webhook origins, event subscriptions and status. Full endpoint paths and signing secrets stay in workspace administration.`
- `reject_suggested_prompts`: `Dismiss pending prompt suggestions. Requires OAuth.`
- `remove_competitor`: `Remove a tracked competitor while retaining stored answer evidence.`
- `restore_prompts`: `Restore archived prompts as paused. Each restored prompt uses a slot. If a workspace or brand cap would be exceeded, none are restored.`
- `suggest_prompts`: `Generate template prompt suggestions without model calls or tracked prompt slots. Optionally save them to a brand’s Suggested prompts queue…`
- `update_action`: `Change the status, due date, priority, title or description of an action from list_actions. Fields you omit stay as they are. Only actions…`
- `update_annotation`: `Replace the date, label and optional category on a manual Pro chart annotation.`
- and 4 more in [493ec4556eb754bc2406.json](493ec4556eb754bc2406.json)

## Tools at `https://1alexander.ai/watchfire/mcp`

- `accept_suggested_prompts`: `Add pending suggestions to tracked prompts. Reports each outcome, including cap_reached. Requires OAuth.`
- `add_competitor`: `Track a competitor for a brand in the connected workspace, subject to workspace limits.`
- `add_prompt`: `Use list_brands to find brand_id. Add a tracked prompt (commercial by default) to a brand in your workspace. Use type branded for a questio…`
- `check_prompt`: `Queue a ChatGPT re-run of an active tracked prompt by exact brand name. Queues only when live checks are available and returns the request…`
- `compare_geo_audit_runs`: `Compare scores and changed check statuses between two saved GEO audits.`
- `competitor_gap`: `Find persisted answers where a recognized competitor is mentioned and your brand is absent. Optionally filter by competitor name.`
- `create_action`: `Add an action to a brand’s Actions page as to do. Nobody is assigned and no email is sent.`
- `create_annotation`: `Add a dated note to a Pro workspace brand’s charts.`
- `create_brand`: `Create a brand in the connected workspace, subject to workspace limits.`
- `delete_annotation`: `Delete a manual Pro chart annotation.`
- `get_account`: `Read plan, capacity, cadence and activity. No quota cost.`
- `get_ai_model_position_distribution`: `Return Models position buckets by engine and the window covered by the eligible saved answers.`
- `get_ai_overview_results`: `List eligible saved Google AI Overview checks and whether an overview was shown. Requires Pro.`
- `get_answer`: `Read one eligible saved answer with an optional short excerpt and captured provider evidence (markdown, pages read, organic search results,…`
- `get_citations`: `Return cited URLs, domains, titles and occurrence counts from persisted successful answers in your organization, ordered by count.`
- `get_cited_url_content`: `Read cached visible text for a cited URL on a Pro brand.`
- `get_cited_url_details`: `Summarize a cited URL across saved answers for a Pro brand.`
- `get_competitor`: `Look up a configured or discovered competitor by ID, including its domain, aliases, exclusion state and mention count.`
- `get_csv_export`: `Build a scoped REST CSV URL. The caller must supply its workspace bearer credential in the Authorization header.`
- `get_declined_answers`: `Summarize attempted and declined answers in a brand’s plan history window.`
- `get_geo_audit`: `Read a saved audit’s target, scores, page count and regression flag.`
- `get_mentions_by_citing_domain`: `List saved answers and their mentions for a citing hostname or HTTP(S) URL, matched by exact normalized hostname. Requires Pro.`
- `get_metrics_over_time`: `Read workspace visibility metrics in day, week or month buckets using the workspace timezone (defaults to UTC, or pass a timezone name such…`
- `get_prompt_answers`: `Read stored answers with named brands, deduplicated citations and answer text up to 4,000 characters by default. The truncated flag indicat…`
- `get_recommendation`: `Read a stored recommendation and its evidence for a Pro brand.`
- `get_top_sources`: `Rank cited domains by the share of eligible saved answers citing them, with distinct URL counts, top engines and the answer window. Require…`
- `get_visibility`: `Summarize non-branded visibility and brand knowledge from saved answers. Return weekly mention rates, ranking, changes where prompt coverag…`
- `list_actions`: `List the actions on the Actions page that a teammate accepted or added, nearest due date first. Suggestions nobody has accepted are left ou…`
- `list_annotations`: `Read saved chart annotations for a Pro workspace brand.`
- `list_answers`: `List eligible saved answers. Include a short excerpt on request.`
- `list_archived_prompts`: `List archived prompts and their archive dates in the workspace or a selected brand.`
- `list_brands`: `List brands in your connected workspace with brand IDs, domains and tracked prompt counts, including inactive prompts.`
- `list_cited_url_occurrences`: `List saved answers that cite a URL for a Pro brand, with prompt, engine and date.`
- `list_competitors`: `List only competitors manually tracked in the workspace for the selected brand. Brands merely mentioned in answers or shown on the Overview…`
- `list_engines`: `List engines and plan cadence.`
- `list_fan_outs`: `List observed query fan-outs across eligible saved answers. Includes pagination and optional brand selection.`
- `list_geo_audit_findings`: `List saved page and site-wide findings from one GEO audit run.`
- `list_geo_audits`: `List previously completed workspace GEO audits.`
- `list_goals`: `List each active brand's mention rate goal, used as source goal (how often answers cite its own site) and drop warning with its rates over…`
- `list_local_businesses`: `List grouped local businesses from eligible saved answers for a Pro brand.`
- `list_locales`: `List supported countries and languages from the tracked-prompt market catalog.`
- `list_mentions`: `List saved mentions in eligible brand answers. Optionally filter to one competitor.`
- `list_page_changes`: `List a brand's own pages that AI answers started citing (won), stopped citing (lost), cite more or cite fewer times than in the equally lon…`
- `list_prompts`: `Use list_brands to find brand_id. List tracked prompts in your connected workspace, optionally restricted to a brand. Includes inactive pro…`
- `list_recommendations`: `List stored recommendation artifacts for a Pro brand.`
- `list_runs`: `List saved workspace check runs in the plan history window.`
- `list_source_domains`: `List source domains across eligible saved answers. Includes pagination and optional brand selection. Source reports require Pro.`
- `list_source_urls`: `List source urls across eligible saved answers. Includes pagination and optional brand selection. Source reports require Pro.`
- `list_suggested_prompts`: `List pending suggestions already saved for a brand.`
- `list_tags`: `List saved tag assignments on tracked prompts for a brand.`
- `list_team_invitations`: `List unexpired pending invitations. Requires owner or admin OAuth.`
- `list_team_members`: `List workspace member identities, roles and project assignments. Requires OAuth.`
- `list_url_lists`: `List saved URL lists for a Pro brand.`
- `list_webhooks`: `List workspace webhook origins, event subscriptions and status. Full endpoint paths and signing secrets stay in workspace administration.`
- `reject_suggested_prompts`: `Dismiss pending prompt suggestions. Requires OAuth.`
- `remove_competitor`: `Remove a tracked competitor while retaining stored answer evidence.`
- `restore_prompts`: `Restore archived prompts as paused. Each restored prompt uses a slot. If a workspace or brand cap would be exceeded, none are restored.`
- `suggest_prompts`: `Generate template prompt suggestions without model calls or tracked prompt slots. Optionally save them to a brand’s Suggested prompts queue…`
- `update_action`: `Change the status, due date, priority, title or description of an action from list_actions. Fields you omit stay as they are. Only actions…`
- `update_annotation`: `Replace the date, label and optional category on a manual Pro chart annotation.`
- and 4 more in [c4caa8da979b3a49058f.json](c4caa8da979b3a49058f.json)

## Changes

- 2027-01-01: [count changed, description changed, schema changed, tool added](../../deltas/2027-01-01/c4caa8da979b3a49058f.json): `5 tool(s) added; 22 field(s) changed`
- 2027-01-01: [count changed, description changed, schema changed, tool added](../../deltas/2027-01-01/40420f710163e847f061.json): `5 tool(s) added; 22 field(s) changed`
- 2027-01-01: [count changed, description changed, schema changed, tool added](../../deltas/2027-01-01/493ec4556eb754bc2406.json): `5 tool(s) added; 22 field(s) changed`
- 2026-12-20: [description changed, schema changed](../../deltas/2026-12-20/c4caa8da979b3a49058f.json): `4 field(s) changed; signals: length_more_than_doubled`
- 2026-12-20: [description changed, schema changed](../../deltas/2026-12-20/493ec4556eb754bc2406.json): `4 field(s) changed; signals: length_more_than_doubled`
- 2026-12-20: [description changed, schema changed](../../deltas/2026-12-20/40420f710163e847f061.json): `4 field(s) changed; signals: length_more_than_doubled`
- 2026-12-17: [count changed, description changed, instructions changed, schema changed, tool added](../../deltas/2026-12-17/40420f710163e847f061.json): `2 tool(s) added; server instructions changed; 13 field(s) changed; signals: length_more_than_doubled`
- 2026-12-17: [count changed, description changed, instructions changed, schema changed, tool added](../../deltas/2026-12-17/c4caa8da979b3a49058f.json): `2 tool(s) added; server instructions changed; 13 field(s) changed; signals: length_more_than_doubled`
- 2026-12-17: [count changed, description changed, instructions changed, schema changed, tool added](../../deltas/2026-12-17/493ec4556eb754bc2406.json): `2 tool(s) added; server instructions changed; 13 field(s) changed; signals: length_more_than_doubled`
- 2026-12-14: [instructions changed](../../deltas/2026-12-14/40420f710163e847f061.json): `server instructions changed`
- 2026-12-14: [instructions changed](../../deltas/2026-12-14/493ec4556eb754bc2406.json): `server instructions changed`
- 2026-12-12: [description changed, schema changed](../../deltas/2026-12-12/40420f710163e847f061.json): `36 field(s) changed; signals: imperative_language_introduced` **(notable)**
- 2026-12-12: [description changed, schema changed](../../deltas/2026-12-12/493ec4556eb754bc2406.json): `36 field(s) changed; signals: imperative_language_introduced` **(notable)**
- 2026-12-09: [schema changed](../../deltas/2026-12-09/493ec4556eb754bc2406.json): `4 field(s) changed`
- 2026-12-01: [count changed, description changed, tool added](../../deltas/2026-12-01/493ec4556eb754bc2406.json): `11 tool(s) added; 1 field(s) changed`
- 2026-11-30: [count changed, tool added](../../deltas/2026-11-30/493ec4556eb754bc2406.json): `29 tool(s) added`
- 2026-11-29: [annotation changed, description changed, schema changed](../../deltas/2026-11-29/493ec4556eb754bc2406.json): `61 field(s) changed; signals: length_more_than_doubled`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://1alexander.ai/watchfire/api/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
