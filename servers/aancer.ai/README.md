# aancer.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/aancer.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://aancer.ai/mcp` | 7 | [`8e9c0d0db2c1`](a2729afc270f8567109a.json) | 2026-12-08 |

## Tools at `https://aancer.ai/mcp`

- `get_docs`: `Returns the full developer documentation page for one extension type as Markdown: fields, examples, install steps, common errors and limits…`
- `get_example`: `Returns a complete, working example pack for an extension type: manifest.json and every content file. Omit name to list the examples for th…`
- `get_reference`: `Returns reference material beyond the per-type docs: the theme token-to-UI map, the WCAG contrast pairs, the English locale keys a locale p…`
- `get_schema`: `Returns the JSON Schema (draft 2020-12) for a pack manifest or an item spec.`
- `list_extension_types`: `Lists every kind of AANCER extension you can build, with the pack item kinds, the schema name, the docs URL and the available examples.`
- `search_docs`: `Finds sections in the AANCER developer docs that mention a word or phrase, e.g. an error message or a field name.`
- `validate_pack`: `Checks a pack before signing: the manifest against the pack schema, every item spec against its type schema, references between the manifes…`

## Changes

- None observed since we started watching.

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://aancer.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
