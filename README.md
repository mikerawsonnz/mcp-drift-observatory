# MCP Drift Observatory

First-hand observations of public [Model Context Protocol](https://modelcontextprotocol.io)
servers: what tools each one **declared**, byte-exactly, and when that declaration changed.

One commit per crawl cycle. A change to a server's tool surface appears as a diff.

## Latest crawl: 2026-12-23 02:02 UTC

13 of 320 observable servers changed their declared tools. Attempted 375: 320 observable, 39 auth-walled, 15 unreachable, 1 blocked.

- [ai.adadvisor/mcp-server](deltas/2026-12-23/c151597f0d7058b04027.json): description changed, schema changed; 2 field(s) changed, wording only
- [ai.agentroam/agentroam](deltas/2026-12-23/bfa4c5422ce6571be92a.json): description changed, schema changed; 12 field(s) changed
- [ai.almutun/library](deltas/2026-12-23/eb9b0ebb9c2ce4ed5845.json): instructions changed; server instructions changed
- [ai.amavie/characters](deltas/2026-12-23/0a0d6430a3ea1b15bbef.json): count changed, description changed, instructions changed, schema changed, tool added; 1 tool(s) added; server instructions changed; 9 field(s) changed
- [ai.annsa/annsa](deltas/2026-12-23/59d41e60a9e6430b00b0.json): schema changed; 3 field(s) changed
- [ai.atmy/air-quality](deltas/2026-12-23/5f23f4a4f55342a166a0.json): description changed, schema changed; 2 field(s) changed
- [ai.beliefstate/investor-research](deltas/2026-12-23/d29176e06366706dabab.json): description changed, schema changed; 73 field(s) changed; signals: length_more_than_doubled
- [ai.bigo/engineering](deltas/2026-12-23/80e34394bdd0a74e3acf.json): count changed, description changed, schema changed, tool added; 2 tool(s) added; 23 field(s) changed
- [ai.bittuitive.api/bittuitive](deltas/2026-12-23/c0c8c3bdf1cbda3c2fcd.json): description changed, schema changed; 3 field(s) changed, wording only
- [ai.bolta/bolta](deltas/2026-12-23/d778496e2f9559f8f62c.json): schema changed; 1 field(s) changed, wording only
- [ai.botappetit/bot-appetit](deltas/2026-12-23/e19ce61dadbaa55281fe.json): description changed, schema changed; 5 field(s) changed, wording only; signals: imperative_language_introduced **(notable)**
- [ai.bowmark/bowmark](deltas/2026-12-23/5f2d24be930573ed8878.json): field changed; 2 field(s) changed
- [ai.bowmark/bowmark](deltas/2026-12-23/e742a173e323c903336e.json): field changed; 2 field(s) changed

Changes per day: [2026-12-17](deltas/2026-12-17/) 19, [2026-12-18](deltas/2026-12-18/) 13, [2026-12-19](deltas/2026-12-19/) 16, [2026-12-20](deltas/2026-12-20/) 16, [2026-12-21](deltas/2026-12-21/) 13, [2026-12-22](deltas/2026-12-22/) 15, [2026-12-23](deltas/2026-12-23/) 13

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
