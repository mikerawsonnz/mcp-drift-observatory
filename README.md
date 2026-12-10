# MCP Drift Observatory

First-hand observations of public [Model Context Protocol](https://modelcontextprotocol.io)
servers: what tools each one **declared**, byte-exactly, and when that declaration changed.

One commit per crawl cycle. A change to a server's tool surface appears as a diff.

## Latest crawl: 2026-12-10 02:03 UTC

16 of 293 observable servers changed their declared tools. Attempted 335: 293 observable, 33 auth-walled, 8 unreachable, 1 blocked.

- [ac.compare/air-conditioners](deltas/2026-12-10/1cf28775fc4a4e235114.json): count changed, tool added; 5 tool(s) added
- [ae.waggle/vera](deltas/2026-12-10/d06c15457e98ec8c8b45.json): count changed, instructions changed, schema changed, tool added; 3 tool(s) added; server instructions changed; 48 field(s) changed; signals: imperative_language_introduced **(notable)**
- [africa.divisi/divisi](deltas/2026-12-10/e5e7fb4da22c649c0642.json): description changed, schema changed; 9 field(s) changed, wording only
- [ai.achiral/mcp](deltas/2026-12-10/bd00e463865bbf9e027f.json): annotation changed, count changed, description changed, schema changed, tool added; 2 tool(s) added; 31 field(s) changed
- [ai.aetherya/mcp](deltas/2026-12-10/0ec8f666c7c4e4781c4d.json): schema changed; 56 field(s) changed; signals: length_more_than_doubled
- [ai.agentgates/compute](deltas/2026-12-10/8e123eb71203886e049b.json): instructions changed; server instructions changed
- [ai.annsa/annsa](deltas/2026-12-10/59d41e60a9e6430b00b0.json): schema changed; 2 field(s) changed
- [ai.arcreport/ask](deltas/2026-12-10/5990de195db11012fcfb.json): count changed, instructions changed, tool added; 20 tool(s) added; server instructions changed; signals: url_introduced
- [ai.arcreport/mcp](deltas/2026-12-10/5b7f6412bf3c3e91b70c.json): instructions changed; server instructions changed
- [ai.augmap/maps](deltas/2026-12-10/84a4400d881dca99e201.json): instructions changed, schema changed; server instructions changed; 31 field(s) changed
- [ai.bamf/bamf](deltas/2026-12-10/bcec739ff4350c4ddf27.json): description changed, schema changed; 15 field(s) changed
- [ai.beatra/beatra](deltas/2026-12-10/4f93d616eb97e76f800a.json): schema changed; 55 field(s) changed
- [ai.beliefstate/investor-research](deltas/2026-12-10/d29176e06366706dabab.json): description changed, schema changed; 5547 field(s) changed; signals: length_more_than_doubled, url_introduced
- [ai.betslipdoctor/mcp](deltas/2026-12-10/f29327f2a9147dd897c0.json): schema changed; 1 field(s) changed, wording only
- [ai.bettershell/resume-builder](deltas/2026-12-10/68243e6e3554c247bb83.json): schema changed; 3 field(s) changed
- [ai.botappetit/bot-appetit](deltas/2026-12-10/e19ce61dadbaa55281fe.json): description changed; 3 field(s) changed, wording only

Changes per day: [2026-12-04](deltas/2026-12-04/) 5, [2026-12-05](deltas/2026-12-05/) 16, [2026-12-06](deltas/2026-12-06/) 9, [2026-12-07](deltas/2026-12-07/) 15, [2026-12-08](deltas/2026-12-08/) 17, [2026-12-09](deltas/2026-12-09/) 9, [2026-12-10](deltas/2026-12-10/) 16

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
