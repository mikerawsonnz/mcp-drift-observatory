# share.anysoft.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/share.anysoft.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://share.anysoft.ai/mcp` | 12 | [`c22a6eecea45`](f412367e14dd9920cd56.json) | 2026-12-12 |

## Tools at `https://share.anysoft.ai/mcp`

- `add_document_to_data_room`: `Adds an existing document to an existing data room and folder. If the document is already in the room, its current folder is kept. Current…`
- `complete_document_upload`: `Confirms that the original bytes were uploaded to a reserved upload, queues conversion, and applies any reserved data room placement, which…`
- `create_share_link`: `Creates a persistent recipient link for exactly one document or data room. New links require a verified email and have downloads off by def…`
- `get_connection`: `Returns the connected AnyShare organization (id and name), the permissions granted to this connection, the maximum upload size, and billing…`
- `get_data_room`: `Lists the documents and folders in one existing data room.`
- `get_document`: `Returns metadata and processing status for one existing document. Does not open the shared viewer or count a view.`
- `get_document_analytics`: `Returns recorded engagement for exactly one document, share link or data room: an aggregate summary by default, or visit and page detail wi…`
- `get_upload_status`: `Returns the current processing status (uploading, queued, processing, ready or failed) of an upload created through this connection.`
- `list_data_rooms`: `Searches existing data rooms by name in the connected organization and returns them with their folder names. Results are paginated; a next_…`
- `list_documents`: `Searches document names in the connected organization and returns matching documents. Results are paginated; a next_cursor value is returne…`
- `request_document_upload`: `Reserves an upload of one original document up to 100 MB in a supported format (PDF, Word, presentation, spreadsheet or OpenDocument). Retu…`
- `upload_document`: `Imports the original bytes of a user-provided file from its temporary download_url into the connected organization and queues conversion. R…`

## Changes

- 2026-12-12: [annotation changed, description changed, instructions changed, schema changed](../../deltas/2026-12-12/f412367e14dd9920cd56.json): `server instructions changed; 74 field(s) changed; signals: length_more_than_doubled`
- 2026-12-11: [description changed, instructions changed](../../deltas/2026-12-11/f412367e14dd9920cd56.json): `server instructions changed; 3 field(s) changed`
- 2026-12-05: [schema changed](../../deltas/2026-12-05/f412367e14dd9920cd56.json): `8 field(s) changed`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://share.anysoft.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
