# newscience.ac: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/newscience.ac.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://newscience.ac/api/mcp/fda-letters` | 1 | [`91e938f07897`](2c51c0d2c44b40d1afbd.json) | 2027-01-02 |
| `https://newscience.ac/api/mcp/trial-leads` | 1 | [`dc7a34380533`](2f4f56fcc4ba920582e9.json) | 2027-01-02 |
| `https://newscience.ac/api/mcp/trial-publications` | 3 | [`120bb80ae78d`](4f38456212b5d1ad11d3.json) | 2027-01-02 |
| `https://newscience.ac/api/mcp/scientific-discovery` | 6 | [`c485e914a6a5`](665b18b9c68e0c982c26.json) | 2027-01-02 |
| `https://newscience.ac/api/mcp/jpm-2027` | 3 | [`ba42cf95adb6`](69206489f3160880cdda.json) | 2027-01-02 |
| `https://newscience.ac/api/mcp/failed-trials` | 1 | [`b1d6cd205dc7`](86c9597ebc2ab1475e1b.json) | 2027-01-02 |
| `https://newscience.ac/api/mcp/fund-holdings` | 1 | [`021a23366b39`](949487734080b519608d.json) | 2027-01-02 |
| `https://newscience.ac/api/mcp/biotech-stock-screener` | 1 | [`6a9864cf41df`](a5677f5d525aad707177.json) | 2027-01-02 |
| `https://newscience.ac/api/mcp/drugs-in-development` | 2 | [`e9dd93d13af5`](a9e1c8646e67e9ab6d1e.json) | 2027-01-02 |
| `https://newscience.ac/api/mcp/biotech-acquisitions` | 1 | [`26fc86b509dc`](ad16e2e629aca2bcb6c7.json) | 2027-01-02 |
| `https://newscience.ac/api/mcp/fda-dates` | 1 | [`80950fff805c`](af0085ca052f27a0b5b3.json) | 2027-01-02 |
| `https://newscience.ac/api/mcp/biotech-watchlist` | 1 | [`3c2e2a615e5f`](ba7edc5506671eb80fa1.json) | 2027-01-02 |
| `https://newscience.ac/api/mcp` | 19 | [`6275a966c72c`](d192d754faeba1490571.json) | 2027-01-02 |
| `https://newscience.ac/api/mcp/partner-seekers` | 1 | [`1dfd39b317c4`](da93e182b708a516bb8e.json) | 2027-01-02 |
| `https://newscience.ac/api/mcp/expected-results` | 1 | [`bc8344d308c9`](ecfe577f39f0f0b4a46e.json) | 2027-01-02 |
| `https://newscience.ac/api/mcp/trial-delays` | 1 | [`b1fa5d9a8dc9`](f5832c0bb409b90c6e7a.json) | 2027-01-02 |
| `https://newscience.ac/api/mcp/licensing-deals` | 1 | [`2b8f796b96e1`](fdf2a55e46c97682ed83.json) | 2027-01-02 |

## Tools at `https://newscience.ac/api/mcp/fda-letters`

- `get_fda_refusal_letters`: `Return why the FDA refused a drug: its published complete response letters (CRLs), each with the drug.`

## Tools at `https://newscience.ac/api/mcp/trial-leads`

- `find_trials_starting_or_late`: `Return company-led drug trials (Phase 1 to 3) that need help now, for firms that recruit patients, run trial.`

## Tools at `https://newscience.ac/api/mcp/trial-publications`

- `find_trial_publications`: `Find journal references and registry results dates by NCT number.`
- `find_trials_for_publications`: `Group medical papers by exact NCT numbers in PubMed.`
- `inspect_paper_evidence`: `Look up a PubMed ID or DOI.`

## Tools at `https://newscience.ac/api/mcp/scientific-discovery`

- `evaluate_paper`: `Build a live Primary-Source Verification Dossier for any DOI or arXiv ID (entity-verified Retraction Watch.`
- `evaluate_portfolio`: `Audit 2 to 10 DOIs, arXiv IDs, or BibTeX entries for entity-verified retraction lineage (with base-rate.`
- `get_discovery_lineage`: `Return the 5-layer primary-source proof graph for one discovery slug: atomic claims, verbatim quotes, Depth.`
- `resolve_jpm_presenter_claims`: `Look up primary-source clinical, regulatory, and AI-attribution diligence checks for JPM 2027 presenters by.`
- `score_clinical_trials`: `Score 1 to 3 industry Phase 2/3 ClinicalTrials.`
- `search_discoveries`: `Search 360+ tracked scientific discoveries across 8 disciplines with OpenAlex/Crossref provenance.`

