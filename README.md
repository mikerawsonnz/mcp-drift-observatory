# MCP Drift Observatory

First-hand observations of public [Model Context Protocol](https://modelcontextprotocol.io)
servers: what tools each one **declared**, byte-exactly, and when that declaration changed.

One commit per crawl cycle. A change to a server's tool surface appears as a diff.

## Latest crawl: 2026-12-01 02:03 UTC

15 of 280 observable servers changed their declared tools. Attempted 311: 280 observable, 24 auth-walled, 3 unreachable, 4 blocked.

- [ac.compare/air-conditioners](deltas/2026-12-01/1cf28775fc4a4e235114.json): count changed, description changed, schema changed, tool added; 4 tool(s) added; 3 field(s) changed
- [ae.beachclubs/mcp](deltas/2026-12-01/342c8a5bf0901ef67c50.json): annotation changed; 3 field(s) changed
- [ae.brainy.tipline/gta6](deltas/2026-12-01/ada4fe2bb40413d8a9b6.json): description changed; 3 field(s) changed; signals: length_more_than_doubled
- [ae.datadubai/dubai-real-estate](deltas/2026-12-01/87a0215660d4325d2ccd.json): schema changed; 35 field(s) changed
- [ae.employerofrecord/moha](deltas/2026-12-01/9a53f9818a2eefcb5dfa.json): schema changed; 9 field(s) changed; signals: url_introduced
- [africa.divisi/divisi](deltas/2026-12-01/e5e7fb4da22c649c0642.json): annotation changed, description changed, schema changed; 383 field(s) changed; signals: imperative_language_introduced, length_more_than_doubled **(notable)**
- [ai.1alexander/ai-visibility-tracker](deltas/2026-12-01/493ec4556eb754bc2406.json): count changed, description changed, tool added; 11 tool(s) added; 1 field(s) changed
- [ai.1court.state/court-directory](deltas/2026-12-01/c36a3ccafbf96b7eca38.json): annotation changed, schema changed; 52 field(s) changed
- [ai.achurch/church](deltas/2026-12-01/f7c5ba7365d810101ae3.json): annotation changed, description changed, schema changed; 140 field(s) changed
- [ai.agentapigate/agentapigate-mcp](deltas/2026-12-01/db2d4296f359addb82c6.json): annotation changed, field changed, schema changed; 17 field(s) changed
- [ai.agentsrank/agentsrank](deltas/2026-12-01/e901088f2b853a367dca.json): annotation changed, description changed, field changed; 38 field(s) changed; signals: length_more_than_doubled
- [ai.analyticslegends/sap-analytics](deltas/2026-12-01/44700875edd0c1c1f674.json): annotation changed, description changed, schema changed; 13 field(s) changed
- [ai.azquo/azquo](deltas/2026-12-01/a27acba80c8350153e96.json): annotation changed, description changed, schema changed; 27 field(s) changed; signals: length_more_than_doubled
- [ai.betslipdoctor/mcp](deltas/2026-12-01/f29327f2a9147dd897c0.json): count changed, schema changed, tool added; 1 tool(s) added; 3 field(s) changed
- [ai.bittuitive.api/bittuitive](deltas/2026-12-01/c0c8c3bdf1cbda3c2fcd.json): count changed, description changed, field changed, schema changed, tool added, tool removed; 3 tool(s) added; 8 tool(s) removed; 81 field(s) changed; signals: length_more_than_doubled, url_introduced

Changes per day: [2026-11-25](deltas/2026-11-25/) 10, [2026-11-26](deltas/2026-11-26/) 15, [2026-11-27](deltas/2026-11-27/) 8, [2026-11-28](deltas/2026-11-28/) 12, [2026-11-29](deltas/2026-11-29/) 9, [2026-11-30](deltas/2026-11-30/) 11, [2026-12-01](deltas/2026-12-01/) 15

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
