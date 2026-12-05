# arabickeyboard.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/arabickeyboard.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://arabickeyboard.ai/mcp` | 2 | [`10db3848f83b`](9e6c7f4e52474f114ac3.json) | 2026-12-05 |

## Tools at `https://arabickeyboard.ai/mcp`

- `render_arabic_handwriting`: `Animates Arabic text as handwriting: in a widget, a blue ballpoint pen writes it stroke by stroke, with pause and replay and a PNG or anima…`
- `write_name_in_arabic`: `Writes a first name or full name in Arabic script and shows it in six Arabic calligraphy styles (Naskh, Ruqʿah, Kufi, Modern, Bold display,…`

## Changes

- 2026-12-05: [count changed, tool added](../../deltas/2026-12-05/9e6c7f4e52474f114ac3.json): `1 tool(s) added`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://arabickeyboard.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
