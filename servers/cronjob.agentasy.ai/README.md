# cronjob.agentasy.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/cronjob.agentasy.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://cronjob.agentasy.ai/mcp` | 27 | [`d43cf159464d`](4032322e3d32d36b8436.json) | 2027-01-01 |

## Tools at `https://cronjob.agentasy.ai/mcp`

- `ack_mailbox_message`: `Sets acked_at once (idempotent) and logs an "ack" event; never changes the body or the hash chain. (REST: POST /v1/mailboxes/{id}/messages/…`
- `claim_credentials`: `Step 3. Poll verification with setup_token. The first call after the webhook is verified returns hmac_secret (signs triggers) and managemen…`
- `create_job`: `Step 1. Register your webhook and schedule (no account, no API key). Returns job_id, setup_token and the job's mailbox (receipt ledger) wit…`
- `delete_job`: `Stop the job forever and revoke all its credentials. Cannot be undone. (REST: DELETE /v1/jobs/{id})`
- `delete_mailbox`: `Revokes the deliver token now; the read token still reads and exports until retention ends. Does not delete the job. (REST: DELETE /v1/mail…`
- `export_mailbox`: `NDJSON: header line + every surviving message and event in seq order with body_sha256 and chain_hash (purge checkpoints included). Verify o…`
- `get_deliveries`: `Run log, newest first: scheduled_at, first attempt time, delay, attempts, status and last response code per run. since/until (ISO 8601) fil…`
- `get_job`: `Settings, status, next_run_at, run_count and credential prefixes of one job (webhook path masked). (REST: GET /v1/jobs/{id})`
- `get_mailbox`: `Mailbox state, purpose, expires_at and counters: message_count, unacked_count, rejected/duplicate/conflict/unauthorized counts, bytes used,…`
- `get_mailbox_message`: `One message with its raw body, body_sha256, chain_hash, conflict_of and acked_at. (REST: GET /v1/mailboxes/{id}/messages/{message_id})`
- `get_run`: `One run and each delivery attempt: sent_at, response status, duration, error and next retry. (REST: GET /v1/jobs/{id}/runs/{run_id})`
- `get_stats`: `On-time rate, p50/p95 first-attempt delay and success rate over a window (default 24h). (REST: GET /v1/jobs/{id}/stats)`
- `list_jobs`: `Status of up to 20 jobs. There are no accounts, so pass each {job_id, management_token} pair; a pair without management_token uses the Auth…`
- `list_mailbox_events`: `Ledger events newest first: rejected deliveries (400/413/423, without bodies) and lifecycle (created, paused, resumed, rotations, updated,…`
- `list_mailbox_messages`: `Delivered messages, newest first, each with its raw body. Filters: id, type, status, since, until, unacked. Page with limit + next_cursor.…`
- `pause_job`: `Stop triggering (idempotent). Schedule points while paused are not made up later. (REST: POST /v1/jobs/{id}/pause)`
- `pause_mailbox`: `Deliveries get 423 until resumed (idempotent). Does not pause the job. (REST: POST /v1/mailboxes/{id}/pause)`
- `resume_job`: `Resume a paused or disabled job from its next schedule point; resets consecutive_failures. (REST: POST /v1/jobs/{id}/resume)`
- `resume_mailbox`: `Accept deliveries again (idempotent). (REST: POST /v1/mailboxes/{id}/resume)`
- `retry_challenge`: `Send a fresh url_verification challenge to your webhook: at most 5 re-sends (6 challenges in total), at least 60 s apart. The previous one…`
- `rotate_mailbox_token`: `New deliver_token or read_token, picked by which (SHOWN ONCE, store it now). The old one stops after grace_sec: default 86400 for "deliver"…`
- `rotate_secret`: `New hmac_secret (SHOWN ONCE, store it now). Until previous.expires_at (grace_sec, default 24 h) triggers carry two v1= signatures, new firs…`
- `rotate_token`: `New management_token (SHOWN ONCE, store it now). The old one stops after grace_sec (default 0 = immediately). (REST: POST /v1/jobs/{id}/rot…`
- `update_job`: `Change signature_in_body (applies from the next attempt sent) and/or max_runs in place. Raising max_runs on a job completed with max_runs_r…`
- `update_mailbox`: `Set expires_at (future, ≤ 366 days from now) and/or purpose. Logged as an "updated" event. (REST: PATCH /v1/mailboxes/{id})`
- `verify_challenge`: `Step 2 (callback mode). Send back the challenge value your webhook received. Success returns hmac_secret and management_token — SHOWN ONCE,…`
- `wait_for_message`: `Long-poll: returns as soon as a message matching the filters (typically id = your ping's correlation id) is in the mailbox, or an empty lis…`

## Changes

- 2027-01-01: [count changed, description changed, field changed, instructions changed, schema changed, tool added](../../deltas/2027-01-01/4032322e3d32d36b8436.json): `12 tool(s) added; server instructions changed; 104 field(s) changed; signals: credential_shaped_string_introduced` **(notable)**

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://cronjob.agentasy.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
