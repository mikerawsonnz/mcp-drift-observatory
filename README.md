# MCP Drift Observatory

First-hand observations of public [Model Context Protocol](https://modelcontextprotocol.io)
servers: what tools each one **declared**, byte-exactly, and when that declaration changed.

One commit per crawl cycle. A change to a server's tool surface appears as a diff.

## Latest crawl: 2027-01-01 02:03 UTC

34 of 370 observable servers changed their declared tools. Attempted 500: 370 observable, 96 auth-walled, 29 unreachable, 5 blocked.

- [ac.compare/air-conditioners](deltas/2027-01-01/1cf28775fc4a4e235114.json): annotation changed, count changed, description changed, field changed, instructions changed, schema changed, tool added; 3 tool(s) added; server instructions changed; 66 field(s) changed; signals: length_more_than_doubled
- [ac.mizan/registry](deltas/2027-01-01/70c77423ed2d6ce6e69e.json): schema changed; 1 field(s) changed
- [ac.newscience/biotech-catalyst-calendar](deltas/2027-01-01/d192d754faeba1490571.json): count changed, description changed, tool added; 2 tool(s) added; 3 field(s) changed
- [ac.newscience/jpm-healthcare-conference-2027](deltas/2027-01-01/69206489f3160880cdda.json): count changed, instructions changed, tool added; 1 tool(s) added; server instructions changed
- [ac.newscience/scientific-discovery-evaluator](deltas/2027-01-01/665b18b9c68e0c982c26.json): count changed, description changed, instructions changed, tool added; 2 tool(s) added; server instructions changed; 3 field(s) changed
- [ae.ovation/properties](deltas/2027-01-01/15da461563e2f0eb1275.json): annotation changed, description changed, instructions changed, schema changed; server instructions changed; 15 field(s) changed; signals: url_introduced
- [aero.events/events](deltas/2027-01-01/0ab3287c5fc33c6e22e5.json): description changed; 1 field(s) changed, wording only
- [africa.divisi/divisi](deltas/2027-01-01/e5e7fb4da22c649c0642.json): annotation changed, count changed, description changed, field changed, instructions changed, schema changed, tool added, tool removed; 2 tool(s) added; 9 tool(s) removed; server instructions changed; 2891 field(s) changed; signals: length_more_than_doubled
- [africa.divisi/divisi](deltas/2027-01-01/f531ea61a1ec1edb33e6.json): annotation changed, count changed, description changed, field changed, instructions changed, schema changed, tool added, tool removed; 2 tool(s) added; 9 tool(s) removed; server instructions changed; 2891 field(s) changed; signals: length_more_than_doubled
- [ai.1alexander/ai-visibility-tracker](deltas/2027-01-01/493ec4556eb754bc2406.json): count changed, description changed, schema changed, tool added; 5 tool(s) added; 22 field(s) changed
- [ai.1alexander/ai-visibility-tracker](deltas/2027-01-01/40420f710163e847f061.json): count changed, description changed, schema changed, tool added; 5 tool(s) added; 22 field(s) changed
- [ai.1alexander/watchfire](deltas/2027-01-01/c4caa8da979b3a49058f.json): count changed, description changed, schema changed, tool added; 5 tool(s) added; 22 field(s) changed
- [ai.4lines/3d-floor-plans](deltas/2027-01-01/b866b2c8a6a813d6c9be.json): description changed; 16 field(s) changed, wording only
- [ai.agentasy/cronjob](deltas/2027-01-01/4032322e3d32d36b8436.json): count changed, description changed, field changed, instructions changed, schema changed, tool added; 12 tool(s) added; server instructions changed; 104 field(s) changed; signals: credential_shaped_string_introduced **(notable)**
- [ai.agenticfabricationnetwork/ufp](deltas/2027-01-01/db3010688319f7ebe01c.json): description changed, field changed, schema changed; 37 field(s) changed; signals: length_more_than_doubled
- [ai.agentsrank/agentsrank](deltas/2027-01-01/e901088f2b853a367dca.json): count changed, description changed, instructions changed, schema changed, tool added; 1 tool(s) added; server instructions changed; 8 field(s) changed
- [ai.agentsrank/agentsrank](deltas/2027-01-01/99484514b2aa4e8e4de7.json): count changed, description changed, instructions changed, schema changed, tool added; 1 tool(s) added; server instructions changed; 8 field(s) changed
- [ai.aient/advisories](deltas/2027-01-01/09f325a10f05d42c23d2.json): annotation changed, field changed; 10 field(s) changed
- [ai.aizona/directory](deltas/2027-01-01/b03a888ff3229aff3e64.json): count changed, description changed, instructions changed, schema changed, tool added, tool removed; 1 tool(s) added; 2 tool(s) removed; server instructions changed; 83 field(s) changed; signals: length_more_than_doubled
- [ai.annsa/annsa](deltas/2027-01-01/59d41e60a9e6430b00b0.json): description changed, schema changed; 9 field(s) changed
- [ai.apexrunner/signals](deltas/2027-01-01/d855f635094083c31457.json): description changed; 49 field(s) changed, wording only
- [ai.arcopolis/arcopolis](deltas/2027-01-01/e3e4252876463164e9b8.json): field changed; 1 field(s) changed
- [ai.ataccama.dataservices/data-services](deltas/2027-01-01/7e1364b7d4f5926e09a8.json): description changed; 1 field(s) changed, wording only
- [ai.bamf/bamf](deltas/2027-01-01/bcec739ff4350c4ddf27.json): description changed, schema changed; 4 field(s) changed
- [ai.beatra/beatra](deltas/2027-01-01/4f93d616eb97e76f800a.json): schema changed; 190 field(s) changed
- and 9 more in [`deltas/2027-01-01/`](deltas/2027-01-01/)

Changes per day: [2026-12-26](deltas/2026-12-26/) 16, [2026-12-27](deltas/2026-12-27/) 18, [2026-12-28](deltas/2026-12-28/) 21, [2026-12-29](deltas/2026-12-29/) 27, [2026-12-30](deltas/2026-12-30/) 35, [2026-12-31](deltas/2026-12-31/) 33, [2027-01-01](deltas/2027-01-01/) 34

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
