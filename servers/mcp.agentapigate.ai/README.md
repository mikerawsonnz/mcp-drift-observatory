# mcp.agentapigate.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/mcp.agentapigate.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://mcp.agentapigate.ai/mcp` | 10 | [`3fe5e7422bf6`](db2d4296f359addb82c6.json) | 2026-12-29 |

## Tools at `https://mcp.agentapigate.ai/mcp`

- `extract_webpage_markdown`: `Fetch a public HTTP/HTTPS webpage or PDF document and extract its main readable content as clean structured Markdown with title, word count…`
- `get_earnings_transcript`: `Retrieve quarterly GAAP revenue and diluted EPS XBRL series, recent SEC 8-K Item 2.02 earnings releases and 10-Q/10-K financial reports, an…`
- `lookup_company_profile`: `Retrieve structured public company firmographics, headquarters, employee scale, funding summary, verified Global Legal Entity Identifiers (…`
- `lookup_local_businesses`: `Search local businesses, offices, venues, and points of interest with ratings, review counts, street addresses, categories, and public webs…`
- `search_academic_papers`: `Search peer-reviewed scientific publications and preprints across Global Scholarly Corpus and arXiv with titles, authors, publication years…`
- `search_job_postings`: `Search live open job postings by role keyword and optional company across major ATS boards (Greenhouse, Ashby, Lever, SmartRecruiters) and…`
- `search_news`: `Search recent news articles and publisher headlines with direct publisher URLs, publication timestamps, and outlet names.`
- `search_sec_filings`: `Retrieve official US SEC EDGAR regulatory filings (10-K, 10-Q, 8-K, Form 4, S-1) by public stock ticker or 10-digit CIK with filing dates a…`
- `search_web`: `Search real-time organic web results with ranked titles, canonical URLs, domains, and text snippets for current facts and documentation.`
- `verify_domain_dns_mx`: `Inspect a public domain for DNS A, MX, NS, and TXT records, determine whether MX mail routing is configured, and retrieve RDAP registration…`

## Changes

- 2026-12-29: [annotation changed, description changed, field changed, schema changed](../../deltas/2026-12-29/db2d4296f359addb82c6.json): `7 field(s) changed`
- 2026-12-02: [count changed, tool added, tool removed](../../deltas/2026-12-02/db2d4296f359addb82c6.json): `10 tool(s) added; 4 tool(s) removed`
- 2026-12-01: [annotation changed, field changed, schema changed](../../deltas/2026-12-01/db2d4296f359addb82c6.json): `17 field(s) changed`
- 2026-11-29: [description changed](../../deltas/2026-11-29/db2d4296f359addb82c6.json): `1 field(s) changed`
- 2026-11-28: [description changed, schema changed](../../deltas/2026-11-28/db2d4296f359addb82c6.json): `5 field(s) changed`
- 2026-11-27: [annotation changed, description changed, schema changed](../../deltas/2026-11-27/db2d4296f359addb82c6.json): `75 field(s) changed; signals: length_more_than_doubled`
- 2026-11-26: [description changed](../../deltas/2026-11-26/db2d4296f359addb82c6.json): `1 field(s) changed; signals: length_more_than_doubled`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://mcp.agentapigate.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
