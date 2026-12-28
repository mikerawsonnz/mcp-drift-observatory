# api.anytutor.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/api.anytutor.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://api.anytutor.ai/mcp` | 7 | [`ea8044e418f8`](ea2bdbb332f2db014028.json) | 2026-12-28 |

## Tools at `https://api.anytutor.ai/mcp`

- `ask_teacher`: `Ask the teacher of an ANYTUTOR course a question; the answer is grounded in that course's material and the teacher's own way of teaching. U…`
- `buy`: `Create a payment link for an ANYTUTOR course (subscribe to its teacher) or a membership plan. Needs the user's own API key in the MCP conne…`
- `find_courses`: `Find online courses and real teachers on ANYTUTOR (anytutor.ai) for what someone wants to learn, in any language — e.g. 'law of attraction'…`
- `get_course`: `Get details and the lesson list of one ANYTUTOR course by its URL or course key.`
- `list_plans`: `List ANYTUTOR membership plans (prices in USD, credits per month). Official courses are included in membership.`
- `my_account`: `Show the connected user's ANYTUTOR account: email, credits left, membership plan. Needs the user's API key.`
- `read_lesson`: `Read the textbook text of one lesson of an ANYTUTOR course (free lessons only; locked lessons return a subscribe link).`

## Changes

- None observed since we started watching.

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://api.anytutor.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
