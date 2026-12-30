# MCP Drift Observatory

First-hand observations of public [Model Context Protocol](https://modelcontextprotocol.io)
servers: what tools each one **declared**, byte-exactly, and when that declaration changed.

One commit per crawl cycle. A change to a server's tool surface appears as a diff.

## Latest crawl: 2026-12-30 02:03 UTC

35 of 364 observable servers changed their declared tools. Attempted 423: 364 observable, 42 auth-walled, 17 unreachable, 0 blocked.

- [ac.compare/air-conditioners](deltas/2026-12-30/1cf28775fc4a4e235114.json): description changed, instructions changed, schema changed; server instructions changed; 41 field(s) changed; signals: length_more_than_doubled
- [ac.newscience/biotech-catalyst-calendar](deltas/2026-12-30/d192d754faeba1490571.json): count changed, description changed, schema changed, tool added; 1 tool(s) added; 17 field(s) changed
- [ac.newscience/drugs-in-development](deltas/2026-12-30/a9e1c8646e67e9ab6d1e.json): count changed, instructions changed, schema changed, tool added; 1 tool(s) added; server instructions changed; 2 field(s) changed
- [ac.newscience/jpm-healthcare-conference-2027](deltas/2026-12-30/69206489f3160880cdda.json): count changed, description changed, instructions changed, schema changed, tool added; 1 tool(s) added; server instructions changed; 2 field(s) changed
- [ac.newscience/pdufa-calendar](deltas/2026-12-30/af0085ca052f27a0b5b3.json): description changed; 1 field(s) changed, wording only
- [ae.alexeysound/alexey-sound](deltas/2026-12-30/db4a249681730aaf931f.json): description changed; 1 field(s) changed, wording only
- [ae.brainy/brainy-48](deltas/2026-12-30/469089a5676175c4aa62.json): schema changed; 18 field(s) changed, wording only
- [ae.ovation/properties](deltas/2026-12-30/15da461563e2f0eb1275.json): count changed, description changed, instructions changed, tool added; 6 tool(s) added; server instructions changed; 11 field(s) changed; signals: url_introduced
- [africa.divisi/divisi](deltas/2026-12-30/e5e7fb4da22c649c0642.json): count changed, description changed, schema changed, tool removed; 6 tool(s) removed; 76 field(s) changed; signals: length_more_than_doubled
- [ai.88bookings/88bookings](deltas/2026-12-30/5e165ad08d0495c48d29.json): annotation changed; 4 field(s) changed
- [ai.a2uicatalog/catalog](deltas/2026-12-30/57663a025cf9685e6622.json): description changed, field changed, instructions changed, schema changed; server instructions changed; 30 field(s) changed
- [ai.achurch/church](deltas/2026-12-30/f7c5ba7365d810101ae3.json): schema changed; 9 field(s) changed, wording only
- [ai.adadvisor/mcp-server](deltas/2026-12-30/c151597f0d7058b04027.json): count changed, description changed, schema changed, tool added; 2 tool(s) added; 3 field(s) changed
- [ai.agentboard/agentboard](deltas/2026-12-30/89334b6ae3243e4e2df6.json): description changed, field changed, schema changed; 15 field(s) changed
- [ai.agenternet/agenternet](deltas/2026-12-30/beeb2493bc3dcbc18c12.json): schema changed; 18 field(s) changed
- [ai.agentgates/compute](deltas/2026-12-30/8e123eb71203886e049b.json): instructions changed; server instructions changed
- [ai.ai-assaymark/assaymark](deltas/2026-12-30/9e96e8d3012afa3374e7.json): description changed, schema changed; 2 field(s) changed, wording only; signals: length_more_than_doubled
- [ai.aizona/directory](deltas/2026-12-30/b03a888ff3229aff3e64.json): schema changed; 7 field(s) changed
- [ai.arcopolis/arcopolis](deltas/2026-12-30/e3e4252876463164e9b8.json): field changed, instructions changed; server instructions changed; 4 field(s) changed
- [ai.bamf/bamf](deltas/2026-12-30/bcec739ff4350c4ddf27.json): description changed, schema changed; 41 field(s) changed
- [ai.bankrolled/agent-hub](deltas/2026-12-30/5cc2518d652f586b7ba6.json): description changed, instructions changed; server instructions changed; 1 field(s) changed; signals: url_introduced
- [ai.bazichart/bazichart-mcp](deltas/2026-12-30/8c0310faf30ab6446407.json): description changed, schema changed; 4 field(s) changed
- [ai.beatra/beatra](deltas/2026-12-30/4f93d616eb97e76f800a.json): description changed, schema changed; 4 field(s) changed
- [ai.benchgecko/benchgecko](deltas/2026-12-30/56f5b171802c0f6cbf4c.json): description changed, schema changed; 13 field(s) changed, wording only; signals: length_more_than_doubled
- [ai.bizplug/consulting.rethink-labs](deltas/2026-12-30/ff5e5c4ed171481cae91.json): description changed, field changed, instructions changed, schema changed; server instructions changed; 15 field(s) changed; signals: length_more_than_doubled
- and 10 more in [`deltas/2026-12-30/`](deltas/2026-12-30/)

Changes per day: [2026-12-24](deltas/2026-12-24/) 18, [2026-12-25](deltas/2026-12-25/) 23, [2026-12-26](deltas/2026-12-26/) 16, [2026-12-27](deltas/2026-12-27/) 18, [2026-12-28](deltas/2026-12-28/) 21, [2026-12-29](deltas/2026-12-29/) 27, [2026-12-30](deltas/2026-12-30/) 35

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
