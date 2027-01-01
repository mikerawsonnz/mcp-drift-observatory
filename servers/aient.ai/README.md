# aient.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/aient.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://aient.ai/mcp/advisories` | 2 | [`de04afc6ba10`](09f325a10f05d42c23d2.json) | 2027-01-01 |
| `https://aient.ai/mcp` | 2 | [`abf25e7155f2`](7e1a6afbaa08fbb9992b.json) | 2026-09-18 |

## Tools at `https://aient.ai/mcp/advisories`

- `get_advisory`: `Get one vulnerability by an advisory ID or alias (GHSA-…, CVE-…, GO-…, RUSTSEC-…, PYSEC-…): every published record that names it or one of…`
- `list_advisories`: `List the published security advisories for one package, newest first, from Aient's public advisory feed (OSV, GitHub Security Advisories, N…`

## Tools at `https://aient.ai/mcp`

- `signup`: `Create an Aient account from an email address, or get a sign-in code for an existing one, with no browser and no token. **When to use**: yo…`
- `verify_email`: `Confirm the code Aient emailed after 'signup' and receive the access token for this MCP server. **Returns**: 'access_token' (a Bearer token…`

## Changes

- 2027-01-01: [annotation changed, field changed](../../deltas/2027-01-01/09f325a10f05d42c23d2.json): `10 field(s) changed`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://aient.ai/mcp/advisories"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
