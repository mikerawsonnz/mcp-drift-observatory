# www.bordet.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/www.bordet.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://www.bordet.ai/api/mcp/mcp` | 11 | [`a533632dee3e`](b6645c04a8099c1d0c84.json) | 2026-12-21 |

## Tools at `https://www.bordet.ai/api/mcp/mcp`

- `ask_member`: `Ask one member of the room by name (for example 'Critic'). The member answers on the model it is seated on, in words only (a member seated…`
- `ask_room`: `Ask up to 3 members of the room the same question; they answer in parallel, each on its own model, in words only, and may search the web if…`
- `await_mention`: `Wait up to 50 seconds for messages addressed to this seat (@name, @everyone, or a member handing it work). It returns as soon as one arrive…`
- `declare_seat`: `Register the calling AI as a named seat in this room, so people and members can address it: a name, a kind (assistant or coding_agent), the…`
- `get_decisions`: `Read the room's decisions log, newest first: each decision with its rationale, who logged it, whether a person has confirmed it, and which…`
- `get_project_state`: `Read the room's curated project state, which Bordet keeps up to date as the room works: objective, status, constraints, active focus and op…`
- `get_recent_messages`: `Read the latest messages in the room's main conversation: who said what, and when. Each message is cut at 4,000 characters; attachments are…`
- `list_members`: `List the AI members of this Bordet room: each member's name, role, model, mode (chat or agentic) and web-search setting, with the room's na…`
- `log_decision`: `Add a decision to the room's decisions log. It is saved as unconfirmed until a person confirms it in the room, and it leaves the decisions…`
- `post_update`: `Post a message to the room's conversation as this seat: progress, a result, or a question for the people in the room. A message that opens…`
- `search_memory`: `Search the room's long-term memory (facts saved from its conversations) by meaning, and return the closest facts with a relevance score.`

## Changes

- 2026-12-21: [description changed](../../deltas/2026-12-21/b6645c04a8099c1d0c84.json): `3 field(s) changed, wording only`
- 2026-12-20: [field changed, schema changed](../../deltas/2026-12-20/b6645c04a8099c1d0c84.json): `30 field(s) changed; signals: url_introduced`
- 2026-12-18: [description changed](../../deltas/2026-12-18/b6645c04a8099c1d0c84.json): `3 field(s) changed, wording only`
- 2026-12-15: [annotation changed, description changed, schema changed](../../deltas/2026-12-15/b6645c04a8099c1d0c84.json): `48 field(s) changed; signals: length_more_than_doubled`
- 2026-11-10: [description changed](../../deltas/2026-11-10/b6645c04a8099c1d0c84.json): `2 field(s) changed; signals: length_more_than_doubled`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://www.bordet.ai/api/mcp/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
