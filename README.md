# MCP Drift Observatory

First-hand observations of public [Model Context Protocol](https://modelcontextprotocol.io)
servers: what tools each one **declared**, byte-exactly, and when that declaration changed.

One commit per crawl cycle. A change to a server's tool surface appears as a diff.

## Latest crawl: 2027-01-02 02:04 UTC

39 of 374 observable servers changed their declared tools. Attempted 417: 374 observable, 32 auth-walled, 11 unreachable, 0 blocked.

- [ac.compare/air-conditioners](deltas/2027-01-02/1cf28775fc4a4e235114.json): count changed, tool added; 2 tool(s) added
- [ac.newscience/biotech-acquisitions-2026](deltas/2027-01-02/ad16e2e629aca2bcb6c7.json): annotation changed, description changed, field changed, schema changed; 12 field(s) changed
- [ac.newscience/biotech-catalyst-calendar](deltas/2027-01-02/d192d754faeba1490571.json): annotation changed, count changed, description changed, field changed, instructions changed, schema changed, tool removed; 31 tool(s) removed; server instructions changed; 191 field(s) changed; signals: url_introduced
- [ac.newscience/biotech-fund-holdings](deltas/2027-01-02/949487734080b519608d.json): annotation changed, description changed, field changed, schema changed; 9 field(s) changed
- [ac.newscience/biotech-licensing-deals-2026](deltas/2027-01-02/fdf2a55e46c97682ed83.json): annotation changed, description changed, field changed, schema changed; 13 field(s) changed
- [ac.newscience/biotech-stock-screener](deltas/2027-01-02/a5677f5d525aad707177.json): annotation changed, description changed, field changed, schema changed; 12 field(s) changed
- [ac.newscience/biotech-watchlist](deltas/2027-01-02/ba7edc5506671eb80fa1.json): annotation changed, description changed, field changed, schema changed; 7 field(s) changed
- [ac.newscience/biotechs-seeking-partners](deltas/2027-01-02/da93e182b708a516bb8e.json): annotation changed, description changed, field changed, schema changed; 9 field(s) changed
- [ac.newscience/clinical-trial-failures-2026](deltas/2027-01-02/86c9597ebc2ab1475e1b.json): annotation changed, description changed, field changed, schema changed; 10 field(s) changed
- [ac.newscience/clinical-trial-leads](deltas/2027-01-02/2f4f56fcc4ba920582e9.json): annotation changed, description changed, field changed, schema changed; 11 field(s) changed
- [ac.newscience/drugs-in-development](deltas/2027-01-02/a9e1c8646e67e9ab6d1e.json): annotation changed, description changed, field changed, schema changed; 27 field(s) changed
- [ac.newscience/expected-trial-results](deltas/2027-01-02/ecfe577f39f0f0b4a46e.json): annotation changed, description changed, field changed, schema changed; 12 field(s) changed
- [ac.newscience/fda-complete-response-letters](deltas/2027-01-02/2c51c0d2c44b40d1afbd.json): annotation changed, description changed, field changed, schema changed; 10 field(s) changed
- [ac.newscience/jpm-healthcare-conference-2027](deltas/2027-01-02/69206489f3160880cdda.json): annotation changed, description changed, field changed, instructions changed, schema changed; server instructions changed; 36 field(s) changed
- [ac.newscience/nct-to-pubmed](deltas/2027-01-02/4f38456212b5d1ad11d3.json): annotation changed, description changed, field changed, schema changed; 25 field(s) changed
- [ac.newscience/pdufa-calendar](deltas/2027-01-02/af0085ca052f27a0b5b3.json): annotation changed, description changed, field changed, schema changed; 10 field(s) changed
- [ac.newscience/scientific-discovery-evaluator](deltas/2027-01-02/665b18b9c68e0c982c26.json): annotation changed, description changed, field changed, instructions changed, schema changed; server instructions changed; 51 field(s) changed
- [ac.newscience/trial-delays](deltas/2027-01-02/f5832c0bb409b90c6e7a.json): annotation changed, description changed, field changed, schema changed; 9 field(s) changed
- [ae.brainy.tipline/gta6](deltas/2027-01-02/ada4fe2bb40413d8a9b6.json): schema changed; 1 field(s) changed, wording only
- [ae.brainy/grocery-prices](deltas/2027-01-02/9443ab886276db8be110.json): schema changed; 4434 field(s) changed
- [aero.events/events](deltas/2027-01-02/0ab3287c5fc33c6e22e5.json): schema changed; 3 field(s) changed, wording only
- [ag.kaswari/kaswari-ag](deltas/2027-01-02/b78fc44936bbc1606569.json): count changed, instructions changed, tool added; 10 tool(s) added; server instructions changed
- [agency.thirdhemisphere/ai-authority-index](deltas/2027-01-02/b750b5af8da6e753c90e.json): count changed, instructions changed, tool added; 1 tool(s) added; server instructions changed
- [ai.4lines/3d-floor-plans](deltas/2027-01-02/b866b2c8a6a813d6c9be.json): count changed, instructions changed, tool removed; 1 tool(s) removed; server instructions changed
- [ai.achiral/mcp](deltas/2027-01-02/bd00e463865bbf9e027f.json): count changed, tool added; 1 tool(s) added
- and 14 more in [`deltas/2027-01-02/`](deltas/2027-01-02/)

Changes per day: [2026-12-27](deltas/2026-12-27/) 18, [2026-12-28](deltas/2026-12-28/) 21, [2026-12-29](deltas/2026-12-29/) 27, [2026-12-30](deltas/2026-12-30/) 35, [2026-12-31](deltas/2026-12-31/) 33, [2027-01-01](deltas/2027-01-01/) 34, [2027-01-02](deltas/2027-01-02/) 39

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
