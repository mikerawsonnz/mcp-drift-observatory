# MCP Drift Observatory

First-hand observations of public [Model Context Protocol](https://modelcontextprotocol.io)
servers: what tools each one **declared**, byte-exactly, and when that declaration changed.

One commit per crawl cycle. A change to a server's tool surface appears as a diff.

## Latest crawl: 2026-12-20 02:02 UTC

16 of 314 observable servers changed their declared tools. Attempted 356: 314 observable, 29 auth-walled, 9 unreachable, 4 blocked.

- [ac.compare/air-conditioners](deltas/2026-12-20/1cf28775fc4a4e235114.json): count changed, description changed, instructions changed, schema changed, tool added; 1 tool(s) added; server instructions changed; 8 field(s) changed
- [ai.01010101/switchcheck](deltas/2026-12-20/88015bc772d1bff5692f.json): description changed; 1 field(s) changed, wording only
- [ai.01010101/tools-capability-map](deltas/2026-12-20/837ce5958946f5273b55.json): description changed, schema changed; 377 field(s) changed
- [ai.1alexander/ai-visibility-tracker](deltas/2026-12-20/40420f710163e847f061.json): description changed, schema changed; 4 field(s) changed; signals: length_more_than_doubled
- [ai.1alexander/ai-visibility-tracker](deltas/2026-12-20/493ec4556eb754bc2406.json): description changed, schema changed; 4 field(s) changed; signals: length_more_than_doubled
- [ai.1alexander/watchfire](deltas/2026-12-20/c4caa8da979b3a49058f.json): description changed, schema changed; 4 field(s) changed; signals: length_more_than_doubled
- [ai.agentroam/agentroam](deltas/2026-12-20/bfa4c5422ce6571be92a.json): field changed, schema changed; 5 field(s) changed; signals: length_more_than_doubled
- [ai.agentsrank/agentsrank](deltas/2026-12-20/e901088f2b853a367dca.json): annotation changed, count changed, description changed, field changed, instructions changed, schema changed, tool added, tool removed; 5 tool(s) added; 34 tool(s) removed; server instructions changed; 20 field(s) changed; signals: credential_shaped_string_introduced, url_introduced **(notable)**
- [ai.agentsrank/agentsrank](deltas/2026-12-20/99484514b2aa4e8e4de7.json): description changed; 3 field(s) changed, wording only; signals: url_introduced
- [ai.atmy/air-quality](deltas/2026-12-20/5f23f4a4f55342a166a0.json): description changed, instructions changed, schema changed; server instructions changed; 19 field(s) changed; signals: length_more_than_doubled
- [ai.beliefstate/investor-research](deltas/2026-12-20/d29176e06366706dabab.json): count changed, schema changed, tool added; 4 tool(s) added; 7444 field(s) changed; signals: length_more_than_doubled
- [ai.bittuitive.api/bittuitive](deltas/2026-12-20/c0c8c3bdf1cbda3c2fcd.json): schema changed; 32 field(s) changed, wording only
- [ai.bolta/bolta](deltas/2026-12-20/d778496e2f9559f8f62c.json): count changed, description changed, schema changed, tool added; 1 tool(s) added; 13 field(s) changed
- [ai.bordet/bordet](deltas/2026-12-20/b6645c04a8099c1d0c84.json): field changed, schema changed; 30 field(s) changed; signals: url_introduced
- [ai.bowmark/bowmark](deltas/2026-12-20/5f2d24be930573ed8878.json): schema changed; 19 field(s) changed
- [ai.bowmark/bowmark](deltas/2026-12-20/e742a173e323c903336e.json): schema changed; 19 field(s) changed

Changes per day: [2026-12-14](deltas/2026-12-14/) 13, [2026-12-15](deltas/2026-12-15/) 15, [2026-12-16](deltas/2026-12-16/) 9, [2026-12-17](deltas/2026-12-17/) 19, [2026-12-18](deltas/2026-12-18/) 13, [2026-12-19](deltas/2026-12-19/) 16, [2026-12-20](deltas/2026-12-20/) 16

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
