# MCP Drift Observatory

First-hand observations of public [Model Context Protocol](https://modelcontextprotocol.io)
servers: what tools each one **declared**, byte-exactly, and when that declaration changed.

One commit per crawl cycle. A change to a server's tool surface appears as a diff.

## Latest crawl: 2026-12-05 02:03 UTC

16 of 284 observable servers changed their declared tools. Attempted 319: 284 observable, 27 auth-walled, 8 unreachable, 0 blocked.

- [agency.zoll/ausfuhr](deltas/2026-12-05/4a6b54c7b92fc67af28d.json): schema changed; 3 field(s) changed
- [ai.advisorsai/service-navigator](deltas/2026-12-05/528242ffe9b9a056287e.json): schema changed; 2 field(s) changed
- [ai.agentmash/agentmash](deltas/2026-12-05/ebf7dd27800b023a6de2.json): description changed; 1 field(s) changed
- [ai.airboxship/shipping-public](deltas/2026-12-05/af5c793e229b96d143a5.json): description changed; 1 field(s) changed
- [ai.annsa/annsa](deltas/2026-12-05/59d41e60a9e6430b00b0.json): schema changed; 2 field(s) changed
- [ai.anysoft.share/anyshare](deltas/2026-12-05/f412367e14dd9920cd56.json): schema changed; 8 field(s) changed
- [ai.arabickeyboard/name-calligraphy](deltas/2026-12-05/9e6c7f4e52474f114ac3.json): count changed, tool added; 1 tool(s) added
- [ai.assistable/assistable](deltas/2026-12-05/3fd8dc5dfbb162dc18d8.json): schema changed; 30 field(s) changed
- [ai.athenahq/mcp](deltas/2026-12-05/d1c9dc97b241abc09e4e.json): description changed, schema changed; 9 field(s) changed
- [ai.autotouch/autotouch](deltas/2026-12-05/0060f3d0506a65e6e698.json): count changed, description changed, field changed, schema changed, tool added; 156 tool(s) added; 859 field(s) changed; signals: length_more_than_doubled
- [ai.avlira/back-office](deltas/2026-12-05/add0e893833a3b8f6e53.json): count changed, schema changed, tool added; 5 tool(s) added; 34 field(s) changed
- [ai.bamf/bamf](deltas/2026-12-05/bcec739ff4350c4ddf27.json): count changed, tool added; 3 tool(s) added
- [ai.betslipdoctor/mcp](deltas/2026-12-05/f29327f2a9147dd897c0.json): description changed; 2 field(s) changed
- [ai.bezal/local-commerce](deltas/2026-12-05/4cca1c526a32cc31d3b0.json): description changed; 5 field(s) changed
- [ai.bizmoon/regulatory](deltas/2026-12-05/60513f782b423d70a731.json): count changed, tool added; 1 tool(s) added
- [ai.botpolis/botpolis](deltas/2026-12-05/0fa60345e7fd5f8daf5c.json): count changed, tool added; 5 tool(s) added

Changes per day: [2026-11-29](deltas/2026-11-29/) 9, [2026-11-30](deltas/2026-11-30/) 11, [2026-12-01](deltas/2026-12-01/) 15, [2026-12-02](deltas/2026-12-02/) 12, [2026-12-03](deltas/2026-12-03/) 13, [2026-12-04](deltas/2026-12-04/) 5, [2026-12-05](deltas/2026-12-05/) 16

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
