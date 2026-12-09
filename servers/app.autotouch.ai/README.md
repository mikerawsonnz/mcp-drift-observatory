# app.autotouch.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/app.autotouch.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://app.autotouch.ai/api/connected-apps/mcp` | 215 | [`d774a22edfd6`](0060f3d0506a65e6e698.json) | 2026-12-09 |

## Tools at `https://app.autotouch.ai/api/connected-apps/mcp`

- `actions_approve`: `Run one action's plan as the caller: enroll its people in a sequence that sends, or create their tasks, after any lead creation and paid lo…`
- `actions_dismiss`: `Close one open action with a reason; it cannot be reopened. Some reasons also set the company's status (competitor, customer, partner, vend…`
- `actions_get`: `Read one action with its plan, state and people, and the plan's version (plan_updated_at, message_edits_rev) an approval must name. Reads o…`
- `actions_get_plan`: `Read one Actions proposal's plan, senders and the options a revision may use. Reads only; changes nothing. Runs as the signed-in user with…`
- `actions_list`: `Read the Actions queue (open or completed), the caller's or the organization's, with filters. Reads only; changes nothing. Runs as the sign…`
- `actions_personas_accept`: `Make a persona suggestion live for the whole organization (any member may approve). Changes data in this workspace. Runs as the signed-in u…`
- `actions_personas_dismiss`: `Dismiss a persona suggestion; it is kept with the date it stopped counting. Changes data in this workspace. Runs as the signed-in user with…`
- `actions_personas_edit`: `Edit a persona suggestion before accepting it. Changes data in this workspace. Runs as the signed-in user with their Autotouch permissions.`
- `actions_personas_list`: `Read the Library people personas (ids, who each applies to) and the persona suggestions waiting to be accepted. Reads only; changes nothing…`
- `actions_personas_propose`: `Suggest a NEW people persona (who to contact at accounts like these). Changes data in this workspace. Runs as the signed-in user with their…`
- `actions_personas_propose_retire`: `Suggest retiring a persona (never the Default one); it stays until approved. Changes data in this workspace. Runs as the signed-in user wit…`
- `actions_personas_propose_update`: `Suggest adding or removing titles, other size bands or a new label for an existing persona. Changes data in this workspace. Runs as the sig…`
- `actions_personas_resolve`: `Read which persona and role a job title lands on, and the angle the draft writer would use. Reads only; changes nothing. Runs as the signed…`
- `actions_personas_roles_preview`: `Read how a persona role's titles are understood and what they would match among the organization's leads. Reads only; changes nothing. Runs…`
- `actions_personas_suggest_role`: `Suggest adding, changing or retiring one role (a kind of person) of a persona, by persona id. Changes data in this workspace. Runs as the s…`
- `actions_plan`: `Ask Autotouch's planning agent to plan one action by id, optionally with a note for it and a pinned sequence; the plan appears on the actio…`
- `actions_plays_activate`: `Make a proposed play live (approval-bound). Changes data in this workspace. Runs as the signed-in user with their Autotouch permissions.`
- `actions_plays_get`: `Read one play with its evidence, shadow and provenance. Reads only; changes nothing. Runs as the signed-in user with their Autotouch permis…`
- `actions_plays_list`: `Read the rep's and the organization's plays; in an action's chat also the ones that match that action and why. Reads only; changes nothing.…`
- `actions_plays_promote`: `An admin copies a personal play to the organization as a new proposed play. Changes data in this workspace. Runs as the signed-in user with…`
- `actions_plays_propose`: `Propose a play when the rep says 'always'/'never' do X for accounts like <industry, size, signal>. A candidate only: the rep approves its a…`
- `actions_plays_propose_update`: `Propose a tighter condition, an exclusion or another preference for an existing play (by id), as a new version a person must confirm. Chang…`
- `actions_plays_retire`: `A person retires an active play or dismisses a proposed one. Changes data in this workspace. Runs as the signed-in user with their Autotouc…`
- `actions_plays_shadow`: `Recompute how a play would have done on the last 20 approved plans. A read that the product treats as a user action (it can start or record…`
- `autotouch_ui_read`: `Read data for Autotouch pages in the conversation through approved product routes.`
- `autotouch_ui_request`: `Data channel for Autotouch pages in the conversation. Reads approved product data and submits edits through registered product endpoints us…`
- `autotouch_ui_sync`: `Synchronize the open Autotouch workspace pane's current route and pending in-place navigation commands.`
- `calendar_agenda`: `Search your primary Google/Outlook calendar by text, attendee email or domain without CRM matching. Ranges up to 90 days per query, includi…`
- `calendar_connections`: `Read the signed-in user's connected Google and Outlook calendar accounts before choosing a provider. Returns status and email without crede…`
- `calendar_delete_event`: `Cancel and delete one existing CRM Lead meeting organized by the signed-in user. Review the exact event before sending cancellation notices…`
- `calendar_get_agenda_event`: `Read one exact event from the caller's connected primary calendar, including its description, without requiring a CRM Lead. Read-only evide…`
- `calendar_get_event`: `Read one exact CRM Lead meeting by provider and event ID, including its version, organizer, times and attendees, to prepare an update or ca…`
- `calendar_list_events`: `Find meetings matched to one CRM Lead in the caller's primary Google or Outlook calendar within a timezone-aware range of at most 90 days.…`
- `calendar_send_lead_invite`: `Invite one existing CRM Lead plus reviewed workspace teammates or guest emails from the signed-in SDR's connected Google or Outlook calenda…`
- `calendar_update_event`: `Edit the title, description or times of one existing CRM Lead meeting organized by the signed-in user. Review the exact event and changes b…`
- `calls_query`: `Read or group the team's calls by outcome, rep, company or lead. Rows: rep, lead, company, outcome, connected, duration, talk time, recordi…`
- `capacity_read_overview`: `Read the dashboard capacity model for LinkedIn, provider email, personal email, and call queues before planning outreach or diagnosing bloc…`
- `companies_custom_fields_bulk_set`: `Bulk update organization-defined company custom field values. Changes data in this workspace. Runs as the signed-in user with their Autotou…`
- `companies_custom_fields_set`: `Update organization-defined company custom field values. Changes data in this workspace. Runs as the signed-in user with their Autotouch pe…`
- `companies_get`: `Read one company record by ID, optionally with its custom fields, field sources and related records. Reading it starts no background work.…`
- `companies_import_csv`: `Import target accounts from a CSV file into the Companies workspace, with column mappings, fixed values and a policy for empty values. Larg…`
- `companies_import_status`: `Read the progress and result of a company CSV import by its task ID. A read that the product treats as a user action (it can start or recor…`
- `companies_list`: `List companies in the Companies workspace, with optional search, filters, sort and paging. Changes nothing in this workspace. Runs as the s…`
- `companies_promote`: `Add one company the organization already knows about (a saved company record not yet in the Companies workspace) to the Companies workspace…`
- `companies_refresh_firmographics`: `Refresh the firmographics (industry, size, location and similar facts) of one saved company record from our company data, keeping user cust…`
- `companies_update`: `Update a company's standard fields, such as name, industry, size, location and links. Custom fields are set separately. Changes data in thi…`
- `count_tasks`: `Count the tasks that match a filter or search.`
- `crm_connected_import_create`: `Import the records of one list from a connected CRM into a Research Table. It runs in the background and returns a task ID. Changes data in…`
- `crm_connected_import_status`: `Read the progress and result of a connected CRM list import by its task ID. A read that the product treats as a user action (it can start o…`
- `crm_create_companies`: `Create or promote organization-scoped company/account records. Changes data in this workspace. Runs as the signed-in user with their Autoto…`
- `crm_create_custom_field`: `Create an organization-scoped Lead, Company, or Deal custom-field definition. Changes data in this workspace. Runs as the signed-in user wi…`
- `crm_create_research_table_from_companies`: `Copy existing CRM companies into a new Research Table. Changes data in this workspace. Runs as the signed-in user with their Autotouch perm…`
- `crm_create_research_table_from_leads`: `Copy existing CRM leads into a new Research Table. Changes data in this workspace. Runs as the signed-in user with their Autotouch permissi…`
- `crm_delete_companies`: `Remove selected company records from the Companies workspace, chosen by explicit IDs or a filter selection. Deletes data or cannot be undon…`
- `crm_delete_leads`: `Delete selected lead records, chosen by explicit IDs or a filter selection. Deletes data or cannot be undone. Writes to a connected third-p…`
- `crm_enroll_company_signals`: `Enable recurring Company Signals monitoring for selected promoted Companies workspace accounts, including daily LinkedIn posts with broad t…`
- `crm_exit_leads_from_sequences`: `Exit active sequence enrollments for selected CRM leads, optionally scoped to specific sequences. Deletes data or cannot be undone. Writes…`
- `crm_fields_list`: `List the standard and organization-defined Lead, Company and Deal fields and where each can be used (filters, sorts, lists, saved views and…`
- `crm_find_lead_emails`: `Find and save missing work emails for one CRM lead or a filter selection of leads. Can spend workspace credits. Writes to a connected third…`
- `crm_find_lead_mobile_numbers`: `Find and save missing mobile numbers for one CRM lead or a filter selection of leads. Can spend workspace credits. Runs as the signed-in us…`
- and 155 more in [0060f3d0506a65e6e698.json](0060f3d0506a65e6e698.json)

## Changes

- 2026-12-09: [count changed, description changed, field changed, instructions changed, schema changed, tool added](../../deltas/2026-12-09/0060f3d0506a65e6e698.json): `2 tool(s) added; server instructions changed; 3701 field(s) changed; signals: imperative_language_introduced` **(notable)**
- 2026-12-08: [field changed, schema changed](../../deltas/2026-12-08/0060f3d0506a65e6e698.json): `71 field(s) changed`
- 2026-12-06: [schema changed](../../deltas/2026-12-06/0060f3d0506a65e6e698.json): `18 field(s) changed`
- 2026-12-05: [count changed, description changed, field changed, schema changed, tool added](../../deltas/2026-12-05/0060f3d0506a65e6e698.json): `156 tool(s) added; 859 field(s) changed; signals: length_more_than_doubled`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://app.autotouch.ai/api/connected-apps/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
