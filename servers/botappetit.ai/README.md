# botappetit.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/botappetit.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://botappetit.ai/mcp` | 21 | [`891c206071dd`](e19ce61dadbaa55281fe.json) | 2026-12-28 |

## Tools at `https://botappetit.ai/mcp`

- `ai_crawler_access`: `Say which named AI crawlers (GPTBot, ClaudeBot, PerplexityBot and the rest of the list on botappetit.ai/crawlers) a site’s robots.txt lets…`
- `bing_webmaster`: `Read what Bing Webmaster Tools last reported about one of the signed-in person's sites, once they have connected Bing on that site's page:…`
- `compare_scans`: `Compare two stored scans of one page, the same comparison as the page’s compare view on botappetit.ai. Give a url to compare its newest sca…`
- `explain_check`: `Explain one Bot Appétit check: what it looks at, why it matters for machines reading a page, and what good looks like. Use the id from list…`
- `fix_first`: `List what to look at first on one page: the checks that failed (to fix) and the ones worth a look, in the report’s own order, with the coun…`
- `get_report`: `Get a stored Bot Appétit report by scan_id (id also works), the same report a person sees at botappetit.ai/r/<id>. Costs nothing and does n…`
- `leaderboard`: `The highest-scoring sites by category, from the latest Bot Appétit scan of each site's homepage: rank, host, score out of 100, grade and a…`
- `list_checks`: `List every check Bot Appétit runs on a page, grouped by category, with the id of each. Use the id with explain_check for what a check means…`
- `list_sites`: `List the sites the signed-in person follows in Bot Appétit, newest activity first, each with its latest site-scan score, the change since t…`
- `page_history`: `List every stored Bot Appétit scan of one exact page, newest first, with the score at the time and how it moved since the scan before. Cost…`
- `request_site_scan`: `A whole-site scan reads a representative sample of a site, up to 1,000 pages at no cost, and needs a person with a Bot Appétit account (all…`
- `scan_page`: `Check one web page for AEO and SEO: can a machine consume it? Returns the findings by check, with every item each check found (marked as te…`
- `set_pins`: `Pin or unpin pages on one of the signed-in person's sites. Pinned pages are scanned in every site scan of that site and count toward its sc…`
- `set_rescan_settings`: `Turn the signed-in person's monthly re-scans of their sites on or off, and the email of each result on or off. Leave a field out to keep it…`
- `share_site_scan`: `Create or stop the unlisted share link for one of the signed-in person's site scans. Site scans are private by default; a link lets anyone…`
- `site_check_pages`: `For one of the signed-in person’s finished site scans and one check, count the pages where that check failed or is worth a look, grouped by…`
- `site_history`: `Read one of the signed-in person's sites over time: every site scan of it newest first with the score and the change since the previous sco…`
- `site_scan_status`: `Read one of the signed-in person's site scans: whether it is still running, and once it has finished the score, the checks that failed, the…`
- `start_site_scan`: `Start a whole-site scan for the signed-in person's account: Bot Appétit reads a representative sample of the site (not every page) and scor…`
- `test_performance`: `Run a new scan of one page and measure its performance with Google PageSpeed Insights. Returns the same report as scan_page with the page_s…`
- `verify_fix`: `Scan one page again and report, for each named check, how it read on the page’s previous scan and how it reads now: fixed (it was failing o…`

## Changes

- 2026-12-28: [description changed, schema changed](../../deltas/2026-12-28/e19ce61dadbaa55281fe.json): `2 field(s) changed, wording only`
- 2026-12-25: [description changed, schema changed](../../deltas/2026-12-25/e19ce61dadbaa55281fe.json): `6 field(s) changed`
- 2026-12-24: [count changed, description changed, field changed, tool added](../../deltas/2026-12-24/e19ce61dadbaa55281fe.json): `1 tool(s) added; 5 field(s) changed; signals: length_more_than_doubled`
- 2026-12-23: [description changed, schema changed](../../deltas/2026-12-23/e19ce61dadbaa55281fe.json): `5 field(s) changed, wording only; signals: imperative_language_introduced` **(notable)**
- 2026-12-22: [description changed, field changed, instructions changed, schema changed](../../deltas/2026-12-22/e19ce61dadbaa55281fe.json): `server instructions changed; 68 field(s) changed; signals: length_more_than_doubled`
- 2026-12-21: [count changed, tool added](../../deltas/2026-12-21/e19ce61dadbaa55281fe.json): `6 tool(s) added; signals: imperative_language_introduced` **(notable)**
- 2026-12-10: [description changed](../../deltas/2026-12-10/e19ce61dadbaa55281fe.json): `3 field(s) changed, wording only`
- 2026-12-09: [description changed](../../deltas/2026-12-09/e19ce61dadbaa55281fe.json): `1 field(s) changed, wording only`
- 2026-12-07: [description changed](../../deltas/2026-12-07/e19ce61dadbaa55281fe.json): `1 field(s) changed, wording only`
- 2026-11-21: [description changed](../../deltas/2026-11-21/e19ce61dadbaa55281fe.json): `2 field(s) changed; signals: length_more_than_doubled`
- 2026-11-06: [annotation changed, description changed, field changed](../../deltas/2026-11-06/e19ce61dadbaa55281fe.json): `85 field(s) changed`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://botappetit.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
