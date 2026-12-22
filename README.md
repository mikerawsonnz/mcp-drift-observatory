# MCP Drift Observatory

First-hand observations of public [Model Context Protocol](https://modelcontextprotocol.io)
servers: what tools each one **declared**, byte-exactly, and when that declaration changed.

One commit per crawl cycle. A change to a server's tool surface appears as a diff.

## Latest crawl: 2026-12-22 02:03 UTC

15 of 319 observable servers changed their declared tools. Attempted 364: 319 observable, 34 auth-walled, 7 unreachable, 4 blocked.

- [ae.mrk/dubai-property](deltas/2026-12-22/bb43c026bcc1ebed4e48.json): description changed, instructions changed, schema changed; server instructions changed; 4 field(s) changed
- [ai.01010101/tools-capability-map](deltas/2026-12-22/837ce5958946f5273b55.json): schema changed; 176 field(s) changed
- [ai.agentsrank/agentsrank](deltas/2026-12-22/e901088f2b853a367dca.json): description changed, instructions changed; server instructions changed; 1 field(s) changed
- [ai.agentsrank/agentsrank](deltas/2026-12-22/99484514b2aa4e8e4de7.json): description changed, instructions changed; server instructions changed; 1 field(s) changed
- [ai.ainativeoperators/design-hub](deltas/2026-12-22/6a8df927c98efe782893.json): schema changed; 15 field(s) changed; signals: length_more_than_doubled
- [ai.alphaquantlabs/propertycheck](deltas/2026-12-22/c307148b3e77d7c2db4d.json): description changed, instructions changed, schema changed, tool added, tool removed; 1 tool(s) added; 1 tool(s) removed; server instructions changed; 7 field(s) changed
- [ai.annsa/annsa](deltas/2026-12-22/59d41e60a9e6430b00b0.json): schema changed; 5 field(s) changed
- [ai.atmy/air-quality](deltas/2026-12-22/5f23f4a4f55342a166a0.json): description changed, instructions changed; server instructions changed; 1 field(s) changed
- [ai.augmap/maps](deltas/2026-12-22/84a4400d881dca99e201.json): description changed, instructions changed, schema changed; server instructions changed; 6 field(s) changed; signals: length_more_than_doubled
- [ai.beatra/beatra](deltas/2026-12-22/4f93d616eb97e76f800a.json): description changed; 4 field(s) changed, wording only; signals: imperative_language_introduced **(notable)**
- [ai.beliefstate/investor-research](deltas/2026-12-22/d29176e06366706dabab.json): description changed, schema changed; 6 field(s) changed, wording only
- [ai.botappetit/bot-appetit](deltas/2026-12-22/e19ce61dadbaa55281fe.json): description changed, field changed, instructions changed, schema changed; server instructions changed; 68 field(s) changed; signals: length_more_than_doubled
- [ai.botpatch/issues](deltas/2026-12-22/09cd485f6eb7f704557f.json): description changed, schema changed; 42 field(s) changed; signals: imperative_language_introduced, length_more_than_doubled **(notable)**
- [ai.bowmark/bowmark](deltas/2026-12-22/5f2d24be930573ed8878.json): schema changed; 8 field(s) changed
- [ai.bowmark/bowmark](deltas/2026-12-22/e742a173e323c903336e.json): schema changed; 8 field(s) changed

Changes per day: [2026-12-16](deltas/2026-12-16/) 9, [2026-12-17](deltas/2026-12-17/) 19, [2026-12-18](deltas/2026-12-18/) 13, [2026-12-19](deltas/2026-12-19/) 16, [2026-12-20](deltas/2026-12-20/) 16, [2026-12-21](deltas/2026-12-21/) 13, [2026-12-22](deltas/2026-12-22/) 15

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
