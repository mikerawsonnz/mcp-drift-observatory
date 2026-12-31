# api.artistik.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/api.artistik.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://api.artistik.ai/mcp` | 9 | [`95e335cf00ae`](c5becf1e868eb716d06e.json) | 2026-12-31 |

## Tools at `https://api.artistik.ai/mcp`

- `browse_gallery`: `Pieces their makers chose to show in Artistik's public gallery: title, format and a link to the public page where it can be read, watched o…`
- `cancel_piece`: `Stop a piece that is still being made. What it has already used stays charged and it cannot be resumed, so confirm with the person first. A…`
- `create_piece`: `Start making a piece in the person's Artistik account from a brief. This SPENDS THEIR CREDIT, so it takes two calls. 1. Call it with confir…`
- `describe_format`: `The options one format takes — each field, its allowed values and its default — and what the description (the brief) should contain. Use it…`
- `estimate_cost`: `Estimate, in US dollars, what one piece would cost to make with the given format, options and quality. The estimate is deliberately set at…`
- `get_piece`: `One piece by id: its status and current phase, what it has cost, the question it is waiting on (with the options to answer it) and, when it…`
- `list_formats`: `List the 16 kinds of piece Artistik can make from a brief: books (fiction or non-fiction), audiobooks, podcasts, screenplays, graphic novel…`
- `list_pieces`: `List the pieces in the signed-in person's Artistik account, newest first: each one's id, format, status (queued, running, waiting_for_user,…`
- `reply_to_piece`: `Answer the question a piece is waiting on (status waiting_for_user): pass the key of one of its options, a written answer, or both. get_pie…`

## Changes

- 2026-12-31: [annotation changed](../../deltas/2026-12-31/c5becf1e868eb716d06e.json): `2 field(s) changed`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://api.artistik.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
