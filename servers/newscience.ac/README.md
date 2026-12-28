# newscience.ac: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/newscience.ac.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://newscience.ac/api/mcp/fda-letters` | 1 | [`33f14bbd2489`](2c51c0d2c44b40d1afbd.json) | 2026-12-27 |
| `https://newscience.ac/api/mcp/jpm-2027` | 1 | [`0fec2c3d2a8f`](69206489f3160880cdda.json) | 2026-12-28 |
| `https://newscience.ac/api/mcp/failed-trials` | 1 | [`c195d5dc93ab`](86c9597ebc2ab1475e1b.json) | 2026-12-28 |
| `https://newscience.ac/api/mcp/biotech-stock-screener` | 1 | [`e5d6c913bce3`](a5677f5d525aad707177.json) | 2026-12-28 |
| `https://newscience.ac/api/mcp/biotech-acquisitions` | 1 | [`5e7af9d44968`](ad16e2e629aca2bcb6c7.json) | 2026-12-28 |
| `https://newscience.ac/api/mcp/fda-dates` | 1 | [`7a869fb661ab`](af0085ca052f27a0b5b3.json) | 2026-12-28 |
| `https://newscience.ac/api/mcp/biotech-watchlist` | 1 | [`05842d585187`](ba7edc5506671eb80fa1.json) | 2026-12-28 |
| `https://newscience.ac/api/mcp` | 31 | [`0931009e1b15`](d192d754faeba1490571.json) | 2026-12-28 |
| `https://newscience.ac/api/mcp/trial-delays` | 1 | [`ed049d2fe5db`](f5832c0bb409b90c6e7a.json) | 2026-12-28 |

## Tools at `https://newscience.ac/api/mcp/fda-letters`

- `get_fda_refusal_letters`: `Return why the FDA refused a drug: its published complete response letters (CRLs), each with the drug, company, date, the reasons in the FD…`

## Tools at `https://newscience.ac/api/mcp/jpm-2027`

- `get_jpm_2027_schedule`: `Return which company speaks when at the 45th J.P. Morgan Healthcare Conference in San Francisco (Monday, January 11 to Thursday, January 14…`

## Tools at `https://newscience.ac/api/mcp/failed-trials`

- `get_failed_clinical_trials`: `Return the clinical trials that missed their main goal (primary endpoint) in 2026, newest first: the drug, disease, company, trial name, ph…`

## Tools at `https://newscience.ac/api/mcp/biotech-stock-screener`

- `screen_biotech_stocks`: `Screen listed biotech and drug companies by what decides about their shares: an FDA decision or a Phase 3 result ahead, news before a given…`

## Tools at `https://newscience.ac/api/mcp/biotech-acquisitions`

- `get_biotech_acquisitions`: `Return the drug companies that were bought in 2026 for 100 million dollars or more (biotech M&A): who bought whom, the price paid at closin…`

## Tools at `https://newscience.ac/api/mcp/fda-dates`

- `get_fda_decision_dates`: `Return when the FDA is due to decide on drug applications (PDUFA target action dates), each with the company's own sentence word for word,…`

## Tools at `https://newscience.ac/api/mcp/biotech-watchlist`

- `check_companies`: `Return what comes next for each company of a list, such as a portfolio, a watchlist or a client list: its FDA decision dates, the trial res…`

## Tools at `https://newscience.ac/api/mcp`

