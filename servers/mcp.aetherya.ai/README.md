# mcp.aetherya.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/mcp.aetherya.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://mcp.aetherya.ai/mcp` | 27 | [`12db81cf9ca2`](0ec8f666c7c4e4781c4d.json) | 2026-12-19 |

## Tools at `https://mcp.aetherya.ai/mcp`

- `thesia_ask_audience`: `Asks one simulated persona a question and returns one predicted, in-character reply. A single persona is not an audience sample: the reply…`
- `thesia_audit_site`: `Simulated visitors tour one page and report where they hesitate, get confused or drop off. Returns concrete fixes and messaging findings, o…`
- `thesia_cancel`: `Stops a study, instant read, plan, audit or post simulation that is still running. Finished runs are not affected.`
- `thesia_compare_creatives`: `Compares 2-10 images (thumbnails, banners, social images) on a simulated audience. Uploads them, drafts the comparison for free and returns…`
- `thesia_confirm_study`: `Responds to a planned study. 'confirm' with accept_sessions approves the quoted cost, starts the run and spends the sessions. 'answer' repl…`
- `thesia_create_audience`: `Generates simulated personas from a description, segments or a website, and returns them with ids. With pack_name they are also saved as an…`
- `thesia_create_intake_link`: `Creates a secret upload link through which a client can send creative files (images, video) for pretesting. Returns the url and its expiry.…`
- `thesia_estimate`: `Quotes how many simulation sessions a run would cost and roughly what share of the plan it would use. Free, and starts nothing. Kinds witho…`
- `thesia_get_audit_result`: `Returns the result of a page audit by job_id: the full findings once it is complete, or a 'running' status before that. Free, and starts no…`
- `thesia_get_brief`: `Returns a short decision brief for a finished run: question, answer, reasoning with simulated reactions, risks and next steps. Writes the b…`
- `thesia_get_result`: `Returns the findings of a run by its kind and id, or its status while it is still running. Covers studies, copy tests, instant reads, plans…`
- `thesia_list_audiences`: `Lists the simulated personas in this workspace: where they are, what they do, how complete their profiles are, and a sample with ids. They…`
- `thesia_list_capabilities`: `Lists the research methods this workspace can run, the input fields each one needs, and the remaining plan headroom and session balance. Fr…`
- `thesia_list_intake_files`: `Lists the files a client uploaded through an upload link: name, type, size, status, set label and a short-lived download url. Available whe…`
- `thesia_list_runs`: `Lists the workspace's recent studies, instant reads, plans, audits and post simulations, newest first, each with its kind and id. 'before'…`
- `thesia_plan_study`: `Takes a decision in plain English, designs a study for it, picks or builds the audience and quotes the price. It can also cover an ad leadi…`
- `thesia_pretest_report`: `Assembles a markdown pretest report from 1-12 finished simulations: method, one section per set, what the results mean, and a sealed-predic…`
- `thesia_pretest_video`: `Tests a video (mp4, mov, webm; max 512 MB, 10 minutes) on a simulated audience: hook score, attention curve and drop-off points. Uploads an…`
- `thesia_read`: `Compares 2-5 variants on a census-weighted simulated population in seconds. Returns each variant's predicted action, its lift over the cont…`
- `thesia_record_outcome`: `Attaches the real outcome to a sealed prediction and returns the evaluation. Outcomes are append-only: earlier ones are kept. Where the met…`
- `thesia_run_study`: `Runs one research method (pricing, message, concept or focus group) on a simulated audience. Returns a verdict with segment breakdowns, obj…`
- `thesia_seal_prediction`: `Locks a prediction with a SHA-256 hash and timestamp so it can later be compared with what really happened. source_id seals a finished crea…`
- `thesia_share_result`: `Creates a link to a finished study, audit or creative comparison that opens without a Thesia account. The link is public: anyone who has it…`
- `thesia_simulate_post`: `Shows a post (X, LinkedIn, Instagram, Facebook) or email to a simulated audience before it is published. Returns predicted engagement, sent…`
- `thesia_survey_audience`: `Puts a questionnaire to every person in a saved audience pack. Returns answer shares with ranges, how certain each ranking is, every answer…`
- `thesia_test_copy`: `Compares 2-5 copy variants (headlines, value propositions, ad or email copy) on a simulated audience. Returns a ranking with predicted acti…`
- `thesia_verify_prediction`: `Recomputes the hash of a sealed prediction and reports whether it still matches the stored one. Changes nothing.`

## Changes

- 2026-12-19: [annotation changed, description changed, field changed, instructions changed, schema changed](../../deltas/2026-12-19/0ec8f666c7c4e4781c4d.json): `server instructions changed; 165 field(s) changed; signals: length_more_than_doubled`
- 2026-12-18: [count changed, schema changed, tool added](../../deltas/2026-12-18/0ec8f666c7c4e4781c4d.json): `1 tool(s) added; 53 field(s) changed; signals: length_more_than_doubled`
- 2026-12-10: [schema changed](../../deltas/2026-12-10/0ec8f666c7c4e4781c4d.json): `56 field(s) changed; signals: length_more_than_doubled`
- 2026-11-27: [description changed, field changed, schema changed](../../deltas/2026-11-27/0ec8f666c7c4e4781c4d.json): `21 field(s) changed`
- 2026-11-23: [description changed, schema changed](../../deltas/2026-11-23/0ec8f666c7c4e4781c4d.json): `59 field(s) changed; signals: length_more_than_doubled`
- 2026-11-21: [count changed, tool added, tool removed](../../deltas/2026-11-21/0ec8f666c7c4e4781c4d.json): `26 tool(s) added; 27 tool(s) removed; signals: imperative_language_introduced` **(notable)**

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://mcp.aetherya.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
