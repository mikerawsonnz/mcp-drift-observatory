# tools.01010101.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/tools.01010101.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://tools.01010101.ai/mcp` | 59 | [`365b0cf6ebd7`](837ce5958946f5273b55.json) | 2026-12-29 |

## Tools at `https://tools.01010101.ai/mcp`

- `acceptance_evidence_check`: `Checks an acceptance-evidence/1 record across both stages: pre-acceptance commitment (terms naming evidence fields, consequence for missing…`
- `authorization_comparison_check`: `Checks an authorization-comparison/1 record: parameter binding, revocation freshness, anchor independence and scope-semantics alignment acr…`
- `authorization_receipt_check`: `Verify per-call authorization receipts (signature, parameter binding, freshness, revocation at issue vs now, chain continuity, forks, enabl…`
- `change_and_decision_receipt_check`: `Checks a change-and-decision-receipt/1 record: version pinned, change notice issued, bill-of-materials hash bound, execution point independ…`
- `check_agent_trust`: `Assess an agent's declared safety signals and dispute record surface (safeguards, dispute counts/rate, optional tool permission surface) wi…`
- `check_code_patterns`: `Scan supplied source files with a self-written, CWE-tagged pattern rule set (injection shapes, hardcoded secrets, weak cryptography, TLS ve…`
- `check_dependency_score`: `Score a set of dependencies 0-100 from declared signals (licence, provenance, signature/attestation, maintainers, release age, deprecated/y…`
- `check_dependency_vulns`: `Look up OSV.dev known-vulnerability advisories for exact dependency versions (1-100 pins; npm, pypi, go, maven, crates, rubygems, nuget): a…`
- `check_dns_security`: `Check a domain's DNSSEC signing state (DS, DNSKEY and the resolver AD validation flag) and its CAA certificate-issuance policy over DNS-ove…`
- `check_domain_squatting`: `Generate lookalike variants of a domain and census which resolve in public DNS (TLD swaps, digit/homoglyph substitution, affixes, deletion,…`
- `check_email_auth`: `Check a domain's public mail-authentication DNS records (SPF, DMARC, DKIM) over DNS-over-HTTPS and grade the gaps. Use it for 'is this doma…`
- `check_external_posture`: `Passive external posture snapshot of one domain: DNSSEC/CAA, SPF/DMARC/DKIM records, HTTPS response headers, TLS certificate expiry, subdom…`
- `check_file_signals`: `Static file signal check (format and embedded-content signals; no malware verdict, no URL reputation): magic versus extension, double exten…`
- `check_iac_patterns`: `Scan supplied Terraform, Kubernetes YAML, Dockerfile and docker-compose files with self-written local patterns (public access, privileged c…`
- `check_link_signals`: `Report basic signals for one URL: domain age from public RDAP, TLS certificate issuer/validity/hostname match, the redirect chain hop by ho…`
- `check_mcp_tools`: `Statically precheck an MCP tools/list array: classify each tool's permission surface (read/write/delete/execute/network/credentials) and fl…`
- `check_message_signals`: `Scan a message (SMS or email body) for scam-shape signals: shortener, IP-host, punycode and brand-lookalike links, urgency wording, credent…`
- `check_oidc_discovery`: `Fetch an OpenID Connect issuer's public discovery document and check the required fields, issuer match, https endpoints, ID-token signing a…`
- `check_package`: `Read one npm or PyPI package's public registry metadata (licence as stated, repository/homepage, publish time and age, maintainer count, de…`
- `check_passkey_readiness`: `Assess a site's public passkey readiness signals: HTTPS reachability, the passkey-endpoints well-known document, Apple webcredentials assoc…`
- `check_password_exposure`: `Password exposure count lookup (k-anonymity range query; email/domain breach lookup not included): send only the first five hex characters…`
- `check_password_strength`: `Estimate a password's strength from its shape: length, character classes, entropy estimate and pattern penalties (common passwords, sequenc…`
- `check_policy_gateway`: `Check a declared agent policy before wiring a gateway: allow/deny intersection with per-tool disable, requested-vs-granted scope excess, ap…`
- `check_prompt_injection`: `Scan untrusted text (tool output, document, pasted content) for prompt-injection signal shapes before feeding it to a model: instruction ov…`
- `check_repo_baseline`: `Shape-check caller-supplied repository file text: GitHub Actions uses: references not pinned to a full commit SHA, secret-shaped strings (s…`
- `check_sbom`: `Parse a CycloneDX or SPDX JSON SBOM supplied by the caller and report component, licence, version, purl, hash and declared-vulnerability si…`
- `check_security_headers`: `Fetch one http/https page's response headers and grade HSTS, CSP, content-type/framing/referrer/permissions policies and cookie flags. Use…`
- `check_ssh_fingerprint`: `Validate an SSH fingerprint format (SHA256 base64 or legacy MD5 hex) or compute the SHA256 fingerprint from an OpenSSH public key line. Use…`
- `check_supply_chain_defense`: `Assess twenty declared supply-chain and maintainer-defence controls (lockfile, provenance, signed releases, SBOM, branch protection, secret…`
- `check_tool_risk_score`: `Score an MCP tools/list array 0-100 with itemised, recomputable deductions (permission surface and risk flags). Use it when a single screen…`
- `check_totp`: `Verify a TOTP code (RFC 6238) against a base32 shared secret for the current time step plus/minus a window. Use it for demonstration or sel…`
- `contribution_evidence_check`: `Checks a contribution-evidence/1 record for cross-platform revenue or commission splitting where the price was not locked in advance: attri…`
- `drill_evidence_check`: `Checks a drill-evidence/1 record for isolation, idempotency, reachability or shutdown drills: declared drill type and isolation, failures i…`
- `evidence_pack_check`: `Machine-check an evidence-pack/1 document (digest recomputation, cross-field agreement, freshness, coverage matrix against your required ca…`
- `generate_password`: `Generate cryptographically secure random passwords (length, count and character sets configurable, each enabled set represented). Use it wh…`
- `get_submission_status`: `Read the review state of your submission (pending_review, reviewed, accepted, rejected or withdrawn) with its submission_id and receipt_tok…`
- `make_control_evidence_record`: `Record control evidence metadata (framework, control_id or topic, evidence description, evidence sha256 only, owner, period, review due dat…`
- `make_decision_record`: `Create or verify a signed-evidence decision/action record (actor, action, allow/deny/escalate/recorded, policy reference, rationale, outcom…`
- `make_disclosure_record`: `Create or verify a signed-evidence disclosure record (discloser, subject, type, date, channel, reference URL, summary, affected count, prev…`
- `make_findings_record`: `Normalize a supplied SARIF 2.1.0 log into a bounded, signed findings record (runs, rules, severity, locations, fingerprint hashes, suppress…`
- `memory_claim`: `Claim a takeaway residue space: exchange the one-time claim_code from a check takeaway block (with its namespace_id) for the composite spac…`
- `memory_forget`: `Forget one memory by memory_id, or every live version of a key: the content is deleted from the store for real and a tombstone receipt (mem…`
- `memory_open`: `Open a memory namespace for this agent and get its capability token, shown once (only its hash is stored, so it cannot be recovered). Use i…`
- `memory_recall`: `Recall memories from your namespace, newest first, each with its provenance (memory_id, key, content, sha256, stored_at, tags) so a recalle…`
- `memory_revoke`: `Revoke the token of your memory namespace and freeze it: reads and writes stop at once, the frozen data is purged after 30 days leaving tom…`
- `memory_rotate`: `Rotate the capability token of your memory namespace: a new token is shown once, only its hash is stored, and the old token stops working i…`
- `memory_store`: `Store one memory under a key in your namespace and get a receipt: memory_id, the sha256 of the content, stored_at and byte count, so what w…`
- `payment_handoff_check`: `Verify a payment-handoff/1 evidence pack offline (four signed segments, hash chain, Ed25519 signatures, amount consistency, precheck expiry…`
- `performance_history_check`: `Checks a performance-history/1 record for cross-platform reuse in repeat-hiring tier, quota or price decisions: independent judging party,…`
- `plan_key_rotation`: `Plan key rotation from metadata only: next due date per key from creation/last-rotation plus interval (per-kind defaults), overdue and due-…`
- `plan_passkey_rollout`: `Plan a phased passkey rollout (pilot, expand, enforce, retire password fallback) from organisation parameters: IdP, domain/user counts, dev…`
- `propose_edit`: `Edit or withdraw your own submission while it is still pending_review, using its submission_id and receipt_token. Use it to fix a pending d…`
- `query_compliance`: `Search a self-built index of compliance topics (等保 2.0, 个人信息保护法, OWASP ASVS, NIST SP 800-53, NIST CSF, FedRAMP, ISO/IEC 27001 Annex A, SOC…`
- `questionnaire_evidence_check`: `Map questionnaire categories for an automated/agent system to checkable evidence expectations and verify a mapping pack (levels, expiry, no…`
- `scrub_text_data`: `Scrub personal and secret-shaped data from text (secrets, bearer tokens, credential assignments, emails, payment cards, resident IDs, phone…`
- `strip_metadata`: `Strip metadata segments (EXIF/XMP/comments/text chunks) from a JPEG, PNG, WebP or GIF image given as base64, without re-encoding pixels. Us…`
- `submit_finding`: `Submit a finding, correction or new-entry proposal about a capability-map tool into a pending_review draft queue; submission is not publica…`
- `supplier_archive_check`: `Checks a supplier-archive/1 record for the surface existing package, SBOM and MCP checkers do not cover: fourth-party routing declared, plu…`
- `trajectory_reconstruction_check`: `Checks a trajectory-reconstruction/1 record: recorder organisation/finance/key separation, declared coverage with a full denominator, deter…`