- `check_companies`: `Return what comes next for each company of a list, such as a portfolio, a watchlist or a client list: its FDA decision dates, the trial res…`
- `compare_target_competitors`: `Compare all drugs that act on the same thing in the body, or treat the same disease, side by side: who makes them, how far each got, the ma…`
- `find_biotechs_seeking_partner`: `Return biotech companies that said in a press release that they want a partner for a drug (licensing, co-development), want someone to sell…`
- `find_trials_starting_or_late`: `Return company-led drug trials (Phase 1 to 3) that need help now, for firms that recruit patients, run trial sites or supply trials: those…`
- `get_biotech_acquisitions`: `Return the drug companies that were bought in 2026 for 100 million dollars or more (biotech M&A): who bought whom, the price paid at closin…`
- `get_biotech_cash_runway`: `Return until when biotech and drug companies say their cash lasts (cash runway), in the words of their own latest quarterly report: the tim…`
- `get_biotech_catalysts_this_week`: `Return what can move a biotech share this week and next week, day by day, for all companies at once: FDA decisions that are due, trial resu…`
- `get_biotech_delisting_notices`: `Return biotech and drug companies told by Nasdaq (or the NYSE) that their shares trade below the $1 minimum bid price, from their own SEC f…`
- `get_biotech_fund_holdings`: `Return what specialist biotech investment firms (such as RA Capital, Baker Bros., Perceptive, OrbiMed, Deep Track) held in US-listed drug c…`
- `get_biotech_ipos`: `Return drug companies that sold shares to the public for the first time on a US stock exchange since January 2026, from their own final pro…`
- `get_drug_patent_expirations`: `Return the year a medicine loses its patent or regulatory protection in the United States, as its maker states it in its own annual report,…`
- `get_empirical_scoreboard`: `Return the overall count: how many drugs in which AI played a part are in trials, approved by the FDA or stopped, next to other drugs, and…`
- `get_expected_trial_results`: `Return Phase 2 and Phase 3 trial results that companies said they expect in 2027 (topline readouts, biotech catalysts): drug, company, tick…`
- `get_failed_clinical_trials`: `Return the clinical trials that missed their main goal (primary endpoint) in 2026, newest first: the drug, disease, company, trial name, ph…`
- `get_fda_decision_dates`: `Return when the FDA is due to decide on drug applications (PDUFA target action dates), each with the company's own sentence word for word,…`
- `get_fda_refusal_letters`: `Return why the FDA refused a drug: its published complete response letters (CRLs), each with the drug, company, date, the reasons in the FD…`
- `get_jpm_2027_schedule`: `Return which company speaks when at the 45th J.P. Morgan Healthcare Conference in San Francisco (Monday, January 11 to Thursday, January 14…`
- `get_jpm_week_events`: `List the events around the J.P. Morgan Healthcare Conference in San Francisco, January 9 to 15, 2027: receptions, breakfasts, panels, pitch…`
- `get_method_dossier`: `Return everything held on one AI model or method for biology: what it does, whether you may use it, how often it is cited, how it did in te…`
- `get_organization_dossier`: `Return everything held on one biotech company, university lab or pharma team: its drugs and how far each got, which were approved or stoppe…`
- `get_program_dossier`: `Return everything held on one drug or medical AI tool: what it is, what AI did for it, how its trials went, how many people had a serious h…`
- `get_readout_calendar`: `Return which clinical trials are due to finish and when, from 2026 on, by the date the company gave ClinicalTrials.gov (primary completion…`
- `get_registry_changes`: `Return what changed lately in the official records: drugs that moved to a next phase, trials that posted results or were stopped, FDA appro…`
- `get_stopped_clinical_trials`: `Return company-led drug trials (Phase 1 to 3) that were stopped early (terminated), called off before anyone joined (withdrawn) or paused (…`
- `get_trial_delays`: `Return how well a company keeps its planned clinical trial dates and how far a Phase 2 or Phase 3 trial has moved: its primary completion d…`
- `list_independent_audits`: `Return tests of AI models for biology and medicine that were done by others than their makers, from peer-reviewed papers (2018 to 2026), wi…`
- `list_target_clusters`: `List the ready-made comparisons of drugs that act on the same target, such as TYK2, GLP-1 or BTK, with how many were approved or stopped an…`
- `look_up`: `Start here when someone asks about one drug, biotech company, stock ticker or clinical trial. Returns the drug's stage, trial results and w…`
- `screen_biotech_stocks`: `Screen listed biotech and drug companies by what decides about their shares: an FDA decision or a Phase 3 result ahead, news before a given…`
- `search_methods`: `Find AI models and methods for biology, such as models that predict a protein's shape or design new proteins, with their citations, test re…`
- `search_programs`: `Find drugs and medical AI tools by name, disease, company, stage or kind, and see how far each got: in trials, approved by the FDA or stopp…`

## Tools at `https://newscience.ac/api/mcp/trial-delays`

- `get_trial_delays`: `Return how well a company keeps its planned clinical trial dates and how far a Phase 2 or Phase 3 trial has moved: its primary completion d…`

## Changes

- 2026-12-28: [count changed, description changed, instructions changed, schema changed, tool added](../../deltas/2026-12-28/d192d754faeba1490571.json): `17 tool(s) added; server instructions changed; 42 field(s) changed; signals: length_more_than_doubled, url_introduced`
- 2026-12-28: [description changed, instructions changed](../../deltas/2026-12-28/af0085ca052f27a0b5b3.json): `server instructions changed; 1 field(s) changed`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://newscience.ac/api/mcp/fda-letters"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
