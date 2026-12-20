# tools.01010101.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/tools.01010101.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://tools.01010101.ai/mcp` | 21 | [`af60261c0aae`](837ce5958946f5273b55.json) | 2026-12-20 |

## Tools at `https://tools.01010101.ai/mcp`

- `check_email_auth`: `Check a domain's public mail-authentication DNS records (SPF, DMARC, DKIM) over DNS-over-HTTPS and grade the gaps. Use it for 'is this doma…`
- `check_link_signals`: `Report basic signals for one URL: domain age from public RDAP, TLS certificate issuer/validity/hostname match, the redirect chain hop by ho…`
- `check_mcp_tools`: `Statically precheck an MCP tools/list array: classify each tool's permission surface (read/write/delete/execute/network/credentials) and fl…`
- `check_package`: `Read one npm or PyPI package's public registry metadata (licence as stated, repository/homepage, publish time and age, maintainer count, de…`
- `check_password_strength`: `Estimate a password's strength from its shape: length, character classes, entropy estimate and pattern penalties (common passwords, sequenc…`
- `check_repo_baseline`: `Shape-check caller-supplied repository file text: GitHub Actions uses: references not pinned to a full commit SHA, secret-shaped strings (s…`
- `check_security_headers`: `Fetch one http/https page's response headers and grade HSTS, CSP, content-type/framing/referrer/permissions policies and cookie flags. Use…`
- `check_ssh_fingerprint`: `Validate an SSH fingerprint format (SHA256 base64 or legacy MD5 hex) or compute the SHA256 fingerprint from an OpenSSH public key line. Use…`
- `check_totp`: `Verify a TOTP code (RFC 6238) against a base32 shared secret for the current time step plus/minus a window. Use it for demonstration or sel…`
- `generate_password`: `Generate cryptographically secure random passwords (length, count and character sets configurable, each enabled set represented). Use it wh…`
- `get_submission_status`: `Read the review state of your submission (pending_review, reviewed, accepted, rejected or withdrawn) with its submission_id and receipt_tok…`
- `mail_burn_status`: `Show the destruction receipts of one mailbox: every burn with its timestamp, the hashes of the subject and the body and the hash of the pre…`
- `mail_create_box`: `Open a self-use mailbox of the form <agent>@mail.01010101.ai and get its box token. Use it when the task is 'I need a mailbox for this agen…`
- `mail_draft`: `Build an outbound draft in a mailbox. Use it when the task is 'write the mail but hold it'; use mail_send to hand the draft to the send pro…`
- `mail_list`: `List the metadata of the messages of one mailbox: sender, recipient, time, subject hash, body hash and the state of the message. Use it to…`
- `mail_read`: `Read one message of a mailbox and get its subject and body. Use it after mail_list told you which message to open; use mail_burn_status aft…`
- `mail_send`: `Send a draft through the configured send provider. Use it after mail_draft; use mail_burn_status or the send ledger for the delivery facts.…`
- `propose_edit`: `Edit or withdraw your own submission while it is still pending_review, using its submission_id and receipt_token. Use it to fix a pending d…`
- `query_compliance`: `Search a self-built index of compliance topics (等保 2.0, 个人信息保护法, OWASP ASVS) by keyword with synonym expansion, optionally filtered by fram…`
- `strip_metadata`: `Strip metadata segments (EXIF/XMP/comments/text chunks) from a JPEG, PNG, WebP or GIF image given as base64, without re-encoding pixels. Us…`
- `submit_finding`: `Submit a finding, correction or new-entry proposal about a capability-map tool into a pending_review draft queue; submission is not publica…`

## Changes

- 2026-12-20: [description changed, schema changed](../../deltas/2026-12-20/837ce5958946f5273b55.json): `377 field(s) changed`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://tools.01010101.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
