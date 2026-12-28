# MCP Drift Observatory

First-hand observations of public [Model Context Protocol](https://modelcontextprotocol.io)
servers: what tools each one **declared**, byte-exactly, and when that declaration changed.

One commit per crawl cycle. A change to a server's tool surface appears as a diff.

## Latest crawl: 2026-12-28 02:04 UTC

21 of 345 observable servers changed their declared tools. Attempted 396: 345 observable, 41 auth-walled, 10 unreachable, 0 blocked.

- [ac.compare/air-conditioners](deltas/2026-12-28/1cf28775fc4a4e235114.json): annotation changed, description changed, field changed, schema changed; 101 field(s) changed
- [ac.mizan/registry](deltas/2026-12-28/70c77423ed2d6ce6e69e.json): instructions changed; server instructions changed
- [ac.newscience/biotech-catalyst-calendar](deltas/2026-12-28/d192d754faeba1490571.json): count changed, description changed, instructions changed, schema changed, tool added; 17 tool(s) added; server instructions changed; 42 field(s) changed; signals: length_more_than_doubled, url_introduced
- [ac.newscience/pdufa-calendar](deltas/2026-12-28/af0085ca052f27a0b5b3.json): description changed, instructions changed; server instructions changed; 1 field(s) changed
- [agency.thebureauoflostcontext/bureau-public](deltas/2026-12-28/321ca19fc709af047cf0.json): schema changed; 9 field(s) changed, wording only
- [ai.achiral/mcp](deltas/2026-12-28/bd00e463865bbf9e027f.json): schema changed; 3 field(s) changed
- [ai.agenternet/agenternet](deltas/2026-12-28/beeb2493bc3dcbc18c12.json): description changed, schema changed; 42 field(s) changed
- [ai.agentgates/compute](deltas/2026-12-28/8e123eb71203886e049b.json): instructions changed; server instructions changed; signals: url_introduced
- [ai.agenticfabricationnetwork/ufp](deltas/2026-12-28/db3010688319f7ebe01c.json): description changed, field changed, instructions changed, schema changed; server instructions changed; 11 field(s) changed
- [ai.agentsrank/agentsrank](deltas/2026-12-28/99484514b2aa4e8e4de7.json): schema changed; 12 field(s) changed
- [ai.agentsrank/agentsrank](deltas/2026-12-28/e901088f2b853a367dca.json): schema changed; 12 field(s) changed
- [ai.beatra/beatra](deltas/2026-12-28/4f93d616eb97e76f800a.json): schema changed; 14 field(s) changed
- [ai.beliefstate/investor-research](deltas/2026-12-28/d29176e06366706dabab.json): description changed, schema changed; 35 field(s) changed, wording only; signals: length_more_than_doubled
- [ai.bizmoon/regulatory](deltas/2026-12-28/60513f782b423d70a731.json): description changed; 6 field(s) changed, wording only
- [ai.bizplug/consulting.rethink-labs](deltas/2026-12-28/ff5e5c4ed171481cae91.json): count changed, field changed, instructions changed, tool added; 2 tool(s) added; server instructions changed; 8 field(s) changed
- [ai.blinibot/agent-lounge](deltas/2026-12-28/2d2aedf9df2bc523fbb6.json): description changed; 1 field(s) changed, wording only
- [ai.bolta/bolta](deltas/2026-12-28/d778496e2f9559f8f62c.json): annotation changed, description changed; 2 field(s) changed
- [ai.botappetit/bot-appetit](deltas/2026-12-28/e19ce61dadbaa55281fe.json): description changed, schema changed; 2 field(s) changed, wording only
- [ai.botpolis/botpolis](deltas/2026-12-28/d2c059b6d86edbd55070.json): schema changed; 3 field(s) changed
- [ai.botpolis/botpolis](deltas/2026-12-28/c490315f4ff20e58f4f4.json): schema changed; 3 field(s) changed
- [ai.botpolis/botpolis](deltas/2026-12-28/0fa60345e7fd5f8daf5c.json): count changed, description changed, schema changed, tool added; 3 tool(s) added; 10 field(s) changed; signals: length_more_than_doubled

Changes per day: [2026-12-22](deltas/2026-12-22/) 15, [2026-12-23](deltas/2026-12-23/) 13, [2026-12-24](deltas/2026-12-24/) 18, [2026-12-25](deltas/2026-12-25/) 23, [2026-12-26](deltas/2026-12-26/) 16, [2026-12-27](deltas/2026-12-27/) 18, [2026-12-28](deltas/2026-12-28/) 21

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
