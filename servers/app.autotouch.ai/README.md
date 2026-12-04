# app.autotouch.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/app.autotouch.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://app.autotouch.ai/api/connected-apps/mcp` | 57 | [`e0213b567e3d`](0060f3d0506a65e6e698.json) | 2026-12-04 |

## Tools at `https://app.autotouch.ai/api/connected-apps/mcp`

- `actions_approve`: `Run one action's plan as the caller: enroll its people in a sequence that sends, or create their tasks, after any lead creation and paid lo…`
- `actions_dismiss`: `Close one open action with a reason; it cannot be reopened. Some reasons also set the company's status (competitor, customer, partner, vend…`
- `actions_get`: `Read one action with its plan, state and people, and the plan's version (plan_updated_at, message_edits_rev) an approval must name. Reads o…`
- `actions_get_plan`: `Read one Actions proposal's plan, senders and the options a revision may use. Reads only; changes nothing. Runs as the signed-in user with…`
- `actions_list`: `Read the Actions queue (open or completed), the caller's or the organization's, with filters. Reads only; changes nothing. Runs as the sign…`
- `actions_plan`: `Ask Autotouch's planning agent to plan one action by id, optionally with a note for it and a pinned sequence; the plan appears on the actio…`
- `autotouch_ui_read`: `Data channel of the Autotouch views shown inside the conversation (tables, sequences, tasks). It reads only the fixed set of pages those vi…`
- `autotouch_ui_request`: `Data channel of the Autotouch views shown inside the conversation. It reads what those views display and, in the sequence view, saves the p…`
- `companies_list`: `List companies in the Companies workspace, with optional search, filters, sort and paging. Changes nothing in this workspace. Runs as the s…`
- `count_tasks`: `Count the tasks that match a filter or search.`
- `crm_create_companies`: `Create or promote organization-scoped company/account records. Changes data in this workspace. Runs as the signed-in user with their Autoto…`
- `crm_find_lead_emails`: `Find and save missing work emails for one CRM lead or a filter selection of leads. Can spend workspace credits. Writes to a connected third…`
- `crm_find_lead_mobile_numbers`: `Find and save missing mobile numbers for one CRM lead or a filter selection of leads. Can spend workspace credits. Runs as the signed-in us…`
- `deals_create`: `Create one deal linked to its company and lead contacts, with owner, amount, pipeline stage, expected close date, next step and custom fiel…`
- `deals_list`: `Read paginated existing Deals by company, lead, owner, pipeline, stage, state, or literal name search. Archived Deals are excluded unless r…`
- `deals_update`: `Edit one active deal's fields, links, owner, amount, stage, next step or custom values. Deal amount is usually annualized contract value. A…`
- `get_profile`: `Return the currently linked Autotouch account profile.`
- `get_task`: `Read one task by its ID.`
- `leads_create`: `Create one lead and link it to a matching company when one exists. Writes to a connected third-party system. Runs as the signed-in user wit…`
- `leads_query`: `Read a page of leads that match a filter, search or selection, optionally with research values and a total count. Changes nothing in this w…`
- `leads_update`: `Update an existing lead's standard fields and contact details. Custom fields are set separately. Can reach people outside the workspace (a…`
- `list_research_tables`: `List Research Tables in the linked Autotouch workspace, with IDs to open. Use nextOffset to read more when hasMore is true; search matches…`
- `list_sequences`: `List sequences in the linked Autotouch workspace, with IDs to open. Optionally filter to a Research Table source. Page with nextOffset unti…`
- `lists_create`: `Start a list build of companies, people, jobs, local businesses, similar companies, similar people or LinkedIn post engagers, chosen by its…`
- `notes_create`: `Save one independent note linked to exact lead, company, or deal IDs. For daily research, create a new dated research_update in a journal,…`
- `open_research_tables`: `Open the existing Research Tables workspace beside the conversation.`
- `open_sequences`: `Open the existing Sequence Builder workspace beside the conversation.`
- `open_tasks`: `Open the existing Tasks workspace beside the conversation.`
- `query_table_rows`: `Read the rows that match explicit Research Table filters, using current column keys, with the exact matchedCount. Results are paginated; pr…`
- `query_tasks`: `Read a page of tasks that match a filter, search or sort, with a cursor for the next page.`
- `read_research_coverage`: `Read how far research has filled the given output columns for explicit row IDs. Counts cover every requested row, including missing, failed…`
- `read_table_column`: `Read exact saved column details, nested field catalogue, and model-safe configuration for explicit current column IDs or keys. Private sett…`
- `read_table_schema`: `Read the exact saved Research Table identity, current column keys, types, and nested field catalogue. Requires access to the linked organiz…`
- `read_table_synced_leads`: `Read the unique Lead IDs that Sync to Leads recorded for explicitly filtered source rows. Only those rows' current sync results count, not…`
- `research_table_create_table_from_rows`: `Create a new Research Table from an existing Research Table (snapshot scopes) or from caller-supplied rows with no source table (scope expl…`
- `research_table_enrich_and_score_execute`: `Start Enrich & Score on a table from a reviewed plan: it enriches the chosen rows and scores their fit in the background. The plan ID and v…`
- `research_table_enrich_and_score_preflight`: `Work out an Enrich & Score plan for a table without running it: the rows, the enrichment steps and the expected cost. The plan is not saved…`
- `research_table_jobs_add_to_sequence`: `Enroll the leads from a Research Table in an active sequence, which then emails or messages them on its schedule. The rows must already be…`
- `research_table_jobs_classify`: `Sort every row of a Research Table into your categories, or answer yes or no, from the row's existing values, and store the answer in a new…`
- `research_table_jobs_find_emails`: `Find a work email for each person in a Research Table and store it in an email column. It reads each row's LinkedIn URL, or name with compa…`
- `research_table_jobs_find_phones`: `Find a mobile phone number for each person in a Research Table and store it in a phone column. It reads each row's LinkedIn URL, email, or…`
- `research_table_jobs_fit_analysis`: `Score each company or person in a Research Table against the workspace's saved ideal customer profile and store the score in a fit column.…`
- `research_table_jobs_research`: `Answer one research prompt for every row of a Research Table and store the answers in a new column. Web mode searches the internet for each…`
- `research_table_jobs_sync_to_leads`: `Create or update a lead in your Leads list for each person in a Research Table, matching table columns to lead fields by their meaning. It…`
- `research_table_jobs_validate_emails`: `Check whether each email address in a Research Table column can receive mail, and store the result in a new column. It uses the table's ema…`
- `search_companies`: `Run a bounded semantic company search and return normalized company records without creating a list-build job or Research Table. Changes no…`
- `search_local_businesses`: `Immediate search, no list-build job. Find physical operating sites by activity and location, including factories, workshops, shops and bran…`
- `search_people`: `Find bounded professional-profile candidates for one company or a responsibility. Each person carries employment status at the target compa…`
- `sequences_enroll`: `Enroll exact CRM Lead IDs in a sequence; its LinkedIn connection steps send from the sender's connected account when AUTOMATED or create re…`
- `sequences_set_status`: `Set a sequence's status: activate it so it starts sending to enrolled leads, pause it, or archive it. Can reach people outside the workspac…`
- `sequences_stats`: `Read a sequence's enrollment and step statistics. Changes nothing in this workspace. Runs as the signed-in user with their Autotouch permis…`
- `signals_query`: `Query saved company/person signal observations with feed scope, text, type, time, company, category, promotion, job-ad, exact-topic and num…`
- `tasks_generate_draft`: `Write an AI draft of a task's message for review. Nothing is sent. Changes data in this workspace. Runs as the signed-in user with their Au…`
- `tasks_update`: `Update one task, for example its status, due date, assignee or content. Completing or skipping a task moves its sequence on, which can queu…`
- `view_research_table`: `Read a page of Research Table rows by table ID and open the existing table workspace. Cursor pages are incomplete until hasMore is false.`
- `view_sequence`: `Read a sequence and its saved draft, and open the existing sequence review pane. This does not publish, enroll, or activate it.`
- `view_tasks`: `Read the linked user's task queue and open the existing Tasks workspace with its Assist panel. Optionally scope it to a sequence or Researc…`

## Changes

- None observed since we started watching.

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://app.autotouch.ai/api/connected-apps/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
