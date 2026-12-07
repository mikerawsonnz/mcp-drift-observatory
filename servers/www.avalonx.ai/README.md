# www.avalonx.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/www.avalonx.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://www.avalonx.ai/mcp` | 5 | [`354de1cd20e5`](d58bc322424efbac7c04.json) | 2026-12-07 |

## Tools at `https://www.avalonx.ai/mcp`

- `check_cve`: `Check whether a CVE is on CISA's Known Exploited Vulnerabilities (KEV) catalog, meaning CISA has evidence it is exploited in the wild. Retu…`
- `latest_exploited`: `List vulnerabilities CISA added to its Known Exploited Vulnerabilities (KEV) catalog in the last N days, newest first, with EPSS scores and…`
- `ransomware_exploited`: `List vulnerabilities CISA marks as known to be used in ransomware campaigns (KEV catalog), newest first, optionally for one vendor, with co…`
- `vendor_exploited`: `Count and list a vendor's vulnerabilities on CISA's Known Exploited Vulnerabilities (KEV) catalog, optionally for one product: total, last…`
- `weakness_exploited`: `Explain a weakness type (MITRE CWE) in plain English and count how many vulnerabilities with that weakness are on CISA's Known Exploited Vu…`

## Changes

- None observed since we started watching.

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://www.avalonx.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
