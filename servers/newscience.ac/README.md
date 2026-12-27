# newscience.ac: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/newscience.ac.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://newscience.ac/api/mcp/fda-letters` | 1 | [`33f14bbd2489`](2c51c0d2c44b40d1afbd.json) | 2026-12-27 |
| `https://newscience.ac/api/mcp/fda-dates` | 1 | [`b6f8f6a286cd`](af0085ca052f27a0b5b3.json) | 2026-12-27 |
| `https://newscience.ac/api/mcp` | 14 | [`d5af92502db6`](d192d754faeba1490571.json) | 2026-12-27 |

## Tools at `https://newscience.ac/api/mcp/fda-letters`

- `get_fda_refusal_letters`: `Return why the FDA refused a drug: its published complete response letters (CRLs), each with the drug, company, date, the reasons in the FD…`

## Tools at `https://newscience.ac/api/mcp/fda-dates`

- `get_fda_decision_dates`: `Return when the FDA is due to decide on drug applications (PDUFA target action dates), each with the company's own sentence word for word,…`

## Tools at `https://newscience.ac/api/mcp`

- `compare_target_competitors`: `Compare every tracked program pursuing the same biological target, gene, or disease pathway (e.g. 'APOC3', 'KLKB1', 'TTR', 'PIK3CA', 'BTK',…`
- `get_empirical_scoreboard`: `Return the live empirical scoreboard of digital biology: stage counts, provenance cohort breakdown, active-arm SAE profile by engineering m…`
- `get_expected_trial_results`: `Return Phase 2 and Phase 3 trial results that companies said they expect in 2027 (topline readouts, biotech catalysts): drug, company, tick…`
- `get_fda_decision_dates`: `Return when the FDA is due to decide on drug applications (PDUFA target action dates), each with the company's own sentence word for word,…`
- `get_fda_refusal_letters`: `Return why the FDA refused a drug: its published complete response letters (CRLs), each with the drug, company, date, the reasons in the FD…`
- `get_method_dossier`: `Retrieve the full primary-source dossier for one AI biology method or platform slug, including architecture, licensing, Europe PMC citation…`
- `get_organization_dossier`: `Retrieve the full primary-source dossier for one tracked lab, institute, pharma AI team, or biotech startup slug, including published AI bi…`
- `get_program_dossier`: `Retrieve the full primary-source evidence dossier for one program slug, including AI vs. conventional work split, posted ClinicalTrials.gov…`
- `get_readout_calendar`: `Return chronological upcoming clinical trial primary completion dates from ClinicalTrials.gov v2 (2026 to 2029+), optionally filtered by ph…`
- `get_registry_changes`: `Return the latest verified primary-source clinical registry transitions detected from ClinicalTrials.gov v2, openFDA, and Europe PMC (phase…`
- `list_independent_audits`: `Return verified peer-reviewed independent third-party benchmark audits (2018 to 2026) indexed in Europe PMC evaluating physical validity, b…`
- `list_target_clusters`: `Return paginated curated head-to-head biological target & pathway clusters (TYK2/JAK, IL-23, PIK3CA/AKT, BTK/MS, PD-1 IO, SMA, Hemophilia,…`
- `search_methods`: `Search verified AI biology foundation models, structure co-folding engines, protein design models, and lab-in-the-loop platforms with Europ…`
- `search_programs`: `Search and filter verified AI-accelerated biological and therapeutic programs traced across ClinicalTrials.gov v2, Europe PMC, and U.S. FDA…`

## Changes

- None observed since we started watching.

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://newscience.ac/api/mcp/fda-letters"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
