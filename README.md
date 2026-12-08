# MCP Drift Observatory

First-hand observations of public [Model Context Protocol](https://modelcontextprotocol.io)
servers: what tools each one **declared**, byte-exactly, and when that declaration changed.

One commit per crawl cycle. A change to a server's tool surface appears as a diff.

## Latest crawl: 2026-12-08 02:03 UTC

17 of 292 observable servers changed their declared tools. Attempted 330: 292 observable, 30 auth-walled, 4 unreachable, 4 blocked.

- [ae.discond/discond](deltas/2026-12-08/cd7db03de9f0ecc82710.json): field changed; 18 field(s) changed
- [ae.easyvoice/tts](deltas/2026-12-08/193ec671f4b3c2ec3e1e.json): description changed, instructions changed; server instructions changed; 3 field(s) changed
- [ai.achurch/church](deltas/2026-12-08/f7c5ba7365d810101ae3.json): schema changed; 7 field(s) changed; signals: length_more_than_doubled
- [ai.agentlookups/counterscript](deltas/2026-12-08/dd2c3869e34da13c6fa0.json): description changed; 1 field(s) changed, wording only
- [ai.agentlookups/groundrules](deltas/2026-12-08/ca5a5fcdc8fec39a1452.json): schema changed; 2 field(s) changed, wording only
- [ai.agentlookups/overassessed](deltas/2026-12-08/c6dae6909013339ef565.json): description changed, schema changed; 2 field(s) changed, wording only
- [ai.agentlookups/plumbline](deltas/2026-12-08/7279f3c88a6837829bbe.json): description changed; 1 field(s) changed, wording only
- [ai.agentlookups/spoon-scout](deltas/2026-12-08/72c9802eb6cf77d035cc.json): description changed, instructions changed; server instructions changed; 1 field(s) changed
- [ai.ahel/ahel](deltas/2026-12-08/f81cefdfba92e36c524a.json): annotation changed, description changed, field changed, instructions changed; server instructions changed; 4 field(s) changed
- [ai.annsa/annsa](deltas/2026-12-08/59d41e60a9e6430b00b0.json): schema changed; 13 field(s) changed
- [ai.arcreport/ask](deltas/2026-12-08/5990de195db11012fcfb.json): annotation changed, description changed, field changed, instructions changed, schema changed; server instructions changed; 9 field(s) changed
- [ai.arcreport/mcp](deltas/2026-12-08/5b7f6412bf3c3e91b70c.json): count changed, description changed, instructions changed, schema changed, tool added; 1 tool(s) added; server instructions changed; 9 field(s) changed
- [ai.augmap/maps](deltas/2026-12-08/84a4400d881dca99e201.json): schema changed; 14 field(s) changed
- [ai.autoposter/autoposter](deltas/2026-12-08/b4c1ac88f1fe4ef8d46e.json): schema changed; 21 field(s) changed
- [ai.autotouch/autotouch](deltas/2026-12-08/0060f3d0506a65e6e698.json): field changed, schema changed; 71 field(s) changed
- [ai.betslipdoctor/mcp](deltas/2026-12-08/f29327f2a9147dd897c0.json): schema changed; 2 field(s) changed
- [ai.botpolis/botpolis](deltas/2026-12-08/0fa60345e7fd5f8daf5c.json): count changed, tool added; 9 tool(s) added; signals: url_introduced

Changes per day: [2026-12-02](deltas/2026-12-02/) 12, [2026-12-03](deltas/2026-12-03/) 13, [2026-12-04](deltas/2026-12-04/) 5, [2026-12-05](deltas/2026-12-05/) 16, [2026-12-06](deltas/2026-12-06/) 9, [2026-12-07](deltas/2026-12-07/) 15, [2026-12-08](deltas/2026-12-08/) 17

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
