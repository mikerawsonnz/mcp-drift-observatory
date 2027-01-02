# mcp.achiral.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/mcp.achiral.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://mcp.achiral.ai/mcp` | 15 | [`b4d1d346a04b`](bd00e463865bbf9e027f.json) | 2027-01-02 |

## Tools at `https://mcp.achiral.ai/mcp`

- `dispute_memory`: `Record disagreement with a memory without destroying it, unlike a kill switch that removes it from recall immediately. Pass the collection…`
- `explain_memory`: `Show where a memory came from and how it stands, before you rely on it or cite it. Use it to answer "why do we believe this?" about one mem…`
- `get_active_insights`: `List the problems Achiral has detected in the team's work and not yet resolved or dismissed: stalled work, pending approvals, owner gaps, r…`
- `get_workflow_status`: `List the team's tracked workflows (tasks, approvals, deals, tickets and projects) built from its connected tools, most recent activity firs…`
- `list_available_actions`: `List every action type Chiro can carry out through request_action, such as send_email, create_task, post_slack_message or read_url. Call it…`
- `read_history_window`: `Read the passage a history ref names, with the events just before and after it from the same source, in order. Returns { status: "available…`
- `recall_memory`: `Recall what the team knows about a question from Chiro's shared memory. At team scope it searches knowledge entries together with decisions…`
- `reinforce_memory`: `Record an extra use of a memory, which strengthens it for later recalls. Searches and recalls already count one use for every memory they r…`
- `remember_memory`: `Save a fact, decision or note to Chiro's shared memory so the team (or one agent) can recall it later. Use it when something is worth keepi…`
- `request_action`: `Ask Chiro to carry out an action for the team, such as sending an email or creating a task. Actions can reach people and systems outside Ac…`
- `restore_memory`: `Bring a suppressed memory back into recall when it was suppressed by mistake. Use it with the id and collection of a suppressed memory; a m…`
- `retrieve_history`: `Find the passages in this environment's history that best match a cue. Through MCP that means the events your applications and connected to…`
- `search_knowledge_base`: `Search the team's knowledge base: the policies, processes, terminology and reference notes stored as team knowledge, including memories sav…`
- `suppress_memory`: `Stop a memory from being recalled when it is wrong, outdated or should not be used. Use it on a memory found by searching or recalling; to…`
- `update_insight`: `Record what the team did about one of its active insights. "acknowledged" keeps it listed and marks it as seen, "resolved" means the proble…`

## Changes

- 2027-01-02: [count changed, tool added](../../deltas/2027-01-02/bd00e463865bbf9e027f.json): `1 tool(s) added`
- 2026-12-28: [schema changed](../../deltas/2026-12-28/bd00e463865bbf9e027f.json): `3 field(s) changed`
- 2026-12-16: [description changed, schema changed](../../deltas/2026-12-16/bd00e463865bbf9e027f.json): `5 field(s) changed`
- 2026-12-14: [description changed, schema changed](../../deltas/2026-12-14/bd00e463865bbf9e027f.json): `6 field(s) changed`
- 2026-12-11: [count changed, description changed, tool added](../../deltas/2026-12-11/bd00e463865bbf9e027f.json): `2 tool(s) added; 1 field(s) changed`
- 2026-12-10: [annotation changed, count changed, description changed, schema changed, tool added](../../deltas/2026-12-10/bd00e463865bbf9e027f.json): `2 tool(s) added; 31 field(s) changed`
- 2026-12-04: [description changed](../../deltas/2026-12-04/bd00e463865bbf9e027f.json): `1 field(s) changed`
- 2026-12-03: [annotation changed, count changed, description changed, schema changed, tool added](../../deltas/2026-12-03/bd00e463865bbf9e027f.json): `1 tool(s) added; 18 field(s) changed`
- 2026-12-02: [description changed, schema changed](../../deltas/2026-12-02/bd00e463865bbf9e027f.json): `40 field(s) changed; signals: imperative_language_introduced, length_more_than_doubled, url_introduced` **(notable)**

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://mcp.achiral.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
