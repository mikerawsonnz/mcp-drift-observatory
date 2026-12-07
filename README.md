# MCP Drift Observatory

First-hand observations of public [Model Context Protocol](https://modelcontextprotocol.io)
servers: what tools each one **declared**, byte-exactly, and when that declaration changed.

One commit per crawl cycle. A change to a server's tool surface appears as a diff.

## Latest crawl: 2026-12-07 02:02 UTC

15 of 288 observable servers changed their declared tools. Attempted 321: 288 observable, 29 auth-walled, 4 unreachable, 0 blocked.

- [ae.plantguide/dubai-gardening](deltas/2026-12-07/d68ae98758c08444a69b.json): count changed, description changed, schema changed, tool added; 3 tool(s) added; 8 field(s) changed
- [africa.divisi/divisi](deltas/2026-12-07/e5e7fb4da22c649c0642.json): annotation changed, description changed, schema changed, tool added, tool removed; 1 tool(s) added; 1 tool(s) removed; 55 field(s) changed
- [ag.kaswari/kaswari-ag](deltas/2026-12-07/b78fc44936bbc1606569.json): count changed, description changed, schema changed, tool added; 49 tool(s) added; 46 field(s) changed; signals: length_more_than_doubled, url_introduced
- [ai.achurch/church](deltas/2026-12-07/f7c5ba7365d810101ae3.json): count changed, description changed, schema changed, tool added; 1 tool(s) added; 60 field(s) changed
- [ai.ahel/ahel](deltas/2026-12-07/f81cefdfba92e36c524a.json): description changed, schema changed; 9 field(s) changed
- [ai.aiphotoanimator/photo-animator](deltas/2026-12-07/3a58aab8be84c56ca46b.json): description changed, schema changed; 29 field(s) changed
- [ai.algofinix.api/quant-mcp](deltas/2026-12-07/7df222d5d768f9571176.json): description changed; 1 field(s) changed, wording only
- [ai.annsa/annsa](deltas/2026-12-07/59d41e60a9e6430b00b0.json): schema changed; 2 field(s) changed
- [ai.arcangel/trademark-search](deltas/2026-12-07/51dbd3b220397cebf7d7.json): count changed, description changed, schema changed, tool added; 8 tool(s) added; 159 field(s) changed
- [ai.arcreport/ask](deltas/2026-12-07/5990de195db11012fcfb.json): description changed, schema changed; 11 field(s) changed; signals: url_introduced
- [ai.arcreport/mcp](deltas/2026-12-07/5b7f6412bf3c3e91b70c.json): annotation changed, count changed, description changed, schema changed, tool removed; 12 tool(s) removed; 17 field(s) changed
- [ai.beatra/beatra](deltas/2026-12-07/4f93d616eb97e76f800a.json): count changed, schema changed, tool added; 4 tool(s) added; 22 field(s) changed
- [ai.betslipdoctor/mcp](deltas/2026-12-07/f29327f2a9147dd897c0.json): description changed, schema changed; 13 field(s) changed
- [ai.bittuitive.api/bittuitive](deltas/2026-12-07/c0c8c3bdf1cbda3c2fcd.json): count changed, description changed, schema changed, tool added; 1 tool(s) added; 37 field(s) changed
- [ai.botappetit/bot-appetit](deltas/2026-12-07/e19ce61dadbaa55281fe.json): description changed; 1 field(s) changed, wording only

Changes per day: [2026-12-01](deltas/2026-12-01/) 15, [2026-12-02](deltas/2026-12-02/) 12, [2026-12-03](deltas/2026-12-03/) 13, [2026-12-04](deltas/2026-12-04/) 5, [2026-12-05](deltas/2026-12-05/) 16, [2026-12-06](deltas/2026-12-06/) 9, [2026-12-07](deltas/2026-12-07/) 15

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
