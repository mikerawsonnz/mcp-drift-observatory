# MCP Drift Observatory

First-hand observations of public [Model Context Protocol](https://modelcontextprotocol.io)
servers: what tools each one **declared**, byte-exactly, and when that declaration changed.

One commit per crawl cycle. A change to a server's tool surface appears as a diff.

## Latest crawl: 2026-12-19 02:02 UTC

16 of 311 observable servers changed their declared tools. Attempted 351: 311 observable, 29 auth-walled, 11 unreachable, 0 blocked.

- [ad.pantheon/mcp](deltas/2026-12-19/c385e5b261a52bf286e2.json): count changed, schema changed, tool added; 1 tool(s) added; 11 field(s) changed
- [ae.easyvoice/tts](deltas/2026-12-19/193ec671f4b3c2ec3e1e.json): description changed, schema changed; 5 field(s) changed
- [ae.ovation/properties](deltas/2026-12-19/15da461563e2f0eb1275.json): count changed, instructions changed, tool added; 2 tool(s) added; server instructions changed; signals: url_introduced
- [ai.aetherya/mcp](deltas/2026-12-19/0ec8f666c7c4e4781c4d.json): annotation changed, description changed, field changed, instructions changed, schema changed; server instructions changed; 165 field(s) changed; signals: length_more_than_doubled
- [ai.agentsrank/agentsrank](deltas/2026-12-19/99484514b2aa4e8e4de7.json): annotation changed, count changed, description changed, field changed, instructions changed, tool removed; 2 tool(s) removed; server instructions changed; 4 field(s) changed
- [ai.aislabs/cve](deltas/2026-12-19/feb229ac0da36d41cb04.json): description changed; 1 field(s) changed, wording only
- [ai.arcopolis/arcopolis](deltas/2026-12-19/e3e4252876463164e9b8.json): instructions changed; server instructions changed
- [ai.athenahq/mcp](deltas/2026-12-19/d1c9dc97b241abc09e4e.json): count changed, tool added; 6 tool(s) added; signals: imperative_language_introduced **(notable)**
- [ai.atmy/air-quality](deltas/2026-12-19/5f23f4a4f55342a166a0.json): description changed, instructions changed, schema changed; server instructions changed; 6 field(s) changed; signals: length_more_than_doubled
- [ai.autoposter/autoposter](deltas/2026-12-19/b4c1ac88f1fe4ef8d46e.json): annotation changed, count changed, description changed, instructions changed, schema changed, tool removed; 5 tool(s) removed; server instructions changed; 13 field(s) changed
- [ai.azquo/azquo](deltas/2026-12-19/a27acba80c8350153e96.json): description changed, schema changed; 21 field(s) changed
- [ai.bamf/bamf](deltas/2026-12-19/bcec739ff4350c4ddf27.json): count changed, description changed, schema changed, tool added; 5 tool(s) added; 25 field(s) changed; signals: imperative_language_introduced, length_more_than_doubled **(notable)**
- [ai.beatra/beatra](deltas/2026-12-19/4f93d616eb97e76f800a.json): count changed, schema changed, tool added; 1 tool(s) added; 204 field(s) changed
- [ai.bittuitive.api/bittuitive](deltas/2026-12-19/c0c8c3bdf1cbda3c2fcd.json): description changed, schema changed; 130 field(s) changed
- [ai.bowmark/bowmark](deltas/2026-12-19/5f2d24be930573ed8878.json): field changed; 2 field(s) changed
- [ai.bowmark/bowmark](deltas/2026-12-19/e742a173e323c903336e.json): field changed; 2 field(s) changed

Changes per day: [2026-12-13](deltas/2026-12-13/) 14, [2026-12-14](deltas/2026-12-14/) 13, [2026-12-15](deltas/2026-12-15/) 15, [2026-12-16](deltas/2026-12-16/) 9, [2026-12-17](deltas/2026-12-17/) 19, [2026-12-18](deltas/2026-12-18/) 13, [2026-12-19](deltas/2026-12-19/) 16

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
