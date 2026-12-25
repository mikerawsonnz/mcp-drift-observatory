# MCP Drift Observatory

First-hand observations of public [Model Context Protocol](https://modelcontextprotocol.io)
servers: what tools each one **declared**, byte-exactly, and when that declaration changed.

One commit per crawl cycle. A change to a server's tool surface appears as a diff.

## Latest crawl: 2026-12-25 02:04 UTC

23 of 321 observable servers changed their declared tools. Attempted 445: 321 observable, 92 auth-walled, 27 unreachable, 5 blocked.

- [ac.compare/air-conditioners](deltas/2026-12-25/1cf28775fc4a4e235114.json): annotation changed, count changed, description changed, field changed, instructions changed, schema changed, tool added; 3 tool(s) added; server instructions changed; 5 field(s) changed
- [ac.mizan/registry](deltas/2026-12-25/70c77423ed2d6ce6e69e.json): schema changed; 9 field(s) changed; signals: length_more_than_doubled
- [ae.brainy/grocery-prices](deltas/2026-12-25/f6d1febd0eda9114989e.json): description changed; 3 field(s) changed, wording only
- [ae.brainy/grocery-prices](deltas/2026-12-25/9443ab886276db8be110.json): schema changed; 14 field(s) changed; signals: length_more_than_doubled
- [agency.thirdhemisphere/ai-authority-index](deltas/2026-12-25/b750b5af8da6e753c90e.json): instructions changed; server instructions changed; signals: url_introduced
- [ai.agentboard/agentboard](deltas/2026-12-25/89334b6ae3243e4e2df6.json): count changed, description changed, instructions changed, schema changed, tool added; 2 tool(s) added; server instructions changed; 35 field(s) changed; signals: url_introduced
- [ai.agenternet/agenternet](deltas/2026-12-25/beeb2493bc3dcbc18c12.json): schema changed; 2 field(s) changed
- [ai.agenticfabricationnetwork/ufp](deltas/2026-12-25/db3010688319f7ebe01c.json): field changed; 6 field(s) changed
- [ai.agenticplug/agent-ready-report](deltas/2026-12-25/9401a81874daab05fd72.json): description changed, schema changed; 33 field(s) changed; signals: length_more_than_doubled
- [ai.arcreport/ask](deltas/2026-12-25/5990de195db11012fcfb.json): annotation changed, description changed, field changed; 29 field(s) changed, wording only
- [ai.arcreport/mcp](deltas/2026-12-25/5b7f6412bf3c3e91b70c.json): description changed, instructions changed; server instructions changed; 2 field(s) changed
- [ai.beatra/beatra](deltas/2026-12-25/4f93d616eb97e76f800a.json): description changed, schema changed; 2 field(s) changed, wording only
- [ai.betterpost/server](deltas/2026-12-25/229d08d9b0c396cb5176.json): description changed; 1 field(s) changed, wording only
- [ai.bettershell/resume-builder](deltas/2026-12-25/68243e6e3554c247bb83.json): instructions changed, schema changed; server instructions changed; 1 field(s) changed; signals: length_more_than_doubled
- [ai.bittuitive.api/bittuitive](deltas/2026-12-25/c0c8c3bdf1cbda3c2fcd.json): description changed, schema changed; 52 field(s) changed, wording only
- [ai.bizmoon/regulatory](deltas/2026-12-25/60513f782b423d70a731.json): description changed; 1 field(s) changed, wording only
- [ai.bizplug/consulting.rethink-labs](deltas/2026-12-25/ff5e5c4ed171481cae91.json): field changed; 8 field(s) changed
- [ai.bolta/bolta](deltas/2026-12-25/d778496e2f9559f8f62c.json): count changed, schema changed, tool added; 1 tool(s) added; 162 field(s) changed
- [ai.bordet/bordet](deltas/2026-12-25/b6645c04a8099c1d0c84.json): count changed, description changed, tool added; 2 tool(s) added; 2 field(s) changed
- [ai.botappetit/bot-appetit](deltas/2026-12-25/e19ce61dadbaa55281fe.json): description changed, schema changed; 6 field(s) changed
- [ai.botpatch/issues](deltas/2026-12-25/09cd485f6eb7f704557f.json): description changed, instructions changed; server instructions changed; 1 field(s) changed; signals: url_introduced
- [ai.bowmark/bowmark](deltas/2026-12-25/5f2d24be930573ed8878.json): description changed, schema changed; 16 field(s) changed
- [ai.bowmark/bowmark](deltas/2026-12-25/e742a173e323c903336e.json): description changed, schema changed; 16 field(s) changed

Changes per day: [2026-12-19](deltas/2026-12-19/) 16, [2026-12-20](deltas/2026-12-20/) 16, [2026-12-21](deltas/2026-12-21/) 13, [2026-12-22](deltas/2026-12-22/) 15, [2026-12-23](deltas/2026-12-23/) 13, [2026-12-24](deltas/2026-12-24/) 18, [2026-12-25](deltas/2026-12-25/) 23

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
