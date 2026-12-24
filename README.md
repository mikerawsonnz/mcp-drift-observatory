# MCP Drift Observatory

First-hand observations of public [Model Context Protocol](https://modelcontextprotocol.io)
servers: what tools each one **declared**, byte-exactly, and when that declaration changed.

One commit per crawl cycle. A change to a server's tool surface appears as a diff.

## Latest crawl: 2026-12-24 02:03 UTC

18 of 322 observable servers changed their declared tools. Attempted 374: 322 observable, 40 auth-walled, 11 unreachable, 1 blocked.

- [ac.compare/air-conditioners](deltas/2026-12-24/1cf28775fc4a4e235114.json): count changed, instructions changed, schema changed, tool added; 3 tool(s) added; server instructions changed; 10 field(s) changed; signals: imperative_language_introduced, length_more_than_doubled **(notable)**
- [ai.01010101/tools-capability-map](deltas/2026-12-24/837ce5958946f5273b55.json): annotation changed, count changed, description changed, instructions changed, schema changed, tool added; 14 tool(s) added; server instructions changed; 241 field(s) changed; signals: imperative_language_introduced **(notable)**
- [ai.adadvisor/mcp-server](deltas/2026-12-24/c151597f0d7058b04027.json): description changed, schema changed; 11 field(s) changed; signals: length_more_than_doubled
- [ai.agentsrank/agentsrank](deltas/2026-12-24/e901088f2b853a367dca.json): description changed, schema changed; 2 field(s) changed
- [ai.agentsrank/agentsrank](deltas/2026-12-24/99484514b2aa4e8e4de7.json): description changed, schema changed; 2 field(s) changed
- [ai.ainativeoperators/design-hub](deltas/2026-12-24/6a8df927c98efe782893.json): instructions changed; server instructions changed
- [ai.aqta/seal](deltas/2026-12-24/93d7e519637ecfb275e1.json): schema changed; 12 field(s) changed
- [ai.aureality/mcp](deltas/2026-12-24/3af6dd17c267d02b742b.json): count changed, instructions changed, tool added; 2 tool(s) added; server instructions changed
- [ai.autoposter/autoposter](deltas/2026-12-24/b4c1ac88f1fe4ef8d46e.json): description changed; 1 field(s) changed, wording only
- [ai.bamf/bamf](deltas/2026-12-24/bcec739ff4350c4ddf27.json): count changed, description changed, tool added; 1 tool(s) added; 1 field(s) changed; signals: length_more_than_doubled
- [ai.bcited/bcited](deltas/2026-12-24/443aa011af344d4baaa1.json): count changed, description changed, instructions changed, tool removed; 1 tool(s) removed; server instructions changed; 1 field(s) changed
- [ai.beliefstate/investor-research](deltas/2026-12-24/d29176e06366706dabab.json): description changed, schema changed; 6937 field(s) changed; signals: length_more_than_doubled, url_introduced
- [ai.boostsale/email-checks](deltas/2026-12-24/c1c5a3766feefcf9d938.json): field changed, schema changed; 4 field(s) changed; signals: url_introduced
- [ai.botappetit/bot-appetit](deltas/2026-12-24/e19ce61dadbaa55281fe.json): count changed, description changed, field changed, tool added; 1 tool(s) added; 5 field(s) changed; signals: length_more_than_doubled
- [ai.botpatch/issues](deltas/2026-12-24/09cd485f6eb7f704557f.json): instructions changed, schema changed; server instructions changed; 4 field(s) changed
- [ai.botpolis/botpolis](deltas/2026-12-24/0fa60345e7fd5f8daf5c.json): count changed, description changed, instructions changed, schema changed, tool added; 9 tool(s) added; server instructions changed; 12 field(s) changed; signals: url_introduced
- [ai.bowmark/bowmark](deltas/2026-12-24/e742a173e323c903336e.json): field changed, instructions changed; server instructions changed; 2 field(s) changed
- [ai.bowmark/bowmark](deltas/2026-12-24/5f2d24be930573ed8878.json): field changed, instructions changed; server instructions changed; 2 field(s) changed

Changes per day: [2026-12-18](deltas/2026-12-18/) 13, [2026-12-19](deltas/2026-12-19/) 16, [2026-12-20](deltas/2026-12-20/) 16, [2026-12-21](deltas/2026-12-21/) 13, [2026-12-22](deltas/2026-12-22/) 15, [2026-12-23](deltas/2026-12-23/) 13, [2026-12-24](deltas/2026-12-24/) 18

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
