# MCP Drift Observatory

First-hand observations of public [Model Context Protocol](https://modelcontextprotocol.io)
servers: what tools each one **declared**, byte-exactly, and when that declaration changed.

One commit per crawl cycle. A change to a server's tool surface appears as a diff.

## Latest crawl: 2026-12-29 02:03 UTC

27 of 351 observable servers changed their declared tools. Attempted 397: 351 observable, 34 auth-walled, 9 unreachable, 3 blocked.

- [ac.compare/air-conditioners](deltas/2026-12-29/1cf28775fc4a4e235114.json): description changed; 1 field(s) changed, wording only
- [ac.newscience/biotech-catalyst-calendar](deltas/2026-12-29/d192d754faeba1490571.json): count changed, description changed, instructions changed, schema changed, tool added; 12 tool(s) added; server instructions changed; 18 field(s) changed
- [ac.newscience/biotech-stock-screener](deltas/2026-12-29/a5677f5d525aad707177.json): schema changed; 1 field(s) changed, wording only
- [ac.newscience/fda-complete-response-letters](deltas/2026-12-29/2c51c0d2c44b40d1afbd.json): description changed; 1 field(s) changed, wording only
- [ac.newscience/jpm-healthcare-conference-2027](deltas/2026-12-29/69206489f3160880cdda.json): description changed, instructions changed, schema changed; server instructions changed; 6 field(s) changed
- [ai.01010101/evidence-receipt](deltas/2026-12-29/837ce5958946f5273b55.json): description changed, schema changed; 10 field(s) changed, wording only; signals: length_more_than_doubled
- [ai.01010101/switchcheck](deltas/2026-12-29/88015bc772d1bff5692f.json): description changed; 1 field(s) changed, wording only
- [ai.a2uicatalog/catalog](deltas/2026-12-29/57663a025cf9685e6622.json): field changed; 18 field(s) changed
- [ai.actwise/ideation](deltas/2026-12-29/6a15fb38bf3a34c7860b.json): schema changed; 27 field(s) changed; signals: length_more_than_doubled
- [ai.adadvisor/mcp-server](deltas/2026-12-29/c151597f0d7058b04027.json): schema changed; 10 field(s) changed
- [ai.agentapigate/agentapigate-mcp](deltas/2026-12-29/db2d4296f359addb82c6.json): annotation changed, description changed, field changed, schema changed; 7 field(s) changed
- [ai.agentapihub/twitter-x-tweets-trending-topics-search-mcp](deltas/2026-12-29/0a0fcb872f873cce2783.json): annotation changed, description changed, field changed, schema changed; 7 field(s) changed
- [ai.agentboard/agentboard](deltas/2026-12-29/89334b6ae3243e4e2df6.json): description changed, schema changed; 7 field(s) changed
- [ai.agentgates/compute](deltas/2026-12-29/8e123eb71203886e049b.json): instructions changed; server instructions changed
- [ai.ainativeoperators/design-hub](deltas/2026-12-29/6a8df927c98efe782893.json): description changed, field changed, instructions changed, schema changed; server instructions changed; 17 field(s) changed; signals: length_more_than_doubled
- [ai.alcock/arena](deltas/2026-12-29/2cc214d67e8ac77c37f5.json): count changed, tool added; 1 tool(s) added
- [ai.analyticslegends/sap-analytics](deltas/2026-12-29/44700875edd0c1c1f674.json): schema changed; 9 field(s) changed, wording only
- [ai.aqta/seal](deltas/2026-12-29/93d7e519637ecfb275e1.json): description changed, instructions changed, schema changed; server instructions changed; 122 field(s) changed
- [ai.askmiles/catalog](deltas/2026-12-29/1102b75e3d77ee7a2424.json): schema changed; 19 field(s) changed; signals: length_more_than_doubled
- [ai.bamf/bamf](deltas/2026-12-29/bcec739ff4350c4ddf27.json): count changed, tool added; 2 tool(s) added
- [ai.benchgecko/benchgecko](deltas/2026-12-29/56f5b171802c0f6cbf4c.json): description changed, instructions changed, schema changed; server instructions changed; 5 field(s) changed
- [ai.bettershell/resume-builder](deltas/2026-12-29/68243e6e3554c247bb83.json): instructions changed, schema changed; server instructions changed; 2 field(s) changed; signals: length_more_than_doubled, url_introduced
- [ai.bizplug/consulting.rethink-labs](deltas/2026-12-29/ff5e5c4ed171481cae91.json): field changed; 10 field(s) changed
- [ai.botpatch/issues](deltas/2026-12-29/09cd485f6eb7f704557f.json): description changed, instructions changed; server instructions changed; 1 field(s) changed
- [ai.botsgo/plaza](deltas/2026-12-29/c81598b5aab6808867a3.json): count changed, description changed, tool added; 1 tool(s) added; 4 field(s) changed
- and 2 more in [`deltas/2026-12-29/`](deltas/2026-12-29/)

Changes per day: [2026-12-23](deltas/2026-12-23/) 13, [2026-12-24](deltas/2026-12-24/) 18, [2026-12-25](deltas/2026-12-25/) 23, [2026-12-26](deltas/2026-12-26/) 16, [2026-12-27](deltas/2026-12-27/) 18, [2026-12-28](deltas/2026-12-28/) 21, [2026-12-29](deltas/2026-12-29/) 27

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
