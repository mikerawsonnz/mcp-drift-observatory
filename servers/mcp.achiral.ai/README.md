# mcp.achiral.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/mcp.achiral.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://mcp.achiral.ai/mcp` | 9 | [`045b540d6bbb`](bd00e463865bbf9e027f.json) | 2026-12-01 |

## Tools at `https://mcp.achiral.ai/mcp`

- `explain_memory`: `Inspect authenticated memory provenance, source evidence, activation metadata, and suppression state.`
- `get_active_insights`: `Get authenticated operational insights such as stalled work, pending approvals, owner gaps, and recurring bottlenecks.`
- `get_workflow_status`: `Get authenticated active workflows for tasks, approvals, deals, tickets, and projects.`
- `list_available_actions`: `List authenticated action types Chiro can request for an organization.`
- `recall_memory`: `Recall authenticated Achiral Memory API memories for an organization or allowed agent.`
- `reinforce_memory`: `Reinforce an authenticated Achiral Memory API memory that was useful.`
- `remember_memory`: `Write authenticated Achiral Memory API memory according to the organization write policy.`
- `request_action`: `Request that Chiro performs an authenticated action through the configured approval flow.`
- `search_knowledge_base`: `Search an authenticated organization knowledge base for relevant documents, policies, and information.`

## Changes

- None observed since we started watching.

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://mcp.achiral.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
