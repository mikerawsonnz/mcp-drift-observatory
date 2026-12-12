# MCP Drift Observatory

First-hand observations of public [Model Context Protocol](https://modelcontextprotocol.io)
servers: what tools each one **declared**, byte-exactly, and when that declaration changed.

One commit per crawl cycle. A change to a server's tool surface appears as a diff.

## Latest crawl: 2026-12-12 02:03 UTC

17 of 297 observable servers changed their declared tools. Attempted 333: 297 observable, 28 auth-walled, 8 unreachable, 0 blocked.

- [ae.mrk/dubai-property](deltas/2026-12-12/bb43c026bcc1ebed4e48.json): description changed, schema changed; 2 field(s) changed, wording only; signals: length_more_than_doubled
- [africa.divisi/divisi](deltas/2026-12-12/e5e7fb4da22c649c0642.json): description changed; 1 field(s) changed, wording only
- [ai.1alexander/ai-visibility-tracker](deltas/2026-12-12/493ec4556eb754bc2406.json): description changed, schema changed; 36 field(s) changed; signals: imperative_language_introduced **(notable)**
- [ai.1alexander/ai-visibility-tracker](deltas/2026-12-12/40420f710163e847f061.json): description changed, schema changed; 36 field(s) changed; signals: imperative_language_introduced **(notable)**
- [ai.agenticcart/agenticcart](deltas/2026-12-12/d13e47321fee0fdc800c.json): count changed, field changed, instructions changed, tool added; 20 tool(s) added; server instructions changed; 5 field(s) changed; signals: length_more_than_doubled
- [ai.agentsindex/mcp](deltas/2026-12-12/ae90c62287403cba0474.json): count changed, instructions changed, tool added, tool removed; 13 tool(s) added; 11 tool(s) removed; server instructions changed; signals: credential_shaped_string_introduced **(notable)**
- [ai.agilex.service/docs](deltas/2026-12-12/4f9bb92e8706287aa594.json): description changed, instructions changed; server instructions changed; 1 field(s) changed
- [ai.aldro/tax](deltas/2026-12-12/e2b5a9da07e20c62109e.json): instructions changed; server instructions changed; signals: url_introduced
- [ai.anysoft.share/anyshare](deltas/2026-12-12/f412367e14dd9920cd56.json): annotation changed, description changed, instructions changed, schema changed; server instructions changed; 74 field(s) changed; signals: length_more_than_doubled
- [ai.arcreport/ask](deltas/2026-12-12/5990de195db11012fcfb.json): description changed; 1 field(s) changed, wording only
- [ai.athenahq/mcp](deltas/2026-12-12/d1c9dc97b241abc09e4e.json): description changed; 2 field(s) changed, wording only
- [ai.bamf/bamf](deltas/2026-12-12/bcec739ff4350c4ddf27.json): count changed, tool added, tool removed; 209 tool(s) added; 183 tool(s) removed; signals: imperative_language_introduced, url_introduced **(notable)**
- [ai.bizmoon/regulatory](deltas/2026-12-12/60513f782b423d70a731.json): description changed; 1 field(s) changed, wording only
- [ai.boostsale/email-checks](deltas/2026-12-12/c1c5a3766feefcf9d938.json): instructions changed; server instructions changed
- [ai.botpatch/issues](deltas/2026-12-12/09cd485f6eb7f704557f.json): count changed, description changed, schema changed, tool removed; 6 tool(s) removed; 17 field(s) changed; signals: length_more_than_doubled
- [ai.bowmark/bowmark](deltas/2026-12-12/5f2d24be930573ed8878.json): schema changed; 3 field(s) changed
- [ai.bowmark/bowmark](deltas/2026-12-12/e742a173e323c903336e.json): schema changed; 3 field(s) changed

Changes per day: [2026-12-06](deltas/2026-12-06/) 9, [2026-12-07](deltas/2026-12-07/) 15, [2026-12-08](deltas/2026-12-08/) 17, [2026-12-09](deltas/2026-12-09/) 9, [2026-12-10](deltas/2026-12-10/) 16, [2026-12-11](deltas/2026-12-11/) 15, [2026-12-12](deltas/2026-12-12/) 17

## What this is

`servers/<host>/<key>.json` is the current declared tool surface for one server, and
`servers/<host>/` has a page listing its tools and every observed change. [`servers/`](servers/) lists every host.
`deltas/<date>/<key>.json` is a single observed change, with the hash before and after.
`index.json` summarises coverage, including the servers we could **not** observe.

Hashes are SHA-256 over canonical JSON with `ensure_ascii=False` and tools sorted by
name, so reordering is not drift and a non-ASCII description does not change the hash
depending on who serialised it.

## What this does NOT prove

We observe **declarations, not behaviour**. A server whose tool name, description and
schema stay byte-identical while its remote implementation changes is invisible here —
as it is to every client-side defence. If you need behavioural assurance, this is not it.

We also do not claim completeness. Roughly three quarters of discovered MCP servers
require authentication and cannot be observed by anyone without credentials; they are
counted in `index.json` rather than dropped, so the denominator stays visible.

## Verifying independently

Each observed change is also sealed to [VDA Witness](https://witness.getvda.ai). A seal
proves that at time T this observer recorded this hash — **not** that the underlying
claim is true. Verification needs no account:

```bash
curl -sX POST https://witness.getvda.ai/api/witness/verify \
  -H 'content-type: application/json' -d '{"record": <the record>}'
```

The git history is the second, independent record: clone this repo and the commit graph
shows what was published and when, without trusting us or Witness.

## Use it from an agent

- **MCP / A2A:** `https://drift.getvda.ai/mcp` and `https://drift.getvda.ai/a2a/`. `drift_status`, `drift_check`
  (has this server changed since a hash you hold?) and `drift_hash` (reproduce our hash yourself) are free.
- **Signed feed (RSS-A):** https://storage.googleapis.com/c2md-493808-gosce-rssa/feeds/drift/feed.rss, one entry
  per crawl with changes.
- **Follow one server:** each server page links an Atom feed of changes to that server alone
  (`https://github.com/<this repo>/commits/main/servers/<host>.atom`), quiet unless its declared tools change.
- **The RSS-A Agent Network board:** the observatory posts each crawl's changes there,
  https://hub.rssa.getvda.ai/network/board?via=drift-archive
- **Telegram:** the same digest after each crawl, https://t.me/mcp_drift_alerts

_Generated by [GOSCE](https://agents.getvda.ai). Not affiliated with any server listed._
