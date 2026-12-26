# MCP Drift Observatory

First-hand observations of public [Model Context Protocol](https://modelcontextprotocol.io)
servers: what tools each one **declared**, byte-exactly, and when that declaration changed.

One commit per crawl cycle. A change to a server's tool surface appears as a diff.

## Latest crawl: 2026-12-26 02:03 UTC

16 of 325 observable servers changed their declared tools. Attempted 367: 325 observable, 32 auth-walled, 10 unreachable, 0 blocked.

- [ac.compare/air-conditioners](deltas/2026-12-26/1cf28775fc4a4e235114.json): annotation changed, count changed, description changed, field changed, instructions changed, schema changed, tool added; 20 tool(s) added; server instructions changed; 57 field(s) changed; signals: length_more_than_doubled
- [africa.divisi/divisi](deltas/2026-12-26/e5e7fb4da22c649c0642.json): description changed, instructions changed, schema changed; server instructions changed; 95 field(s) changed
- [ai.01010101/tools-capability-map](deltas/2026-12-26/837ce5958946f5273b55.json): count changed, description changed, instructions changed, schema changed, tool added; 1 tool(s) added; server instructions changed; 131 field(s) changed; signals: imperative_language_introduced, length_more_than_doubled, url_introduced **(notable)**
- [ai.agent44/mcp](deltas/2026-12-26/84dfe51bdfad72c51795.json): description changed, schema changed; 27 field(s) changed; signals: length_more_than_doubled
- [ai.agenternet/agenternet](deltas/2026-12-26/beeb2493bc3dcbc18c12.json): description changed, field changed, instructions changed, schema changed; server instructions changed; 30 field(s) changed; signals: length_more_than_doubled
- [ai.agentgates/compute](deltas/2026-12-26/8e123eb71203886e049b.json): instructions changed; server instructions changed
- [ai.agenticplug/agent-ready-report](deltas/2026-12-26/9401a81874daab05fd72.json): description changed, instructions changed, schema changed; server instructions changed; 2 field(s) changed
- [ai.airshelf/catalog](deltas/2026-12-26/bcd6b8dd84c17aeab22b.json): description changed, instructions changed; server instructions changed; 1 field(s) changed
- [ai.annsa/annsa](deltas/2026-12-26/59d41e60a9e6430b00b0.json): schema changed; 38 field(s) changed; signals: length_more_than_doubled
- [ai.arcopolis/arcopolis](deltas/2026-12-26/e3e4252876463164e9b8.json): description changed, instructions changed, schema changed; server instructions changed; 9 field(s) changed; signals: imperative_language_introduced **(notable)**
- [ai.bettershell/resume-builder](deltas/2026-12-26/68243e6e3554c247bb83.json): description changed, instructions changed; server instructions changed; 1 field(s) changed
- [ai.bizplug/consulting.rethink-labs](deltas/2026-12-26/ff5e5c4ed171481cae91.json): field changed; 8 field(s) changed
- [ai.bolta/bolta](deltas/2026-12-26/d778496e2f9559f8f62c.json): annotation changed, description changed, field changed, schema changed; 110 field(s) changed; signals: length_more_than_doubled, url_introduced
- [ai.botpolis/botpolis](deltas/2026-12-26/0fa60345e7fd5f8daf5c.json): count changed, tool added; 5 tool(s) added
- [ai.bowmark/bowmark](deltas/2026-12-26/5f2d24be930573ed8878.json): description changed, schema changed; 4 field(s) changed, wording only
- [ai.bowmark/bowmark](deltas/2026-12-26/e742a173e323c903336e.json): description changed, schema changed; 4 field(s) changed, wording only

Changes per day: [2026-12-20](deltas/2026-12-20/) 16, [2026-12-21](deltas/2026-12-21/) 13, [2026-12-22](deltas/2026-12-22/) 15, [2026-12-23](deltas/2026-12-23/) 13, [2026-12-24](deltas/2026-12-24/) 18, [2026-12-25](deltas/2026-12-25/) 23, [2026-12-26](deltas/2026-12-26/) 16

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
