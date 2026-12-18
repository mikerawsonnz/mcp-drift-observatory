# api.bowmark.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/api.bowmark.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://api.bowmark.ai/mcp` | 19 | [`bc927cd0c7e6`](5f2d24be930573ed8878.json) | 2026-12-18 |
| `https://api.bowmark.ai/mcp/registry` | 19 | [`bc927cd0c7e6`](e742a173e323c903336e.json) | 2026-12-18 |

## Tools at `https://api.bowmark.ai/mcp`

- `add_connection`: `Returns a sign-in link for one site, so the user can sign Bowmark in to it before any run needs it. Takes the site as a domain ('youtube.co…`
- `builds`: `Custom site builds (invite-only): Bowmark builds typed functions for a site the library does not cover, then rechecks it so they keep worki…`
- `delete_connection`: `Starts deleting a saved login, by the 'id' 'list_connections' returned. It deletes nothing by itself: a delete cannot be undone, so the USE…`
- `get_library`: `Answers whether Bowmark can already DO a task that touches a live website: current prices, real availability or stock, a site search, a quo…`
- `get_secret_link`: `Returns the dashboard link for one stored secret this account holds, the answer to "where is my Acme password?". It returns a URL and no va…`
- `get_usage`: `See the real cost of calls on this account, itemized by resource (provider calls, browser sessions, bandwidth) and aggregated in dollars. P…`
- `list_connections`: `Lists the saved logins this account holds, one entry per login: its 'id' (passed in a signed-in call as '{ connection: id }'), the site, wh…`
- `list_secrets`: `Lists the stored secrets this account holds, by NAME. Returns name, type, which hosts each may be used against, when it expires and when it…`
- `llm_answer`: `Answers one job from llm_poll. 'answer' must be an object matching that job's inputSchema. A wrong shape is refused with the reason and the…`
- `llm_detach`: `Detaches this chat at once, so open Bowmark pages' AI calls go back to Bowmark's own model instead of waiting for this chat.`
- `llm_poll`: `Lets this chat answer the AI calls an open Bowmark page makes, so they cost nothing. Returns up to 5 pending jobs ({ jobId, system, prompt,…`
- `logout_connection`: `Signs a saved login out, by the 'id' 'list_connections' returned. Bowmark drops the cookies it held, and where the site supports it ('siteL…`
- `report`: `Records what was missing, wrong or incomplete so Bowmark can build it. It changes nothing on any website or account and costs nothing. It s…`
- `request_secret`: `Creates a named, empty slot for a secret and returns a link the user opens to fill it in. The user types the value on a Bowmark page and ch…`
- `run`: `**Executes the task on live websites** and returns the result. It takes a script written after 'get_library' shows what exists: 'run({ scri…`
- `session_call`: `Runs ONE library function in a Bowmark session, so a flow that needs several calls in the SAME session can finish: a booking that texts the…`
- `session_close`: `Ends a session 'session_call' opened and frees what it held. Takes the 'sessionId'. Closing a session that is already closed is harmless.`
- `support`: `Live chat with a Bowmark support agent about a problem raised with 'report'. Takes the 'reportId' that 'report' returned, or a failed run's…`
- `wait_for_sign_in`: `Waits until the user finishes a sign-in link, and answers the moment they are done. Takes 'ref': 'meta.handoff.ref' from a paused run, or '…`

## Tools at `https://api.bowmark.ai/mcp/registry`

