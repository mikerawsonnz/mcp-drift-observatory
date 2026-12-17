# MCP Drift Observatory

First-hand observations of public [Model Context Protocol](https://modelcontextprotocol.io)
servers: what tools each one **declared**, byte-exactly, and when that declaration changed.

One commit per crawl cycle. A change to a server's tool surface appears as a diff.

## Latest crawl: 2026-12-17 02:04 UTC

19 of 304 observable servers changed their declared tools. Attempted 354: 304 observable, 36 auth-walled, 13 unreachable, 1 blocked.

- [academy.jasonlau/classes](deltas/2026-12-17/15337cee6b084a9a8e15.json): description changed, instructions changed, schema changed; server instructions changed; 5 field(s) changed
- [ae.hirevana/hirevana](deltas/2026-12-17/01b3942735c6361b52ff.json): instructions changed, schema changed; server instructions changed; 3 field(s) changed
- [africa.transfersco/fares](deltas/2026-12-17/4456ca3e05c1f2720631.json): count changed, description changed, instructions changed, schema changed, tool added; 1 tool(s) added; server instructions changed; 8 field(s) changed; signals: length_more_than_doubled
- [ai.1alexander/ai-visibility-tracker](deltas/2026-12-17/493ec4556eb754bc2406.json): count changed, description changed, instructions changed, schema changed, tool added; 2 tool(s) added; server instructions changed; 13 field(s) changed; signals: length_more_than_doubled
- [ai.1alexander/ai-visibility-tracker](deltas/2026-12-17/40420f710163e847f061.json): count changed, description changed, instructions changed, schema changed, tool added; 2 tool(s) added; server instructions changed; 13 field(s) changed; signals: length_more_than_doubled
- [ai.1alexander/watchfire](deltas/2026-12-17/c4caa8da979b3a49058f.json): count changed, description changed, instructions changed, schema changed, tool added; 2 tool(s) added; server instructions changed; 13 field(s) changed; signals: length_more_than_doubled
- [ai.achurch/church](deltas/2026-12-17/f7c5ba7365d810101ae3.json): description changed; 2 field(s) changed, wording only
- [ai.agentgates/compute](deltas/2026-12-17/8e123eb71203886e049b.json): instructions changed; server instructions changed
- [ai.agenticfabricationnetwork/ufp](deltas/2026-12-17/db3010688319f7ebe01c.json): description changed; 1 field(s) changed, wording only
- [ai.aislabs/cve](deltas/2026-12-17/feb229ac0da36d41cb04.json): count changed, tool added, tool removed; 3 tool(s) added; 1 tool(s) removed; signals: url_introduced
- [ai.annsa/annsa](deltas/2026-12-17/59d41e60a9e6430b00b0.json): schema changed; 16 field(s) changed
- [ai.augmap/maps](deltas/2026-12-17/84a4400d881dca99e201.json): schema changed; 7 field(s) changed
- [ai.azwell.apps.cytric/cytrix](deltas/2026-12-17/81590e55e660437fa0c5.json): count changed, description changed, instructions changed, schema changed, tool added; 3 tool(s) added; server instructions changed; 3 field(s) changed; signals: length_more_than_doubled
- [ai.bamf/bamf](deltas/2026-12-17/bcec739ff4350c4ddf27.json): count changed, description changed, tool added; 2 tool(s) added; 2 field(s) changed; signals: length_more_than_doubled
- [ai.beliefstate/investor-research](deltas/2026-12-17/d29176e06366706dabab.json): schema changed; 5 field(s) changed
- [ai.bittuitive.api/bittuitive](deltas/2026-12-17/c0c8c3bdf1cbda3c2fcd.json): description changed, schema changed; 21 field(s) changed
- [ai.botpatch/issues](deltas/2026-12-17/09cd485f6eb7f704557f.json): description changed, instructions changed; server instructions changed; 1 field(s) changed
- [ai.bowmark/bowmark](deltas/2026-12-17/e742a173e323c903336e.json): count changed, tool added; 1 tool(s) added
- [ai.bowmark/bowmark](deltas/2026-12-17/5f2d24be930573ed8878.json): count changed, tool added; 1 tool(s) added

Changes per day: [2026-12-11](deltas/2026-12-11/) 15, [2026-12-12](deltas/2026-12-12/) 17, [2026-12-13](deltas/2026-12-13/) 14, [2026-12-14](deltas/2026-12-14/) 13, [2026-12-15](deltas/2026-12-15/) 15, [2026-12-16](deltas/2026-12-16/) 9, [2026-12-17](deltas/2026-12-17/) 19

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
