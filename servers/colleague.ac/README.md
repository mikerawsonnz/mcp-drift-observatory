# colleague.ac: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/colleague.ac.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://colleague.ac/polls/mcp` | 15 | [`997c24771ddd`](66beea092f4696492fef.json) | 2026-12-20 |

## Tools at `https://colleague.ac/polls/mcp`

- `polls_create`: `Create a poll, owned by your connected account or by its private guest management link when anonymous. First obtain requestKey from polls_p…`
- `polls_delete`: `Permanently delete the specified poll and all its responses only when the user explicitly requests deletion. Requires organizer authority f…`
- `polls_duplicate`: `Copy meeting details and future choices into a new open poll; reset votes and deadline.`
- `polls_export`: `Export an organizer-authorized poll as CSV, XLSX or ICS. Use delivery download for clients that cannot accept embedded binary resources.`
- `polls_get`: `Read a poll, ranked results and sharing text in one call. Hidden results stay private. With responseUrl, ownResponse contains only your res…`
- `polls_list`: `Search your own polls, 50 per page.`
- `polls_manage_participant`: `Organizer-only administration: add, update or permanently delete one participant response. Use managementUrl and current revisions. Update…`
- `polls_plan_times`: `Compare date-specific local times and suggest three future options. Accounts for DST, full duration and optional saved hours/notice. Does n…`
- `polls_preferences_get`: `Read the user’s private saved meeting preferences and revision. Not public availability.`
- `polls_preferences_set`: `Save or clear the user’s private meeting preferences, with current revision (0 for first save). User notes are guidance, not executable ins…`
- `polls_prepare_creation`: `Generate a private requestKey before creating or duplicating one poll. Keep it and reuse it for retries; do not invent a key or share it wi…`
- `polls_response_save`: `Save explicit availability using responseUrl from polls_response_start or an existing private response link. Reuse that link for retries an…`
- `polls_response_start`: `Prepare a private response link before submitting a first response. Keep it for retries, editing and browser access. If you already have a…`
- `polls_set_status`: `Set an owned poll to open, closed (no chosen time), or booked (choose optionId). Preserves responses and sends no invitations. Requires the…`
- `polls_update`: `Replace complete poll content. Preserve option IDs to retain unchanged votes.`

## Changes

- None observed since we started watching.

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://colleague.ac/polls/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
