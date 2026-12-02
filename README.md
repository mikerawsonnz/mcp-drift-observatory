# MCP Drift Observatory

First-hand observations of public [Model Context Protocol](https://modelcontextprotocol.io)
servers: what tools each one **declared**, byte-exactly, and when that declaration changed.

One commit per crawl cycle. A change to a server's tool surface appears as a diff.

## Latest crawl: 2026-12-02 02:03 UTC

12 of 279 observable servers changed their declared tools. Attempted 322: 279 observable, 32 auth-walled, 11 unreachable, 0 blocked.

- [ae.brainy/grocery-prices](deltas/2026-12-02/9443ab886276db8be110.json): description changed; 27 field(s) changed; signals: length_more_than_doubled
- [ai.achiral/mcp](deltas/2026-12-02/bd00e463865bbf9e027f.json): description changed, schema changed; 40 field(s) changed; signals: imperative_language_introduced, length_more_than_doubled, url_introduced **(notable)**
- [ai.agentapigate/agentapigate-mcp](deltas/2026-12-02/db2d4296f359addb82c6.json): count changed, tool added, tool removed; 10 tool(s) added; 4 tool(s) removed
- [ai.agentsrank/agentsrank](deltas/2026-12-02/e901088f2b853a367dca.json): count changed, description changed, tool added; 3 tool(s) added; 1 field(s) changed
- [ai.ahel/ahel](deltas/2026-12-02/f81cefdfba92e36c524a.json): count changed, description changed, schema changed, tool added; 1 tool(s) added; 31 field(s) changed; signals: imperative_language_introduced, length_more_than_doubled **(notable)**
- [ai.analyticslegends/sap-analytics](deltas/2026-12-02/44700875edd0c1c1f674.json): description changed, schema changed; 19 field(s) changed
- [ai.annsa/annsa](deltas/2026-12-02/59d41e60a9e6430b00b0.json): schema changed; 1 field(s) changed
- [ai.bankrolled/agent-hub](deltas/2026-12-02/5cc2518d652f586b7ba6.json): count changed, tool added; 1 tool(s) added
- [ai.beatra/beatra](deltas/2026-12-02/4f93d616eb97e76f800a.json): schema changed; 12 field(s) changed
- [ai.betslipdoctor/mcp](deltas/2026-12-02/f29327f2a9147dd897c0.json): description changed, schema changed; 35 field(s) changed; signals: length_more_than_doubled
- [ai.betterpost/server](deltas/2026-12-02/229d08d9b0c396cb5176.json): schema changed; 108 field(s) changed
- [ai.bittuitive.api/bittuitive](deltas/2026-12-02/c0c8c3bdf1cbda3c2fcd.json): description changed; 14 field(s) changed

Changes per day: [2026-11-26](deltas/2026-11-26/) 15, [2026-11-27](deltas/2026-11-27/) 8, [2026-11-28](deltas/2026-11-28/) 12, [2026-11-29](deltas/2026-11-29/) 9, [2026-11-30](deltas/2026-11-30/) 11, [2026-12-01](deltas/2026-12-01/) 15, [2026-12-02](deltas/2026-12-02/) 12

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