## Tools at `https://newscience.ac/api/mcp/jpm-2027`

- `get_jpm_2027_schedule`: `Return which company speaks when at the 45th J.`
- `get_jpm_week_events`: `List the events around the J.`
- `resolve_jpm_presenter_claims`: `Look up primary-source clinical, regulatory, and AI-attribution diligence checks for JPM 2027 presenters by.`

## Tools at `https://newscience.ac/api/mcp/failed-trials`

- `get_failed_clinical_trials`: `Return the clinical trials that missed their main goal (primary endpoint) in 2026, newest first: the drug.`

## Tools at `https://newscience.ac/api/mcp/fund-holdings`

- `get_biotech_fund_holdings`: `Return what specialist biotech investment firms (such as RA Capital, Baker Bros.`

## Tools at `https://newscience.ac/api/mcp/biotech-stock-screener`

- `screen_biotech_stocks`: `Screen listed biotech and drug companies by what decides about their shares: an FDA decision or a Phase 3.`

## Tools at `https://newscience.ac/api/mcp/drugs-in-development`

- `get_drugs_in_development`: `Return every drug that companies test in people for one disease (the competitive landscape), every drug that.`
- `search_drug_pipeline`: `Search every drug that companies test in people by any mix of conditions: diseases, what it acts on, what.`

## Tools at `https://newscience.ac/api/mcp/biotech-acquisitions`

- `get_biotech_acquisitions`: `Return the drug companies that were bought in 2026 for 100 million dollars or more (biotech M&A): who bought.`

## Tools at `https://newscience.ac/api/mcp/fda-dates`

- `get_fda_decision_dates`: `Return when the FDA is due to decide on drug applications (PDUFA target action dates), each with the.`

## Tools at `https://newscience.ac/api/mcp/biotech-watchlist`

- `check_companies`: `Return what comes next for each company of a list, such as a portfolio, a watchlist or a client list: its FDA.`

## Tools at `https://newscience.ac/api/mcp`

- `assemble_diligence_brief`: `Compare 3 to 15 competing drugs, biotech companies, or stock tickers side by side on live ClinicalTrials.`
- `compare_jpm_peer_slate`: `Compare a curated JPM Healthcare Conference 2027 peer group (or custom list of 3 to 15.`
- `evaluate_paper`: `Build a live Primary-Source Verification Dossier for any DOI or arXiv ID (entity-verified Retraction Watch.`
- `evaluate_portfolio`: `Audit 2 to 10 DOIs, arXiv IDs, or BibTeX entries for entity-verified retraction lineage (with base-rate.`
- `get_discovery_lineage`: `Return the 5-layer primary-source proof graph for one discovery slug: atomic claims, verbatim quotes, Depth.`
- `get_drugs_in_development`: `Return every drug that companies test in people for one disease (the competitive landscape), every drug that.`
- `get_expected_trial_results`: `Return Phase 2 and Phase 3 trial results that companies said they expect in 2027 (topline readouts, biotech.`
- `get_fda_decision_dates`: `Return when the FDA is due to decide on drug applications (PDUFA target action dates), each with the.`
- `get_fda_refusal_letters`: `Return why the FDA refused a drug: its published complete response letters (CRLs), each with the drug.`
- `get_jpm_2027_schedule`: `Return which company speaks when at the 45th J.`
- `get_jpm_week_events`: `List the events around the J.`
- `get_program_dossier`: `Return everything held on one drug or medical AI tool: what it is, what AI did for it, how its trials went.`
- `get_trial_delays`: `Return how well a company keeps its planned clinical trial dates and how far a Phase 2 or Phase 3 trial has.`
- `look_up`: `Start here when someone asks about one drug, biotech company, stock ticker or clinical trial.`
- `resolve_jpm_presenter_claims`: `Look up primary-source clinical, regulatory, and AI-attribution diligence checks for JPM 2027 presenters by.`
- `score_clinical_trials`: `Score 1 to 3 industry Phase 2/3 ClinicalTrials.`
- `search_discoveries`: `Search 360+ tracked scientific discoveries across 8 disciplines with OpenAlex/Crossref provenance.`
- `search_drug_pipeline`: `Search every drug that companies test in people by any mix of conditions: diseases, what it acts on, what.`
- `search_programs`: `Find drugs and medical AI tools by name, disease, company, stage or kind, and see how far each got: in.`

## Tools at `https://newscience.ac/api/mcp/partner-seekers`

