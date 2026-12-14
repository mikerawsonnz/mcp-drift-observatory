# MCP Drift Observatory

First-hand observations of public [Model Context Protocol](https://modelcontextprotocol.io)
servers: what tools each one **declared**, byte-exactly, and when that declaration changed.

One commit per crawl cycle. A change to a server's tool surface appears as a diff.

## Latest crawl: 2026-12-14 02:03 UTC

13 of 297 observable servers changed their declared tools. Attempted 336: 297 observable, 31 auth-walled, 8 unreachable, 0 blocked.

- [agency.zoll/ausfuhr](deltas/2026-12-14/4a6b54c7b92fc67af28d.json): description changed; 7 field(s) changed, wording only
- [ai.1alexander/ai-visibility-tracker](deltas/2026-12-14/493ec4556eb754bc2406.json): instructions changed; server instructions changed
- [ai.1alexander/ai-visibility-tracker](deltas/2026-12-14/40420f710163e847f061.json): instructions changed; server instructions changed
- [ai.achiral/mcp](deltas/2026-12-14/bd00e463865bbf9e027f.json): description changed, schema changed; 6 field(s) changed
- [ai.agentgates/compute](deltas/2026-12-14/8e123eb71203886e049b.json): description changed, instructions changed, schema changed; server instructions changed; 18 field(s) changed
- [ai.agentlookups/groundrules](deltas/2026-12-14/ca5a5fcdc8fec39a1452.json): instructions changed; server instructions changed
- [ai.agentlookups/groundtruth](deltas/2026-12-14/e4737c6c08d0e753c7d6.json): instructions changed; server instructions changed
- [ai.agilex.service/docs](deltas/2026-12-14/39b37fc7aa8e1c93d86f.json): instructions changed; server instructions changed; signals: url_introduced
- [ai.ai-portal/ai-portal](deltas/2026-12-14/255166daf0e577d5062e.json): description changed; 1 field(s) changed, wording only
- [ai.autoposter/autoposter](deltas/2026-12-14/b4c1ac88f1fe4ef8d46e.json): description changed; 1 field(s) changed, wording only
- [ai.botpatch/issues](deltas/2026-12-14/09cd485f6eb7f704557f.json): description changed, instructions changed, schema changed; server instructions changed; 8 field(s) changed
- [ai.bowmark/bowmark](deltas/2026-12-14/5f2d24be930573ed8878.json): annotation changed, description changed; 10 field(s) changed
- [ai.bowmark/bowmark](deltas/2026-12-14/e742a173e323c903336e.json): annotation changed, description changed; 10 field(s) changed

Changes per day: [2026-12-08](deltas/2026-12-08/) 17, [2026-12-09](deltas/2026-12-09/) 9, [2026-12-10](deltas/2026-12-10/) 16, [2026-12-11](deltas/2026-12-11/) 15, [2026-12-12](deltas/2026-12-12/) 17, [2026-12-13](deltas/2026-12-13/) 14, [2026-12-14](deltas/2026-12-14/) 13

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
