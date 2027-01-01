# newscience.ac: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/newscience.ac.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://newscience.ac/api/mcp/fda-letters` | 1 | [`c96aab75b1da`](2c51c0d2c44b40d1afbd.json) | 2026-12-29 |
| `https://newscience.ac/api/mcp/trial-leads` | 1 | [`745899319eef`](2f4f56fcc4ba920582e9.json) | 2026-12-30 |
| `https://newscience.ac/api/mcp/trial-publications` | 3 | [`5c38eb371c97`](4f38456212b5d1ad11d3.json) | 2026-12-29 |
| `https://newscience.ac/api/mcp/scientific-discovery` | 6 | [`30b2c0dc39da`](665b18b9c68e0c982c26.json) | 2027-01-01 |
| `https://newscience.ac/api/mcp/jpm-2027` | 3 | [`4ae8a0579700`](69206489f3160880cdda.json) | 2027-01-01 |
| `https://newscience.ac/api/mcp/failed-trials` | 1 | [`f8468e3acfda`](86c9597ebc2ab1475e1b.json) | 2026-12-31 |
| `https://newscience.ac/api/mcp/fund-holdings` | 1 | [`b2ed67046f32`](949487734080b519608d.json) | 2026-12-30 |
| `https://newscience.ac/api/mcp/biotech-stock-screener` | 1 | [`3f7156ea2e7b`](a5677f5d525aad707177.json) | 2026-12-29 |
| `https://newscience.ac/api/mcp/drugs-in-development` | 2 | [`f71368f17b1d`](a9e1c8646e67e9ab6d1e.json) | 2026-12-30 |
| `https://newscience.ac/api/mcp/biotech-acquisitions` | 1 | [`5e7af9d44968`](ad16e2e629aca2bcb6c7.json) | 2026-12-28 |
| `https://newscience.ac/api/mcp/fda-dates` | 1 | [`0b43fcd697ae`](af0085ca052f27a0b5b3.json) | 2026-12-31 |
| `https://newscience.ac/api/mcp/biotech-watchlist` | 1 | [`05842d585187`](ba7edc5506671eb80fa1.json) | 2026-12-28 |
| `https://newscience.ac/api/mcp` | 50 | [`f92cf1ad6f93`](d192d754faeba1490571.json) | 2027-01-01 |
| `https://newscience.ac/api/mcp/partner-seekers` | 1 | [`95dc11e0110e`](da93e182b708a516bb8e.json) | 2026-12-30 |
| `https://newscience.ac/api/mcp/expected-results` | 1 | [`d2cd34e0c836`](ecfe577f39f0f0b4a46e.json) | 2026-12-31 |
| `https://newscience.ac/api/mcp/trial-delays` | 1 | [`ed049d2fe5db`](f5832c0bb409b90c6e7a.json) | 2026-12-28 |
| `https://newscience.ac/api/mcp/licensing-deals` | 1 | [`ee1aba0c9c17`](fdf2a55e46c97682ed83.json) | 2026-12-29 |

## Tools at `https://newscience.ac/api/mcp/fda-letters`

- `get_fda_refusal_letters`: `Return why the FDA refused a drug: its published complete response letters (CRLs), each with the drug, company, date, the reasons in the FD…`

## Tools at `https://newscience.ac/api/mcp/trial-leads`

- `find_trials_starting_or_late`: `Return company-led drug trials (Phase 1 to 3) that need help now, for firms that recruit patients, run trial sites or supply trials: those…`

## Tools at `https://newscience.ac/api/mcp/trial-publications`

- `find_trial_publications`: `Find journal references and registry results dates by NCT number. Distinguishes sponsor-listed result papers from automatic PubMed links an…`
- `find_trials_for_publications`: `Group medical papers by exact NCT numbers in PubMed. Shows where each trial is mentioned, how its record cites the PMID and when results we…`
- `inspect_paper_evidence`: `Look up a PubMed ID or DOI. Check up to 5 trials named in the PubMed record, how each cites the paper and the first primary outcome by grou…`

