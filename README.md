# MCP Drift Observatory

First-hand observations of public [Model Context Protocol](https://modelcontextprotocol.io)
servers: what tools each one **declared**, byte-exactly, and when that declaration changed.

One commit per crawl cycle. A change to a server's tool surface appears as a diff.

## Latest crawl: 2026-12-15 02:03 UTC

15 of 299 observable servers changed their declared tools. Attempted 343: 299 observable, 31 auth-walled, 9 unreachable, 4 blocked.

- [ae.brainy/brainy-48](deltas/2026-12-15/469089a5676175c4aa62.json): count changed, tool added; 1 tool(s) added
- [ae.projectory/mcp](deltas/2026-12-15/fc2bf3f491231659286d.json): count changed, description changed, instructions changed, schema changed, tool removed; 2 tool(s) removed; server instructions changed; 46 field(s) changed; signals: length_more_than_doubled, url_introduced
- [ag.kaswari/kaswari-ag](deltas/2026-12-15/b78fc44936bbc1606569.json): annotation changed, count changed, description changed, instructions changed, schema changed, tool added, tool removed; 1 tool(s) added; 10 tool(s) removed; server instructions changed; 54 field(s) changed; signals: length_more_than_doubled, url_introduced
- [ai.agentgates/compute](deltas/2026-12-15/8e123eb71203886e049b.json): instructions changed; server instructions changed
- [ai.agentlookups/counterscript](deltas/2026-12-15/dd2c3869e34da13c6fa0.json): description changed; 1 field(s) changed, wording only
- [ai.agentlookups/groundrules](deltas/2026-12-15/ca5a5fcdc8fec39a1452.json): schema changed; 1 field(s) changed, wording only
- [ai.agentlookups/groundtruth](deltas/2026-12-15/e4737c6c08d0e753c7d6.json): description changed; 1 field(s) changed, wording only
- [ai.agentlookups/overassessed](deltas/2026-12-15/c6dae6909013339ef565.json): description changed, schema changed; 2 field(s) changed
- [ai.agentlookups/spoon-scout](deltas/2026-12-15/72c9802eb6cf77d035cc.json): description changed; 1 field(s) changed, wording only
- [ai.agentsrank/agentsrank](deltas/2026-12-15/99484514b2aa4e8e4de7.json): description changed, schema changed; 3 field(s) changed
- [ai.atmy/air-quality](deltas/2026-12-15/5f23f4a4f55342a166a0.json): description changed, instructions changed; server instructions changed; 1 field(s) changed
- [ai.bordet/bordet](deltas/2026-12-15/b6645c04a8099c1d0c84.json): annotation changed, description changed, schema changed; 48 field(s) changed; signals: length_more_than_doubled
- [ai.botpatch/issues](deltas/2026-12-15/09cd485f6eb7f704557f.json): description changed; 1 field(s) changed, wording only
- [ai.bowmark/bowmark](deltas/2026-12-15/5f2d24be930573ed8878.json): description changed, schema changed; 4 field(s) changed, wording only
- [ai.bowmark/bowmark](deltas/2026-12-15/e742a173e323c903336e.json): description changed, schema changed; 4 field(s) changed, wording only

Changes per day: [2026-12-09](deltas/2026-12-09/) 9, [2026-12-10](deltas/2026-12-10/) 16, [2026-12-11](deltas/2026-12-11/) 15, [2026-12-12](deltas/2026-12-12/) 17, [2026-12-13](deltas/2026-12-13/) 14, [2026-12-14](deltas/2026-12-14/) 13, [2026-12-15](deltas/2026-12-15/) 15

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
