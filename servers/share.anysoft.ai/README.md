# share.anysoft.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/share.anysoft.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://share.anysoft.ai/mcp` | 12 | [`81b2ae45f60e`](f412367e14dd9920cd56.json) | 2026-12-05 |

## Tools at `https://share.anysoft.ai/mcp`

- `add_document_to_data_room`: `Add an existing document to an existing data room and folder. If already present, preserve its current folder. Existing room recipients may…`
- `complete_document_upload`: `Confirm the bytes have been uploaded, queue conversion and apply reserved room placement, exposing content to existing room recipients. Saf…`
- `create_share_link`: `Create a persistent recipient link for exactly one document or data room. Verified email on and downloads off by default. Set weaker access…`
- `get_connection`: `Check the connected organization, permissions, upload limit and billing access. Explain the returned billing state, reason and dates when a…`
- `get_data_room`: `List the documents and folders in one existing data room.`
- `get_document`: `Read metadata and processing status for an existing document. Does not open the shared viewer or count a view.`
- `get_document_analytics`: `Read aggregate recorded engagement for exactly one document_id, share_link_id or room_id. Use share_link_id for a recipient link; the host…`
- `get_upload_status`: `Read the status of an upload initiated by this connection. Check again in a few seconds while queued or processing.`
- `list_data_rooms`: `Search existing data rooms and their folder names in the connected organization.`
- `list_documents`: `Search document names in the connected organization. Results are paginated; use next_cursor for subsequent pages.`
- `request_document_upload`: `Reserve a document up to 100 MB. Returns a signed URL for PUT of original file bytes, plus a user upload page if your client cannot transfe…`
- `upload_document`: `Import the original bytes of a user-provided file using its temporary download_url. Use a stable file_id and idempotency_key for retries. I…`

## Changes

- 2026-12-05: [schema changed](../../deltas/2026-12-05/f412367e14dd9920cd56.json): `8 field(s) changed`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://share.anysoft.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