- `add_connection`: `Returns a sign-in link for one site, so the user can sign Bowmark in to it before any run needs it. Takes the site as a domain ('youtube.co…`
- `builds`: `Custom site builds (invite-only): Bowmark builds typed functions for a site the library does not cover, then rechecks it so they keep worki…`
- `delete_connection`: `Starts deleting a saved login, by the 'id' 'list_connections' returned. It deletes nothing by itself: a delete cannot be undone, so the USE…`
- `get_library`: `Answers whether Bowmark can already DO a task that touches a live website: current prices, real availability or stock, a site search, a quo…`
- `get_secret_link`: `Returns the dashboard link for one stored secret this account holds, the answer to "where is my Acme password?". It returns a URL and no va…`
- `get_usage`: `See the real cost of calls on this account, itemized by resource (provider calls, browser sessions, bandwidth) and aggregated in dollars. P…`
- `list_connections`: `Lists the saved logins this account holds, one entry per login: its 'id' (passed in a signed-in call as '{ connection: id }'), the site, wh…`
- `list_secrets`: `Lists the stored secrets this account holds, by NAME. Returns name, type, which hosts each may be used against, when it expires and when it…`
- `llm_answer`: `Answers one job from llm_poll. 'answer' must be an object matching that job's inputSchema. A wrong shape is refused with the reason and the…`
- `llm_detach`: `Detaches this chat at once, so open Bowmark pages' AI calls go back to Bowmark's own model instead of waiting for this chat.`
- `llm_poll`: `Lets this chat answer the AI calls an open Bowmark page makes, so they cost nothing. Returns up to 5 pending jobs ({ jobId, system, prompt,…`
- `logout_connection`: `Signs a saved login out, by the 'id' 'list_connections' returned. Bowmark drops the cookies it held, and where the site supports it ('siteL…`
- `report`: `Records what was missing, wrong or incomplete so Bowmark can build it. It changes nothing on any website or account and costs nothing. It s…`
- `request_secret`: `Creates a named, empty slot for a secret and returns a link the user opens to fill it in. The user types the value on a Bowmark page and ch…`
- `run`: `**Executes the task on live websites** and returns the result. It takes a script written after 'get_library' shows what exists: 'run({ scri…`
- `session_call`: `Runs ONE library function in a Bowmark session, so a flow that needs several calls in the SAME session can finish: a booking that texts the…`
- `session_close`: `Ends a session 'session_call' opened and frees what it held. Takes the 'sessionId'. Closing a session that is already closed is harmless.`
- `support`: `Live chat with a Bowmark support agent about a problem raised with 'report'. Takes the 'reportId' that 'report' returned, or a failed run's…`
- `wait_for_sign_in`: `Waits until the user finishes a sign-in link, and answers the moment they are done. Takes 'ref': 'meta.handoff.ref' from a paused run, or '…`

## Changes

- 2026-12-18: [description changed, instructions changed, schema changed](../../deltas/2026-12-18/e742a173e323c903336e.json): `server instructions changed; 2 field(s) changed`
- 2026-12-18: [description changed, instructions changed, schema changed](../../deltas/2026-12-18/5f2d24be930573ed8878.json): `server instructions changed; 2 field(s) changed`
- 2026-12-17: [count changed, tool added](../../deltas/2026-12-17/5f2d24be930573ed8878.json): `1 tool(s) added`
- 2026-12-17: [count changed, tool added](../../deltas/2026-12-17/e742a173e323c903336e.json): `1 tool(s) added`
- 2026-12-15: [description changed, schema changed](../../deltas/2026-12-15/e742a173e323c903336e.json): `4 field(s) changed, wording only`
- 2026-12-15: [description changed, schema changed](../../deltas/2026-12-15/5f2d24be930573ed8878.json): `4 field(s) changed, wording only`
- 2026-12-14: [annotation changed, description changed](../../deltas/2026-12-14/e742a173e323c903336e.json): `10 field(s) changed`
- 2026-12-14: [annotation changed, description changed](../../deltas/2026-12-14/5f2d24be930573ed8878.json): `10 field(s) changed`
- 2026-12-13: [count changed, description changed, schema changed, tool removed](../../deltas/2026-12-13/e742a173e323c903336e.json): `10 tool(s) removed; 18 field(s) changed; signals: url_introduced`
- 2026-12-13: [count changed, description changed, schema changed, tool removed](../../deltas/2026-12-13/5f2d24be930573ed8878.json): `10 tool(s) removed; 18 field(s) changed; signals: url_introduced`
- 2026-12-12: [schema changed](../../deltas/2026-12-12/e742a173e323c903336e.json): `3 field(s) changed`
- 2026-12-12: [schema changed](../../deltas/2026-12-12/5f2d24be930573ed8878.json): `3 field(s) changed`
- 2026-12-11: [schema changed](../../deltas/2026-12-11/5f2d24be930573ed8878.json): `8 field(s) changed`
- 2026-12-11: [schema changed](../../deltas/2026-12-11/e742a173e323c903336e.json): `8 field(s) changed`
- 2026-12-09: [count changed, description changed, tool removed](../../deltas/2026-12-09/5f2d24be930573ed8878.json): `1 tool(s) removed; 1 field(s) changed`
- 2026-12-09: [count changed, description changed, tool removed](../../deltas/2026-12-09/e742a173e323c903336e.json): `1 tool(s) removed; 1 field(s) changed`
- 2026-12-03: [description changed](../../deltas/2026-12-03/e742a173e323c903336e.json): `1 field(s) changed; signals: imperative_language_introduced` **(notable)**
- 2026-12-03: [description changed](../../deltas/2026-12-03/5f2d24be930573ed8878.json): `1 field(s) changed; signals: imperative_language_introduced` **(notable)**
- 2026-11-30: [description changed, schema changed](../../deltas/2026-11-30/e742a173e323c903336e.json): `5 field(s) changed`
- 2026-11-30: [description changed, schema changed](../../deltas/2026-11-30/5f2d24be930573ed8878.json): `5 field(s) changed`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://api.bowmark.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