- `find_biotechs_seeking_partner`: `Return biotech companies that said in a press release that they want a partner for a drug (licensing.`

## Tools at `https://newscience.ac/api/mcp/expected-results`

- `get_expected_trial_results`: `Return Phase 2 and Phase 3 trial results that companies said they expect in 2027 (topline readouts, biotech.`

## Tools at `https://newscience.ac/api/mcp/trial-delays`

- `get_trial_delays`: `Return how well a company keeps its planned clinical trial dates and how far a Phase 2 or Phase 3 trial has.`

## Tools at `https://newscience.ac/api/mcp/licensing-deals`

- `get_biotech_licensing_deals`: `Return the drug licensing deals of 2026 with at least 50 million dollars paid up front (in-licensing.`

## Changes

- 2027-01-02: [annotation changed, description changed, field changed, instructions changed, schema changed](../../deltas/2027-01-02/69206489f3160880cdda.json): `server instructions changed; 36 field(s) changed`
- 2027-01-02: [annotation changed, description changed, field changed, schema changed](../../deltas/2027-01-02/f5832c0bb409b90c6e7a.json): `9 field(s) changed`
- 2027-01-02: [annotation changed, description changed, field changed, instructions changed, schema changed](../../deltas/2027-01-02/665b18b9c68e0c982c26.json): `server instructions changed; 51 field(s) changed`
- 2027-01-02: [annotation changed, description changed, field changed, schema changed](../../deltas/2027-01-02/4f38456212b5d1ad11d3.json): `25 field(s) changed`
- 2027-01-02: [annotation changed, description changed, field changed, schema changed](../../deltas/2027-01-02/af0085ca052f27a0b5b3.json): `10 field(s) changed`
- 2027-01-02: [annotation changed, description changed, field changed, schema changed](../../deltas/2027-01-02/a9e1c8646e67e9ab6d1e.json): `27 field(s) changed`
- 2027-01-02: [annotation changed, description changed, field changed, schema changed](../../deltas/2027-01-02/2c51c0d2c44b40d1afbd.json): `10 field(s) changed`
- 2027-01-02: [annotation changed, description changed, field changed, schema changed](../../deltas/2027-01-02/ecfe577f39f0f0b4a46e.json): `12 field(s) changed`
- 2027-01-02: [annotation changed, description changed, field changed, schema changed](../../deltas/2027-01-02/da93e182b708a516bb8e.json): `9 field(s) changed`
- 2027-01-02: [annotation changed, description changed, field changed, schema changed](../../deltas/2027-01-02/949487734080b519608d.json): `9 field(s) changed`
- 2027-01-02: [annotation changed, description changed, field changed, schema changed](../../deltas/2027-01-02/fdf2a55e46c97682ed83.json): `13 field(s) changed`
- 2027-01-02: [annotation changed, description changed, field changed, schema changed](../../deltas/2027-01-02/ba7edc5506671eb80fa1.json): `7 field(s) changed`
- 2027-01-02: [annotation changed, count changed, description changed, field changed, instructions changed, schema changed, tool removed](../../deltas/2027-01-02/d192d754faeba1490571.json): `31 tool(s) removed; server instructions changed; 191 field(s) changed; signals: url_introduced`
- 2027-01-02: [annotation changed, description changed, field changed, schema changed](../../deltas/2027-01-02/ad16e2e629aca2bcb6c7.json): `12 field(s) changed`
- 2027-01-02: [annotation changed, description changed, field changed, schema changed](../../deltas/2027-01-02/a5677f5d525aad707177.json): `12 field(s) changed`
- 2027-01-02: [annotation changed, description changed, field changed, schema changed](../../deltas/2027-01-02/2f4f56fcc4ba920582e9.json): `11 field(s) changed`
- 2027-01-02: [annotation changed, description changed, field changed, schema changed](../../deltas/2027-01-02/86c9597ebc2ab1475e1b.json): `10 field(s) changed`
- 2027-01-01: [count changed, description changed, instructions changed, tool added](../../deltas/2027-01-01/665b18b9c68e0c982c26.json): `2 tool(s) added; server instructions changed; 3 field(s) changed`
- 2027-01-01: [count changed, instructions changed, tool added](../../deltas/2027-01-01/69206489f3160880cdda.json): `1 tool(s) added; server instructions changed`
- 2027-01-01: [count changed, description changed, tool added](../../deltas/2027-01-01/d192d754faeba1490571.json): `2 tool(s) added; 3 field(s) changed`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://newscience.ac/api/mcp/fda-letters"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
