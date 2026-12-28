# arkangel.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/arkangel.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://arkangel.ai/mcp` | 14 | [`71192152f4fa`](b8353d5709ae418d63c9.json) | 2026-12-28 |

## Tools at `https://arkangel.ai/mcp`

- `calculate_glosa_deadlines`: `Medical claims audit, Colombia: compute the legal deadlines, in Colombian business days (no weekends or national holidays), to file support…`
- `calculate_peru_audit_deadline`: `Medical audit, Peru: deadline of a quality-of-care audit under NTS N° 029-MINSA/DIGEPRES-V.02, in Peruvian business days (no weekends or na…`
- `get_clinical_tool`: `Get the full sheet of one clinical tool by id: input variables with units and ranges, limitations, attribution, review status and scientifi…`
- `get_page`: `Return the markdown summary of one Arkangel AI public page (title, canonical URL, summary and answer blocks). Accepts a path like /es/glosa…`
- `list_audit_resources`: `Medical claims audit in Colombia, Mexico, Peru, Brazil and Chile (auditoría médica, cuentas médicas, glosas): list Arkangel AI's Spanish an…`
- `list_free_tools`: `List executable Arkangel AI clinical calculators, medical claims audit tools (including batch invoice comparisons, MUV rejection guidance f…`
- `lookup_soat_tariffs`: `Medical claims audit, Colombia: look up the SOAT tariff manual (Decreto 780 de 2016, Anexo Técnico 1) by code or Spanish words, with the va…`
- `run_clinical_tool`: `Run one published clinical calculator by id with its input values. Returns the result, interpretation, warnings and evidence. Unknown or ar…`
- `run_free_tool`: `Run one read-only Arkangel AI calculator or estimator, identified by its slug: IV drip rate, corticosteroid equivalence, Fagan nomogram, cl…`
- `search_clinical_tools`: `Clinical calculator search: find medical calculators, risk scores and clinical scales (e.g. Wells, CURB-65, CHA2DS2-VASc, eGFR) in Arkangel…`
- `search_cups_codes`: `Free CUPS codes API (Colombia, API gratis de códigos CUPS, no account or API key): find Colombian CUPS 2026 procedure codes (Clasificación…`
- `search_glosa_codes`: `Medical claims audit, Colombia: look up the official glosa, devolución and respuesta codes and causales of the Manual Único (Anexo Técnico…`
- `search_icd10_codes`: `ICD-10 lookup (diagnosis codes, CIE-10): look up ICD-10-CM (CMS FY2027) diagnosis codes by code (e.g. 'E11.9', 'I10') or by English title w…`
- `search_pages`: `Search Arkangel AI's public pages (the same set as /llms.txt) by keywords in English, Spanish or Portuguese, e.g. 'glosas', 'resolución 228…`

## Changes

- None observed since we started watching.

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://arkangel.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