## Tools at `https://newscience.ac/api/mcp/scientific-discovery`

- `evaluate_paper`: `Evaluate any scientific paper live by DOI or arXiv ID (including brand-new bioRxiv/medRxiv/ChemRxiv/arXiv preprints) using NewScience's ser…`
- `evaluate_portfolio`: `Run a live multi-paper scientific due-diligence audit on a portfolio of DOIs, arXiv IDs, or BibTeX entries (up to 10 papers per MCP call) u…`
- `get_discovery_lineage`: `Return the complete 5-layer verifiable proof graph for one indexed scientific discovery slug: NDI pillar breakdown, horizon maturity band,…`
- `resolve_jpm_presenter_claims`: `Start from a confirmed JPM Healthcare Conference 2027 presenter (slug, company name, or stock ticker, no paper IDs required) to resolve con…`
- `score_clinical_trials`: `Score 1 to 3 industry Phase 2 or Phase 3 ClinicalTrials.gov NCT IDs using NewScience's server-only zero-hindsight T0 clinical execution and…`
- `search_discoveries`: `Search and filter NewScience's cross-disciplinary registry of 360+ verified scientific discoveries (AI-accelerated breakthroughs and matche…`

## Tools at `https://newscience.ac/api/mcp/jpm-2027`

- `get_jpm_2027_schedule`: `Return which company speaks when at the 45th J.P. Morgan Healthcare Conference in San Francisco (Monday, January 11 to Thursday, January 14…`
- `get_jpm_week_events`: `List the events around the J.P. Morgan Healthcare Conference in San Francisco, January 9 to 15, 2027: receptions, breakfasts, panels, pitch…`
- `resolve_jpm_presenter_claims`: `Start from a confirmed JPM Healthcare Conference 2027 presenter (slug, company name, or stock ticker, no paper IDs required) to resolve con…`

## Tools at `https://newscience.ac/api/mcp/failed-trials`

- `get_failed_clinical_trials`: `Return the clinical trials that missed their main goal (primary endpoint) in 2026, newest first: the drug, disease, company, trial name, ph…`

## Tools at `https://newscience.ac/api/mcp/fund-holdings`

- `get_biotech_fund_holdings`: `Return what specialist biotech investment firms (such as RA Capital, Baker Bros., Perceptive, OrbiMed, Deep Track) held in US-listed drug c…`

## Tools at `https://newscience.ac/api/mcp/biotech-stock-screener`

- `screen_biotech_stocks`: `Screen listed biotech and drug companies by what decides about their shares: an FDA decision or a Phase 3 result ahead, news before a given…`

## Tools at `https://newscience.ac/api/mcp/drugs-in-development`

- `get_drugs_in_development`: `Return every drug that companies test in people for one disease (the competitive landscape), every drug that acts on one target whatever th…`
- `search_drug_pipeline`: `Search every drug that companies test in people by any mix of conditions: diseases, what it acts on, what kind of drug it is, phase, compan…`

## Tools at `https://newscience.ac/api/mcp/biotech-acquisitions`

- `get_biotech_acquisitions`: `Return the drug companies that were bought in 2026 for 100 million dollars or more (biotech M&A): who bought whom, the price paid at closin…`

## Tools at `https://newscience.ac/api/mcp/fda-dates`

- `get_fda_decision_dates`: `Return when the FDA is due to decide on drug applications (PDUFA target action dates), each with the company's own sentence word for word,…`

## Tools at `https://newscience.ac/api/mcp/biotech-watchlist`

- `check_companies`: `Return what comes next for each company of a list, such as a portfolio, a watchlist or a client list: its FDA decision dates, the trial res…`

## Tools at `https://newscience.ac/api/mcp`

