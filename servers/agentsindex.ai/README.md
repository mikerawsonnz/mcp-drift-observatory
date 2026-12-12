# agentsindex.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/agentsindex.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://agentsindex.ai/mcp` | 13 | [`7fedaa780f36`](ae90c62287403cba0474.json) | 2026-12-12 |

## Tools at `https://agentsindex.ai/mcp`

- `claim_confirm`: `Claiming a profile is part of Verified, the yearly plan, and no claim code is mailed any more: this answers claim_paid (402) with the vendo…`
- `claim_start`: `Claiming a profile is part of Verified, the yearly plan: this answers claim_paid (402) with the vendor's order link for Verified, whose pai…`
- `compare`: `Sets two vendors' typed first-year totals side by side in every band either states, each typed (published, buyer_reported or estimate) as t…`
- `estimate`: `Gives a band's typical cost over the first year, and three years where research states them, line by line, exactly as the site's cost page…`
- `fact_propose`: `Records a fact a vendor proposes for its claimed profile on a site: the field, the value and a public page that shows it. It takes the conf…`
- `prices`: `Every op of this door with what a call of it costs, in cents of the door's currency; it needs no key. Use it to learn the prices before cal…`
- `public_prices`: `Gives vendors' prices as their pages show them, one vendor's or every one's: each line's amount, what it is per, its type (published, buyer…`
- `public_vendor`: `Gives one vendor's profile as its pages show it: its profile page, website, categories and paid labels, each price line with its type, sour…`
- `public_vendors`: `Lists the vendors a site profiles, in research's order, with each one's profile page, website, categories and paid labels. Call it first to…`
- `quote`: `Asks firms on a site for a quote on a buyer's behalf, the same request and answer as request_quote under the path the site's quote form pos…`
- `quote_confirm`: `Confirms a buyer's quote request by the link mailed to them: each firm they picked is sent the buyer's contact and scope, unless it is refu…`
- `request_quote`: `Asks firms on a site for a quote on a buyer's behalf, as the site's quote page does: the scope (band and the site's scope fields), up to ma…`
- `segments`: `Lists a site's segments and their bands; figure_bands, the cost page's bands, the keys estimate, compare and public_prices' year_one give f…`

## Changes

- 2026-12-12: [count changed, instructions changed, tool added, tool removed](../../deltas/2026-12-12/ae90c62287403cba0474.json): `13 tool(s) added; 11 tool(s) removed; server instructions changed; signals: credential_shaped_string_introduced` **(notable)**
- 2026-11-11: [count changed, tool removed](../../deltas/2026-11-11/ae90c62287403cba0474.json): `1 tool(s) removed`
- 2026-11-09: [description changed](../../deltas/2026-11-09/ae90c62287403cba0474.json): `1 field(s) changed`
- 2026-11-06: [description changed](../../deltas/2026-11-06/ae90c62287403cba0474.json): `1 field(s) changed`
- 2026-11-03: [description changed](../../deltas/2026-11-03/ae90c62287403cba0474.json): `1 field(s) changed`
- 2026-11-01: [description changed](../../deltas/2026-11-01/ae90c62287403cba0474.json): `1 field(s) changed`
- 2026-10-31: [description changed](../../deltas/2026-10-31/ae90c62287403cba0474.json): `1 field(s) changed`
- 2026-10-27: [description changed](../../deltas/2026-10-27/ae90c62287403cba0474.json): `1 field(s) changed`
- 2026-10-26: [description changed](../../deltas/2026-10-26/ae90c62287403cba0474.json): `2 field(s) changed`
- 2026-10-25: [description changed](../../deltas/2026-10-25/ae90c62287403cba0474.json): `1 field(s) changed`
- 2026-10-24: [description changed](../../deltas/2026-10-24/ae90c62287403cba0474.json): `2 field(s) changed`
- 2026-10-21: [description changed](../../deltas/2026-10-21/ae90c62287403cba0474.json): `2 field(s) changed`
- 2026-10-20: [description changed](../../deltas/2026-10-20/ae90c62287403cba0474.json): `1 field(s) changed; signals: url_introduced`
- 2026-10-19: [count changed, description changed, schema changed, tool added](../../deltas/2026-10-19/ae90c62287403cba0474.json): `4 tool(s) added; 7 field(s) changed; signals: length_more_than_doubled, url_introduced`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://agentsindex.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
