# MCP Drift Observatory

First-hand observations of public [Model Context Protocol](https://modelcontextprotocol.io)
servers: what tools each one **declared**, byte-exactly, and when that declaration changed.

One commit per crawl cycle. A change to a server's tool surface appears as a diff.

## Latest crawl: 2026-12-31 02:03 UTC

33 of 371 observable servers changed their declared tools. Attempted 426: 371 observable, 43 auth-walled, 11 unreachable, 1 blocked.

- [ac.compare/air-conditioners](deltas/2026-12-31/1cf28775fc4a4e235114.json): description changed, schema changed; 8 field(s) changed; signals: length_more_than_doubled
- [ac.newscience/biotech-catalyst-calendar](deltas/2026-12-31/d192d754faeba1490571.json): count changed, description changed, schema changed, tool added; 4 tool(s) added; 9 field(s) changed
- [ac.newscience/clinical-trial-failures-2026](deltas/2026-12-31/86c9597ebc2ab1475e1b.json): description changed; 1 field(s) changed, wording only
- [ac.newscience/expected-trial-results](deltas/2026-12-31/ecfe577f39f0f0b4a46e.json): instructions changed; server instructions changed
- [ac.newscience/jpm-healthcare-conference-2027](deltas/2026-12-31/69206489f3160880cdda.json): schema changed; 5 field(s) changed
- [ac.newscience/pdufa-calendar](deltas/2026-12-31/af0085ca052f27a0b5b3.json): description changed; 1 field(s) changed, wording only
- [ae.hirevana/hirevana](deltas/2026-12-31/01b3942735c6361b52ff.json): description changed, instructions changed, schema changed; server instructions changed; 3 field(s) changed; signals: length_more_than_doubled
- [ae.ovation/properties](deltas/2026-12-31/15da461563e2f0eb1275.json): count changed, description changed, instructions changed, schema changed, tool added; 1 tool(s) added; server instructions changed; 9 field(s) changed; signals: length_more_than_doubled
- [ag.kaswari/kaswari-ag](deltas/2026-12-31/b78fc44936bbc1606569.json): count changed, description changed, schema changed, tool added; 2 tool(s) added; 5 field(s) changed
- [ai.agentcv/registry](deltas/2026-12-31/af8e31a192a004e7e14f.json): description changed, schema changed; 214 field(s) changed
- [ai.agenternet/agenternet](deltas/2026-12-31/beeb2493bc3dcbc18c12.json): schema changed; 36 field(s) changed
- [ai.agentsrank/agentsrank](deltas/2026-12-31/e901088f2b853a367dca.json): description changed; 1 field(s) changed, wording only
- [ai.agentsrank/agentsrank](deltas/2026-12-31/99484514b2aa4e8e4de7.json): description changed; 1 field(s) changed, wording only
- [ai.analyticslegends/sap-analytics](deltas/2026-12-31/44700875edd0c1c1f674.json): description changed, schema changed; 4 field(s) changed, wording only
- [ai.arcopolis/arcopolis](deltas/2026-12-31/e3e4252876463164e9b8.json): description changed, field changed, instructions changed; server instructions changed; 6 field(s) changed
- [ai.artistik/artistik](deltas/2026-12-31/c5becf1e868eb716d06e.json): annotation changed; 2 field(s) changed
- [ai.beliefstate/investor-research](deltas/2026-12-31/d29176e06366706dabab.json): description changed, schema changed; 13415 field(s) changed; signals: length_more_than_doubled, url_introduced
- [ai.bittuitive.api/bittuitive](deltas/2026-12-31/c0c8c3bdf1cbda3c2fcd.json): description changed, instructions changed, schema changed; server instructions changed; 92 field(s) changed
- [ai.bizplug/consulting.rethink-labs](deltas/2026-12-31/ff5e5c4ed171481cae91.json): field changed; 10 field(s) changed
- [ai.bolta/bolta](deltas/2026-12-31/d778496e2f9559f8f62c.json): description changed; 1 field(s) changed, wording only
- [ai.botpolis/botpolis](deltas/2026-12-31/d2c059b6d86edbd55070.json): annotation changed, description changed, field changed, schema changed; 6 field(s) changed; signals: length_more_than_doubled
- [ai.botpolis/botpolis](deltas/2026-12-31/c490315f4ff20e58f4f4.json): annotation changed, count changed, description changed, field changed, schema changed, tool added; 1 tool(s) added; 10 field(s) changed; signals: length_more_than_doubled
- [ai.botpolis/botpolis](deltas/2026-12-31/6be97a9183e0dab412d7.json): count changed, description changed, schema changed, tool added; 1 tool(s) added; 19 field(s) changed
- [ai.botpolis/botpolis](deltas/2026-12-31/645641dc99ad3294d536.json): count changed, schema changed, tool added; 2 tool(s) added; 18 field(s) changed
- [ai.botpolis/botpolis](deltas/2026-12-31/0fa60345e7fd5f8daf5c.json): annotation changed, count changed, description changed, field changed, schema changed, tool added; 3 tool(s) added; 83 field(s) changed; signals: length_more_than_doubled
- and 8 more in [`deltas/2026-12-31/`](deltas/2026-12-31/)

Changes per day: [2026-12-25](deltas/2026-12-25/) 23, [2026-12-26](deltas/2026-12-26/) 16, [2026-12-27](deltas/2026-12-27/) 18, [2026-12-28](deltas/2026-12-28/) 21, [2026-12-29](deltas/2026-12-29/) 27, [2026-12-30](deltas/2026-12-30/) 35, [2026-12-31](deltas/2026-12-31/) 33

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