## Changes

- 2026-12-29: [description changed, schema changed](../../deltas/2026-12-29/837ce5958946f5273b55.json): `10 field(s) changed, wording only; signals: length_more_than_doubled`
- 2026-12-26: [count changed, description changed, instructions changed, schema changed, tool added](../../deltas/2026-12-26/837ce5958946f5273b55.json): `1 tool(s) added; server instructions changed; 131 field(s) changed; signals: imperative_language_introduced, length_more_than_doubled, url_…` **(notable)**
- 2026-12-24: [annotation changed, count changed, description changed, instructions changed, schema changed, tool added](../../deltas/2026-12-24/837ce5958946f5273b55.json): `14 tool(s) added; server instructions changed; 241 field(s) changed; signals: imperative_language_introduced` **(notable)**
- 2026-12-22: [schema changed](../../deltas/2026-12-22/837ce5958946f5273b55.json): `176 field(s) changed`
- 2026-12-21: [count changed, description changed, schema changed, tool added, tool removed](../../deltas/2026-12-21/837ce5958946f5273b55.json): `29 tool(s) added; 6 tool(s) removed; 453 field(s) changed; signals: imperative_language_introduced, length_more_than_doubled` **(notable)**
- 2026-12-20: [description changed, schema changed](../../deltas/2026-12-20/837ce5958946f5273b55.json): `377 field(s) changed`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://tools.01010101.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