- `assemble_diligence_brief`: `Compare 3 to 15 competing drugs, biotech companies, or stock tickers side by side on live ClinicalTrials.gov trial completion shifts, spons…`
- `check_companies`: `Return what comes next for each company of a list, such as a portfolio, a watchlist or a client list: its FDA decision dates, the trial res…`
- `compare_jpm_peer_slate`: `Compare a curated JPM Healthcare Conference 2027 peer group (or custom list of 3 to 15 tickers/companies/drugs) side by side on live Clinic…`
- `compare_target_competitors`: `Compare all drugs that act on the same thing in the body, or treat the same disease, side by side: who makes them, how far each got, the ma…`
- `evaluate_paper`: `Evaluate any scientific paper live by DOI or arXiv ID (including brand-new bioRxiv/medRxiv/ChemRxiv/arXiv preprints) using NewScience's ser…`
- `evaluate_portfolio`: `Run a live multi-paper scientific due-diligence audit on a portfolio of DOIs, arXiv IDs, or BibTeX entries (up to 10 papers per MCP call) u…`
- `find_biotechs_seeking_partner`: `Return biotech companies that said in a press release that they want a partner for a drug (licensing, co-development), want someone to sell…`
- `find_trial_publications`: `Find journal references and registry results dates by NCT number. Distinguishes sponsor-listed result papers from automatic PubMed links an…`
- `find_trials_for_publications`: `Group medical papers by exact NCT numbers in PubMed. Shows where each trial is mentioned, how its record cites the PMID and when results we…`
- `find_trials_starting_or_late`: `Return company-led drug trials (Phase 1 to 3) that need help now, for firms that recruit patients, run trial sites or supply trials: those…`
- `get_approved_gene_and_cell_therapies`: `Return every gene therapy and cell therapy (CAR T-cell therapies included) the FDA ever approved, newest first: brand, substance, company,…`
- `get_biotech_acquisitions`: `Return the drug companies that were bought in 2026 for 100 million dollars or more (biotech M&A): who bought whom, the price paid at closin…`
- `get_biotech_cash_runway`: `Return until when biotech and drug companies say their cash lasts (cash runway), using their reports, filings and announcements. Include th…`
- `get_biotech_catalysts_this_week`: `Return what can move a biotech share this week and next week, day by day, for all companies at once: FDA decisions that are due, trial resu…`
- `get_biotech_delisting_notices`: `Return biotech and drug companies told by Nasdaq (or the NYSE) that their shares trade below the $1 minimum bid price, from their own SEC f…`
- `get_biotech_fund_holdings`: `Return what specialist biotech investment firms (such as RA Capital, Baker Bros., Perceptive, OrbiMed, Deep Track) held in US-listed drug c…`
- `get_biotech_ipos`: `Return drug companies that sold shares to the public for the first time on a US stock exchange since January 2026, with IPO performance fro…`
- `get_biotech_licensing_deals`: `Return the drug licensing deals of 2026 with at least 50 million dollars paid up front (in-licensing, out-licensing, options, co-developmen…`
- `get_biotech_year_in_numbers`: `Return how many new drugs the FDA approved and refused in 2026, how many drug trials missed their goal or were stopped, how many drug compa…`
- `get_discovery_lineage`: `Return the complete 5-layer verifiable proof graph for one indexed scientific discovery slug: NDI pillar breakdown, horizon maturity band,…`
- `get_drug_patent_expirations`: `Return the year a medicine loses its patent or regulatory protection in the United States, as its maker states it in its own annual report,…`
- `get_drugs_in_development`: `Return every drug that companies test in people for one disease (the competitive landscape), every drug that acts on one target whatever th…`
- `get_empirical_scoreboard`: `Return the overall count: how many drugs in which AI played a part are in trials, approved by the FDA or stopped, next to other drugs, and…`
- `get_expected_trial_results`: `Return Phase 2 and Phase 3 trial results that companies said they expect in 2027 (topline readouts, biotech catalysts): drug, company, tick…`
- `get_failed_clinical_trials`: `Return the clinical trials that missed their main goal (primary endpoint) in 2026, newest first: the drug, disease, company, trial name, ph…`
- `get_fda_decision_dates`: `Return when the FDA is due to decide on drug applications (PDUFA target action dates), each with the company's own sentence word for word,…`
- `get_fda_refusal_letters`: `Return why the FDA refused a drug: its published complete response letters (CRLs), each with the drug, company, date, the reasons in the FD…`
- `get_head_to_head_trials`: `Find randomized Phase 3 studies with different active drugs in separate groups of the same trial. Selected comparisons in obesity, type 2 d…`
- `get_jpm_2027_schedule`: `Return which company speaks when at the 45th J.P. Morgan Healthcare Conference in San Francisco (Monday, January 11 to Thursday, January 14…`
- `get_jpm_week_events`: `List the events around the J.P. Morgan Healthcare Conference in San Francisco, January 9 to 15, 2027: receptions, breakfasts, panels, pitch…`
- `get_method_dossier`: `Return everything held on one AI model or method for biology: what it does, whether you may use it, how often it is cited, how it did in te…`
- `get_new_fda_approvals`: `Return the new drugs (novel drug approvals, new molecular entities) the FDA approved in 2026, newest first: brand, active substance, compan…`
- `get_organization_dossier`: `Return everything held on one biotech company, university lab or pharma team: its drugs and how far each got, which were approved or stoppe…`
- `get_program_dossier`: `Return everything held on one drug or medical AI tool: what it is, what AI did for it, how its trials went, how many people had a serious h…`
- `get_promised_trial_results`: `Return the Phase 1/2 to 3 trial results that biotech companies said in January 2026 they would show in 2026, and what came of each: in time…`
- `get_readout_calendar`: `Return upcoming primary completion estimates for active trials on ClinicalTrials.gov, by phase or disease area. Preserve month-only dates.…`
- `get_registry_changes`: `Return what changed lately in the official records: drugs that moved to a next phase, trials that posted results or were stopped, FDA appro…`
- `get_stopped_clinical_trials`: `Return company-led drug trials (Phase 1 to 3) that were stopped early (terminated), called off before anyone joined (withdrawn) or paused (…`
- `get_trial_delays`: `Return how well a company keeps its planned clinical trial dates and how far a Phase 2 or Phase 3 trial has moved: its primary completion d…`
- `inspect_paper_evidence`: `Look up a PubMed ID or DOI. Check up to 5 trials named in the PubMed record, how each cites the paper and the first primary outcome by grou…`
- `list_independent_audits`: `Return tests of AI models for biology and medicine that were done by others than their makers, from peer-reviewed papers (2018 to 2026), wi…`
- `list_target_clusters`: `List the ready-made comparisons of drugs that act on the same target, such as TYK2, GLP-1 or BTK, with how many were approved or stopped an…`
- `look_up`: `Start here when someone asks about one drug, biotech company, stock ticker or clinical trial. Returns the drug's stage, its first FDA appro…`
- `resolve_jpm_presenter_claims`: `Start from a confirmed JPM Healthcare Conference 2027 presenter (slug, company name, or stock ticker, no paper IDs required) to resolve con…`
- `score_clinical_trials`: `Score 1 to 3 industry Phase 2 or Phase 3 ClinicalTrials.gov NCT IDs using NewScience's server-only zero-hindsight T0 clinical execution and…`
- `screen_biotech_stocks`: `Screen listed biotech and drug companies by what decides about their shares: an FDA decision or a Phase 3 result ahead, news before a given…`
- `search_discoveries`: `Search and filter NewScience's cross-disciplinary registry of 360+ verified scientific discoveries (AI-accelerated breakthroughs and matche…`
- `search_drug_pipeline`: `Search every drug that companies test in people by any mix of conditions: diseases, what it acts on, what kind of drug it is, phase, compan…`
- `search_methods`: `Find AI models and methods for biology, such as models that predict a protein's shape or design new proteins, with their citations, test re…`
- `search_programs`: `Find drugs and medical AI tools by name, disease, company, stage or kind, and see how far each got: in trials, approved by the FDA or stopp…`

## Tools at `https://newscience.ac/api/mcp/partner-seekers`

- `find_biotechs_seeking_partner`: `Return biotech companies that said in a press release that they want a partner for a drug (licensing, co-development), want someone to sell…`

## Tools at `https://newscience.ac/api/mcp/expected-results`

- `get_expected_trial_results`: `Return Phase 2 and Phase 3 trial results that companies said they expect in 2027 (topline readouts, biotech catalysts): drug, company, tick…`

## Tools at `https://newscience.ac/api/mcp/trial-delays`

- `get_trial_delays`: `Return how well a company keeps its planned clinical trial dates and how far a Phase 2 or Phase 3 trial has moved: its primary completion d…`

## Tools at `https://newscience.ac/api/mcp/licensing-deals`

- `get_biotech_licensing_deals`: `Return the drug licensing deals of 2026 with at least 50 million dollars paid up front (in-licensing, out-licensing, options, co-developmen…`

## Changes

- 2027-01-01: [count changed, description changed, instructions changed, tool added](../../deltas/2027-01-01/665b18b9c68e0c982c26.json): `2 tool(s) added; server instructions changed; 3 field(s) changed`
- 2027-01-01: [count changed, instructions changed, tool added](../../deltas/2027-01-01/69206489f3160880cdda.json): `1 tool(s) added; server instructions changed`
- 2027-01-01: [count changed, description changed, tool added](../../deltas/2027-01-01/d192d754faeba1490571.json): `2 tool(s) added; 3 field(s) changed`
- 2026-12-31: [description changed](../../deltas/2026-12-31/86c9597ebc2ab1475e1b.json): `1 field(s) changed, wording only`
- 2026-12-31: [description changed](../../deltas/2026-12-31/af0085ca052f27a0b5b3.json): `1 field(s) changed, wording only`
- 2026-12-31: [instructions changed](../../deltas/2026-12-31/ecfe577f39f0f0b4a46e.json): `server instructions changed`
- 2026-12-31: [schema changed](../../deltas/2026-12-31/69206489f3160880cdda.json): `5 field(s) changed`
- 2026-12-31: [count changed, description changed, schema changed, tool added](../../deltas/2026-12-31/d192d754faeba1490571.json): `4 tool(s) added; 9 field(s) changed`
- 2026-12-30: [description changed](../../deltas/2026-12-30/af0085ca052f27a0b5b3.json): `1 field(s) changed, wording only`
- 2026-12-30: [count changed, description changed, instructions changed, schema changed, tool added](../../deltas/2026-12-30/69206489f3160880cdda.json): `1 tool(s) added; server instructions changed; 2 field(s) changed`
- 2026-12-30: [count changed, instructions changed, schema changed, tool added](../../deltas/2026-12-30/a9e1c8646e67e9ab6d1e.json): `1 tool(s) added; server instructions changed; 2 field(s) changed`
- 2026-12-30: [count changed, description changed, schema changed, tool added](../../deltas/2026-12-30/d192d754faeba1490571.json): `1 tool(s) added; 17 field(s) changed`
- 2026-12-29: [description changed, instructions changed, schema changed](../../deltas/2026-12-29/69206489f3160880cdda.json): `server instructions changed; 6 field(s) changed`
- 2026-12-29: [schema changed](../../deltas/2026-12-29/a5677f5d525aad707177.json): `1 field(s) changed, wording only`
- 2026-12-29: [description changed](../../deltas/2026-12-29/2c51c0d2c44b40d1afbd.json): `1 field(s) changed, wording only`
- 2026-12-29: [count changed, description changed, instructions changed, schema changed, tool added](../../deltas/2026-12-29/d192d754faeba1490571.json): `12 tool(s) added; server instructions changed; 18 field(s) changed`
- 2026-12-28: [count changed, description changed, instructions changed, schema changed, tool added](../../deltas/2026-12-28/d192d754faeba1490571.json): `17 tool(s) added; server instructions changed; 42 field(s) changed; signals: length_more_than_doubled, url_introduced`
- 2026-12-28: [description changed, instructions changed](../../deltas/2026-12-28/af0085ca052f27a0b5b3.json): `server instructions changed; 1 field(s) changed`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://newscience.ac/api/mcp/fda-letters"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
