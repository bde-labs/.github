# BDE Labs

Small, focused, **offline, zero-dependency** developer tools and static checkers.

Every tool lives in its own MIT-licensed repository, runs on Python 3.9+ using
only the standard library, makes no network calls, and ships with an offline
test suite (`bash check`).

## Why standalone micro-checkers?

- **Auditable in minutes.** Each tool solves one concrete verification problem
  with small modules and explicit scope.
- **Zero dependency sprawl.** Clone and run with `python3 -B -m <package>` (or
  install with `pip` / `pipx` / `uvx` on repos with `pyproject.toml`).
- **Safe on untrusted inputs.** Scanners inspect saved files or `stdin` without
  importing, executing, or modifying what they analyze.

## Public tool catalog

New tools are published here continuously as they pass automated testing and
independent code review.

### AI, Agents & MCP Security

| Repository | What it checks |
| --- | --- |
| [agent-file-scan](https://github.com/bde-labs/agent-file-scan) | Pre-open static scan for hidden instructions in files coding agents read |
| [claude-mcp-policy-check](https://github.com/bde-labs/claude-mcp-policy-check) | Lints Claude Code MCP config scopes, environment expansion, and managed MCP policy offline |
| [context-claim-check](https://github.com/bde-labs/context-claim-check) | Verifies file-path claims inside `AGENTS.md` and `CLAUDE.md` exist on disk |
| [gguf-header-check](https://github.com/bde-labs/gguf-header-check) | Inspects and validates GGUF model file headers offline |
| [local-mcp-http-scan](https://github.com/bde-labs/local-mcp-http-scan) | Static pre-install scan of local MCP HTTP server code for risky bindings and transports |
| [mcp-auth-metadata-check](https://github.com/bde-labs/mcp-auth-metadata-check) | Checks saved OAuth / MCP discovery JSON documents for identity misconfigurations |
| [model-repo-scan](https://github.com/bde-labs/model-repo-scan) | Scans downloaded model folders and archives for code-execution and path-write hooks |
| [retry-wait-check](https://github.com/bde-labs/retry-wait-check) | Tell an agent whether one saved HTTP response says to wait, stop, or back off. |
| [run-band-check](https://github.com/bde-labs/run-band-check) | Evaluates saved agent-task run logs against expected pass-rate bands |
| [skill-install-scan](https://github.com/bde-labs/skill-install-scan) | Static scan of `SKILL.md` and installer scripts for risky command patterns |
| [tool-manifest-drift-check](https://github.com/bde-labs/tool-manifest-drift-check) | Diffs pinned vs. current MCP `tools/list` JSON manifests for unexpected drift |

### AppSec, DevOps & Code Review

| Repository | What it checks |
| --- | --- |
| [dpop-proof-check](https://github.com/bde-labs/dpop-proof-check) | Checks OAuth DPoP request transcripts offline |
| [copilot-pr-activity-check](https://github.com/bde-labs/copilot-pr-activity-check) | Checks saved Copilot pull request activity data offline |
| [ctrf-report-check](https://github.com/bde-labs/ctrf-report-check) | Checks CTRF test report structure, counts, and timing |
| [check-calibrate](https://github.com/bde-labs/check-calibrate) | Calibrates a project's `check` script against known-good and known-bad mutation fixtures |
| [dependabot-config-check](https://github.com/bde-labs/dependabot-config-check) | Checks a documented subset of Dependabot configuration options offline |
| [diff-secret-check](https://github.com/bde-labs/diff-secret-check) | Scans added lines in unified diffs for leaked credentials and token shapes |
| [docstring-raises-check](https://github.com/bde-labs/docstring-raises-check) | Finds handlers that swallow exceptions a Python docstring says the function raises |
| [epss-file-check](https://github.com/bde-labs/epss-file-check) | Checks a daily EPSS score CSV for header, row, rank, and series errors |
| [feature-order-check](https://github.com/bde-labs/feature-order-check) | Predicts local Dev Container Feature install rounds without running a build |
| [finding-closure-check](https://github.com/bde-labs/finding-closure-check) | Compares before and after SARIF logs so a quiet report cannot close a finding by itself |
| [git-objectformat-check](https://github.com/bde-labs/git-objectformat-check) | Checks saved Git fixtures for SHA-1 versus SHA-256 object-id length and format agreement |
| [ixdtf-timestamp-check](https://github.com/bde-labs/ixdtf-timestamp-check) | Validates RFC 9557 IXDTF and RFC 3339 timestamps, critical tags, and zoneinfo offsets offline |
| [plugin-archive-sign-check](https://github.com/bde-labs/plugin-archive-sign-check) | Offline verifier for signed plugin archive fixtures: SHA-256 digest and RSA PKCS#1 v1.5 signature against bundled signing keys. |
| [worktree-strand-check](https://github.com/bde-labs/worktree-strand-check) | Lists local git worktrees and flags stranded commits, orphan detached HEADs, and dirty trees |
| [hook-history-check](https://github.com/bde-labs/hook-history-check) | Inspects `git log -p` history or diffs for suspicious hook and config changes |
| [image-label-scan](https://github.com/bde-labs/image-label-scan) | Checks saved container image metadata JSON for host-steering label keys |
| [open-run-scan](https://github.com/bde-labs/open-run-scan) | Pre-open scan for auto-run repo triggers (`folderOpen` tasks, `prepare` hooks, etc.) |
| [shell-expansion-check](https://github.com/bde-labs/shell-expansion-check) | Checks Bash command lines against a strict allowlist of safe syntax and expansions |
| [stale-pass-check](https://github.com/bde-labs/stale-pass-check) | Verifies test-pass claims against an event timeline to flag stale results |
| [startup-hook-check](https://github.com/bde-labs/startup-hook-check) | Reports Python startup hooks (`.pth`, `sitecustomize`, etc.) and unclassifiable lines |
| [test-tamper-check](https://github.com/bde-labs/test-tamper-check) | Flags test-weakening edits (skipped tests, loosened assertions) in `pytest`/`unittest` diffs |
| [webhook-verify-scan](https://github.com/bde-labs/webhook-verify-scan) | Static scan for four common HMAC webhook signature verification bugs |
| [copilot-review-outcome-check](https://github.com/bde-labs/copilot-review-outcome-check) | Checks one saved repository Copilot code-review outcome offline |
| [dsse-envelope-check](https://github.com/bde-labs/dsse-envelope-check) | Validates DSSE v1.0.2 envelopes, computes canonical PAE, and verifies ECDSA P-256 signatures offline |

### Databases, Data & Smart Contracts

| Repository | What it checks |
| --- | --- |
| [create2-address-check](https://github.com/bde-labs/create2-address-check) | Checks CREATE2 addresses, checksums, hashing mistakes, and minimal proxy bytes offline |
| [clamm-position-check](https://github.com/bde-labs/clamm-position-check) | Checks concentrated-liquidity position snapshots and fee growth offline |
| [deposit-data-check](https://github.com/bde-labs/deposit-data-check) | Validates synthetic Ethereum staking deposit data offline |
| [abi-selector-check](https://github.com/bde-labs/abi-selector-check) | Checks Solidity ABI selectors and event topics with Keccak-256 offline |
| [alt-layout-check](https://github.com/bde-labs/alt-layout-check) | Checks synthetic Solana v0 transactions and address lookup tables offline |
| [asof-leak-check](https://github.com/bde-labs/asof-leak-check) | Flags look-ahead / point-in-time feature leakage in tabular datasets |
| [bar-integrity-check](https://github.com/bde-labs/bar-integrity-check) | Checks OHLCV time-series bar CSVs for timestamp gaps, ordering, and arithmetic consistency |
| [beacon-balance-check](https://github.com/bde-labs/beacon-balance-check) | Offline recheck of synthetic Ethereum validator balances against consensus formulas |
| [bolt12-offer-check](https://github.com/bde-labs/bolt12-offer-check) | Checks synthetic BOLT 12 offers offline for encoding, TLV, and field-rule errors |
| [data-streams-report-check](https://github.com/bde-labs/data-streams-report-check) | Checks made-up decoded Chainlink Data Streams v3 reports for feed, time, price band, and replay rules |
| [erc1155-uri-check](https://github.com/bde-labs/erc1155-uri-check) | Checks an ERC-1155 uri template, a token-ID list, and a metadata folder offline |
| [erc1271-check](https://github.com/bde-labs/erc1271-check) | Static scan of Solidity and Vyper contracts for ERC-1271 `isValidSignature` pitfalls |
| [erc6492-wrap-check](https://github.com/bde-labs/erc6492-wrap-check) | Checks ERC-6492 wrapped signatures and claimed verifier outcomes offline |
| [history-contract-check](https://github.com/bde-labs/history-contract-check) | Check synthetic beacon-root and history-storage logs against the EIP-4788 and EIP-2935 rings |
| [ibc-commit-check](https://github.com/bde-labs/ibc-commit-check) | Checks made-up IBC commitment packets for timeout, sequence, and acknowledgement rules |
| [json-patch-check](https://github.com/bde-labs/json-patch-check) | Validates and atomically simulates JSON Pointer, JSON Patch, and JSON Merge Patch documents offline |
| [log-index-check](https://github.com/bde-labs/log-index-check) | Checks a saved Ethereum block JSON dump for log index order and bloom consistency |
| [namespace-slot-check](https://github.com/bde-labs/namespace-slot-check) | Checks synthetic upgradeable-contract storage namespace constants offline |
| [op-fee-check](https://github.com/bde-labs/op-fee-check) | Check OP Stack receipt fee arithmetic against synthetic block data. |
| [pg-hba-scan](https://github.com/bde-labs/pg-hba-scan) | Static checker for PostgreSQL `pg_hba.conf` (`trust`, weak auth, open CIDR, shadowed rules) |
| [raydium-tick-array-check](https://github.com/bde-labs/raydium-tick-array-check) | Offline checker for Raydium-style CLMM pool snapshots: tick bounds, price bounds and tick-array start and coverage rules. |
| [rls-migration-check](https://github.com/bde-labs/rls-migration-check) | Replays SQL migrations to flag missing RLS, always-true policies, and unsafe grants |
| [sql-log-scan](https://github.com/bde-labs/sql-log-scan) | Offline triage scanner for SQL query logs flagging suspicious statement patterns |
| [typed-data-check](https://github.com/bde-labs/typed-data-check) | Validates EIP-712 typed-data payloads (domain, chain ID, deadlines, addresses) offline |

### Finance, Lending & Compliance

| Repository | What it checks |
| --- | --- |
| [cll-county-file-check](https://github.com/bde-labs/cll-county-file-check) | Checks county conforming loan limit CSV files for shape and arithmetic errors |
| [efw2-file-check](https://github.com/bde-labs/efw2-file-check) | Checks the structure and totals of SSA EFW2 wage files offline |
| [apy-check](https://github.com/bde-labs/apy-check) | Checks stated APY on synthetic savings and CD files against Regulation DD appendix A |
| [arm-reset-check](https://github.com/bde-labs/arm-reset-check) | Checks synthetic ARM index lookback, rate caps, payment recast, and notice dates |
| [assessment-cap-check](https://github.com/bde-labs/assessment-cap-check) | Offline check of synthetic parcel values against Texas, California, and Florida assessment caps |
| [deed-closure-check](https://github.com/bde-labs/deed-closure-check) | Checks synthetic metes-and-bounds deed calls for curve geometry, closure, and area |
| [deferral-limit-check](https://github.com/bde-labs/deferral-limit-check) | Rechecks synthetic 2026 and 2027 paycheck files against published retirement and HSA limits |
| [deposit-cover-check](https://github.com/bde-labs/deposit-cover-check) | Rechecks synthetic household deposit lists against pinned deposit-insurance category limits |
| [draw-request-check](https://github.com/bde-labs/draw-request-check) | Arithmetic and column-consistency checker for construction draw-request CSVs |
| [dscr-noi-check](https://github.com/bde-labs/dscr-noi-check) | Rechecks made-up rental pro formas and small loans for NOI, debt service, and DSCR |
| [fee-tolerance-check](https://github.com/bde-labs/fee-tolerance-check) | Offline arithmetic tolerance checker for synthetic loan-estimate vs. closing-disclosure CSVs |
| [fiscal-sum-check](https://github.com/bde-labs/fiscal-sum-check) | Rechecks published totals in saved U.S. Treasury Fiscal Data API JSON files |
| [fix-frame-check](https://github.com/bde-labs/fix-frame-check) | Checks FIX `tag=value` log framing, `BodyLength`, `CheckSum`, and data fields |
| [flood-zone-check](https://github.com/bde-labs/flood-zone-check) | Field-consistency pre-check for flood-zone CSV records |
| [heloc-statement-check](https://github.com/bde-labs/heloc-statement-check) | Rechecks synthetic HELOC statement finance charge, APR, roll-forward, and recast payment |
| [hmda-lar-check](https://github.com/bde-labs/hmda-lar-check) | Offline format pre-check for HMDA LAR files targeting the 2026 FIG layout |
| [irmaa-tier-check](https://github.com/bde-labs/irmaa-tier-check) | Checks CSV MAGI rows against the bundled 2027 IRMAA Part B and Part D tables |
| [ofx-statement-check](https://github.com/bde-labs/ofx-statement-check) | Offline structural and balance checker for OFX 2.x XML bank and credit-card statements |
| [order-filter-check](https://github.com/bde-labs/order-filter-check) | Checks planned paper orders against a saved exchange rule snapshot |
| [pain001-check](https://github.com/bde-labs/pain001-check) | Offline validator for ISO 20022 `pain.001` payment initiation XML files |
| [pfdr-response-rate-check](https://github.com/bde-labs/pfdr-response-rate-check) | Offline calculator for monthly data-access API response rates under 12 CFR 1033.311(c), with scheduled-downtime notice checks. |
| [qm-points-check](https://github.com/bde-labs/qm-points-check) | Offline calculator for the 12 CFR 1026.43(e)(3) qualified-mortgage points-and-fees cap with cited, to-the-cent results. |
| [qm-spread-check](https://github.com/bde-labs/qm-spread-check) | Offline tester for the 12 CFR 1026.43(e)(2)(vi) General QM price test: APR-APOR spread, tier limits and safe harbor. |
| [rap-payment-check](https://github.com/bde-labs/rap-payment-check) | Offline recompute of federal student loan RAP monthly payments that flags each made-up statement line that does not match. |

### Documents, Citations & Media

| Repository | What it checks |
| --- | --- |
| [bib-library-check](https://github.com/bde-labs/bib-library-check) | Cross-checks BibTeX citations against a supplied CSL-JSON reference library |
| [bps-layout-check](https://github.com/bde-labs/bps-layout-check) | Checks US Census Building Permits Survey county and place file layouts offline |
| [chars-table-check](https://github.com/bde-labs/chars-table-check) | Offline layout and arithmetic checker for U.S. Census Characteristics of New Housing tables |
| [epts-segment-check](https://github.com/bde-labs/epts-segment-check) | Checks that one saved football match's metadata, tracking, and events files agree |
| [ffmetadata-chapter-check](https://github.com/bde-labs/ffmetadata-chapter-check) | Checks an FFmpeg `ffmetadata` chapter file and prints the chapter table in seconds |
| [figure-evidence-check](https://github.com/bde-labs/figure-evidence-check) | Checks extracted numeric figure answers against supplied source page text |
| [film-code-check](https://github.com/bde-labs/film-code-check) | Validates Sportscode-style film-tag XML files offline |
| [geoid-check](https://github.com/bde-labs/geoid-check) | Checks Census place codes in a CSV for shape errors and county-list membership |
| [gpmf-klv-check](https://github.com/bde-labs/gpmf-klv-check) | Validates synthetic GoPro GPMF KLV telemetry payloads, TYPE layouts, SCAL scaling, and TSMP sample rates offline |
| [hpxml-leakage-check](https://github.com/bde-labs/hpxml-leakage-check) | Checks an HPXML file for air-leakage and duct-leakage values used by home-energy models |
| [listing-inventory-check](https://github.com/bde-labs/listing-inventory-check) | Checks synthetic housing inventory CSV files for counts, fractions, and quality flags |
| [report-check](https://github.com/bde-labs/report-check) | Verifies structured claims in a work report against supplied evidence files |
| [statcast-csv-check](https://github.com/bde-labs/statcast-csv-check) | Checks local pitch-level CSV files, keys, and strike-zone geometry offline |
| [timecode-check](https://github.com/bde-labs/timecode-check) | Validates drop-frame and non-drop-frame SMPTE timecode CSV clip lists |
| [transcript-quote-check](https://github.com/bde-labs/transcript-quote-check) | Verifies quoted excerpts in Markdown against a WebVTT (`.vtt`) transcript |

### More public tools

| Repository | What it checks |
| --- | --- |
| [45l-credit-check](https://github.com/bde-labs/45l-credit-check) | Offline checker for synthetic IRC section 45L credit worksheets and ENERGY STAR program versions. |
| [a6-rr-check](https://github.com/bde-labs/a6-rr-check) | Check one saved A6 line for a prefix length, an IPv6 address, and a prefix name. |
| [accept-neg-check](https://github.com/bde-labs/accept-neg-check) | Offline checker that shows which HTTP Accept range sets each offer's weight, and where other readers disagree. |
| [ach-file-check](https://github.com/bde-labs/ach-file-check) | Offline checker for synthetic US ACH payment files in the NACHA fixed-width layout. |
| [acp-trace-check](https://github.com/bde-labs/acp-trace-check) | Offline checker for saved Agent Client Protocol v1 JSON-line recordings. |
| [actions-policy-check](https://github.com/bde-labs/actions-policy-check) | Predict which GitHub Actions references a saved allow, block, and pin policy would block. |
| [adverse-action-check](https://github.com/bde-labs/adverse-action-check) | Offline checker for synthetic credit-decision logs against Regulation B notice rules. |
| [agent-card-check](https://github.com/bde-labs/agent-card-check) | Offline structure check for synthetic A2A v1.0 Agent Card JSON files. |
| [agent-feedback-check](https://github.com/bde-labs/agent-feedback-check) | Offline checker for synthetic ERC-8004 agent registration, feedback rows, and summary math. |
| [aigc-label-check](https://github.com/bde-labs/aigc-label-check) | Offline linter for saved GB 45438-2025 AI-content metadata label strings and carrier locations. |
| [amtrelay-rr-check](https://github.com/bde-labs/amtrelay-rr-check) | Check one saved AMTRELAY line for precedence, D-bit, relay type, and relay. |
| [apl-rr-check](https://github.com/bde-labs/apl-rr-check) | Check one saved APL line for family, prefix length, and address text. |
| [apr-tolerance-check](https://github.com/bde-labs/apr-tolerance-check) | Offline actuarial check that a disclosed closed-end APR is inside Regulation Z Appendix J tolerance. |
| [art50-marking-check](https://github.com/bde-labs/art50-marking-check) | Offline checker for synthetic AI-content marking plans against voluntary EU Article 50 Code measures. |
| [async-vault-check](https://github.com/bde-labs/async-vault-check) | Offline shape check for an ERC-7540 vault ABI and its ERC-165 interface ids. |
| [auth-tuple-check](https://github.com/bde-labs/auth-tuple-check) | Offline check of synthetic EIP-7702 authorization tuples before they are signed. |
| [bai2-control-check](https://github.com/bde-labs/bai2-control-check) | Offline checker for trailer totals, record counts, signs, and type codes in one saved BAI2 cash-management file. |
| [bankgirot-mod11-check](https://github.com/bde-labs/bankgirot-mod11-check) | Check one saved Swedish bank-account modulus-11 digit string. |
| [base-enc-check](https://github.com/bde-labs/base-enc-check) | Strict RFC 4648 checker for base64, base64url, base32, base32hex and hex strings: alphabet, padding and pad bits. |
| [batch-file-check](https://github.com/bde-labs/batch-file-check) | Offline validator and ID reconciler for OpenAI and Anthropic batch API request and result files. |
| [bcs-canon-check](https://github.com/bde-labs/bcs-canon-check) | Offline checker for canonical Binary Canonical Serialization (BCS) bytes against declared schemas. |
| [be-ogm-check](https://github.com/bde-labs/be-ogm-check) | Check one saved Belgian structured communication with modulo 97. |
| [bitcoin-uri-check](https://github.com/bde-labs/bitcoin-uri-check) | Offline checker for synthetic bitcoin: payment links against BIP 321. |
| [blob-fee-check](https://github.com/bde-labs/blob-fee-check) | Offline recheck of synthetic Ethereum blob-fee headers against a declared chainspec. |
| [bolt11-check](https://github.com/bde-labs/bolt11-check) | Offline BOLT 11 Lightning invoice decoder and validator with secp256k1 signature recovery. |
| [bond-accrual-check](https://github.com/bde-labs/bond-accrual-check) | Offline recheck of synthetic bond confirmations, accrued interest, and dirty totals. |
| [bot-signature-check](https://github.com/bde-labs/bot-signature-check) | Offline checker for HTTP message signatures on synthetic web bot requests. |
| [bundle-shape-check](https://github.com/bde-labs/bundle-shape-check) | Offline lint of a synthetic Solana bundle's size, duplicates, tip, and ordering. |
| [buydown-ipc-check](https://github.com/bde-labs/buydown-ipc-check) | Offline recheck of synthetic temporary rate buydowns, concession caps, and LTV. |
| [c2pa-state-check](https://github.com/bde-labs/c2pa-state-check) | Derive C2PA Valid or Trusted state from saved validation status codes. |
| [c30-release-check](https://github.com/bde-labs/c30-release-check) | Offline checker for U.S. Census C30 construction spending release workbooks, text, and time series. |
| [cache-trace-check](https://github.com/bde-labs/cache-trace-check) | Offline recheck of synthetic multi-hop HTTP cache traces and stated decisions. |
| [caip-id-check](https://github.com/bde-labs/caip-id-check) | Validate CAIP identifiers and manifests offline. |
| [cam-recon-check](https://github.com/bde-labs/cam-recon-check) | Offline recheck of a synthetic commercial lease CAM reconciliation. |
| [caption-pair-check](https://github.com/bde-labs/caption-pair-check) | Compare one SRT file and one WebVTT file for the same captions, times, and words. |
| [card-repayment-check](https://github.com/bde-labs/card-repayment-check) | Offline checker for synthetic credit card statement repayment disclosures and excess payment allocations. |
| [card-yaml-check](https://github.com/bde-labs/card-yaml-check) | Offline validator for synthetic Hugging Face model and dataset card YAML front matter and eval files. |
| [cas-rn-check](https://github.com/bde-labs/cas-rn-check) | Check one saved CAS Registry Number by its published remainder. |
| [cashout-ltv-check](https://github.com/bde-labs/cashout-ltv-check) | Recheck synthetic conventional cash-out LTV, CLTV, HCLTV, and seasoning clocks. |
| [cbor-det-check](https://github.com/bde-labs/cbor-det-check) | Offline RFC 8949 CBOR checker: well-formedness, deterministic encoding, NaN-key erratum, and a canonical rewriter. |
| [cctp-message-check](https://github.com/bde-labs/cctp-message-check) | Offline checker for synthetic CCTP V2 emitted and attested message pairs and receive contexts. |
| [cert-rr-check](https://github.com/bde-labs/cert-rr-check) | Check one saved CERT line for certificate type, key tag, algorithm, and base64. |
| [claude-settings-check](https://github.com/bde-labs/claude-settings-check) | Lint a Claude Code settings.json for permission rules and hook matchers that never match. |
| [clob-order-check](https://github.com/bde-labs/clob-order-check) | Recheck a synthetic prediction-market order, book, and response offline. |
| [closing-proration-check](https://github.com/bde-labs/closing-proration-check) | Recheck synthetic closing-sheet per diem, prepaid days, and prorations. |
| [cnpj-check](https://github.com/bde-labs/cnpj-check) | Check one saved Brazilian CNPJ offline. |
| [cobertura-report-check](https://github.com/bde-labs/cobertura-report-check) | Combine saved Cobertura XML reports and count each source line once. |
| [codeowners-check](https://github.com/bde-labs/codeowners-check) | Offline linter, owner resolver, and diff checker for GitHub and GitLab CODEOWNERS files. |
| [coinsurance-check](https://github.com/bde-labs/coinsurance-check) | Check made-up commercial property claim worksheets for coinsurance, deductible order, and agreed-value arithmetic. |
| [condo-project-check](https://github.com/bde-labs/condo-project-check) | Recompute made-up condo project eligibility tests and flag a questionnaire that states the wrong result. |
| [content-disp-check](https://github.com/bde-labs/content-disp-check) | Offline RFC 6266 and RFC 8187 checker for a saved Content-Disposition header: which filename wins and what risks it carries. |
| [conversion-gain-check](https://github.com/bde-labs/conversion-gain-check) | Recheck the arithmetic and replacement deadline on a made-up involuntary-conversion worksheet. |
| [cookie-check](https://github.com/bde-labs/cookie-check) | Offline RFC 6265 checker that shows how a saved Set-Cookie line and its cookie dates must be read. |
| [cot-legacy-check](https://github.com/bde-labs/cot-legacy-check) | Offline checker for CFTC Legacy Futures Only Commitments of Traders (COT) row identities, weekly changes, and release dates. |
| [csv-formula-scan](https://github.com/bde-labs/csv-formula-scan) | Report CSV cells that a spreadsheet may treat as a formula, without editing the file. |
| [csync-rr-check](https://github.com/bde-labs/csync-rr-check) | Check a saved CSYNC record line offline. |
| [cve-id-check](https://github.com/bde-labs/cve-id-check) | Check one saved CVE identifier against the published record-schema pattern. |
| [cvss-score-check](https://github.com/bde-labs/cvss-score-check) | Offline CVSS v3.1 vector parser and Base/Temporal score and severity band verifier. |
| [da-row-check](https://github.com/bde-labs/da-row-check) | Check made-up digital-asset sale rows against the written IRS 2026 Form 1099-DA box rules. |
| [device-grant-check](https://github.com/bde-labs/device-grant-check) | Offline checker for saved OAuth 2.0 device-flow transcripts: RFC 8628 fields, user-code entropy and polling. |
| [dname-rr-check](https://github.com/bde-labs/dname-rr-check) | Check one saved DNAME line for a single absolute domain name. |
| [dns-name-text-check](https://github.com/bde-labs/dns-name-text-check) | Check one absolute DNS name in master-file text for escapes, label size, and wire length. |
| [doa-rr-check](https://github.com/bde-labs/doa-rr-check) | Check one saved DOA presentation line: enterprise, type, location, media type, and base64. |
| [ds-rr-check](https://github.com/bde-labs/ds-rr-check) | Check one saved DS line for key tag, algorithm, digest type, and hex length. |
| [dst-xmp-check](https://github.com/bde-labs/dst-xmp-check) | Check synthetic XMP files for IPTC Digital Source Type and 2025.1 AI field shape. |
| [dti-rule-check](https://github.com/bde-labs/dti-rule-check) | Recheck made-up borrower files for front-end and back-end ratios under one declared agency. |
| [ears-csv-check](https://github.com/bde-labs/ears-csv-check) | Check Texas EARS-style appraisal roll CSV files for quotes, lengths, and record shape. |
| [ec-fields-check](https://github.com/bde-labs/ec-fields-check) | Offline field, opening, diagram, and elevation consistency checker for FEMA Elevation Certificate JSON records. |
| [energy-bench-check](https://github.com/bde-labs/energy-bench-check) | Check saved Chicago energy benchmarking data for structural and arithmetic errors. |
| [env-file-compat-check](https://github.com/bde-labs/env-file-compat-check) | Compare how Docker, Compose, Node, python-dotenv, and POSIX sh read one .env file. |
| [envelope-ua-check](https://github.com/bde-labs/envelope-ua-check) | Recheck made-up house takeoffs against a declared energy-code envelope table. |
| [erc6909-replay-check](https://github.com/bde-labs/erc6909-replay-check) | Offline ERC-6909 eth_getLogs replayer and balance, allowance, operator, and supply invariant checker. |
| [erc7579-exec-check](https://github.com/bde-labs/erc7579-exec-check) | Offline ERC-7579 execution mode and packed/batch calldata decoder and bounds checker. |
| [es-ccc-check](https://github.com/bde-labs/es-ccc-check) | Check one saved Spanish 20-digit account number offline. |
| [escrow-analysis-check](https://github.com/bde-labs/escrow-analysis-check) | Check one 12-month mortgage escrow projection against Regulation X aggregate rules. |
| [estimated-tax-check](https://github.com/bde-labs/estimated-tax-check) | Check a made-up Form 2210 estimated-tax penalty against IRC section 6654. |
| [etf-site-check](https://github.com/bde-labs/etf-site-check) | Check made-up ETF website files against the daily items in SEC Rule 6c-11. |
| [eui-rr-check](https://github.com/bde-labs/eui-rr-check) | Check one saved EUI48 or EUI64 line for six or eight hyphen-separated hex fields. |
| [facts-asof-check](https://github.com/bde-labs/facts-asof-check) | Check one saved SEC company-facts JSON file for shape, vintage, and as-of visibility. |
| [fcpxml-grid-check](https://github.com/bde-labs/fcpxml-grid-check) | Check Final Cut Pro XML timeline times against the sequence frame grid. |
| [fen-check](https://github.com/bde-labs/fen-check) | Check one saved Forsyth-Edwards Notation record offline. |
| [ff-factor-file-check](https://github.com/bde-labs/ff-factor-file-check) | Check a saved research-factor CSV for layout, keys, values, and annual identities. |
| [fha-mip-check](https://github.com/bde-labs/fha-mip-check) | Check made-up FHA loans against the published upfront and annual MIP chart. |
| [fi-business-id-check](https://github.com/bde-labs/fi-business-id-check) | Check one saved Finnish Business ID offline. |
| [fit-container-check](https://github.com/bde-labs/fit-container-check) | Check the header, CRCs, records, and file chain of a Garmin FIT file. |
| [flex-mod-check](https://github.com/bde-labs/flex-mod-check) | Check a made-up worksheet against the five-step Flex Modification waterfall. |
| [force-placed-check](https://github.com/bde-labs/force-placed-check) | Offline date-rule checker for synthetic force-placed hazard insurance notices, renewals, and refunds under 12 CFR 1024.37. |
| [form-1098-check](https://github.com/bde-labs/form-1098-check) | Check made-up Form 1098 mortgage-interest records against the stated IRS box rules. |
| [form-8606-check](https://github.com/bde-labs/form-8606-check) | Check synthetic Form 8606 Part I and Part II worksheet arithmetic. |
| [ghsa-id-check](https://github.com/bde-labs/ghsa-id-check) | Check one saved GHSA identifier against the published advisory pattern. |
| [gift-exclusion-check](https://github.com/bde-labs/gift-exclusion-check) | Check a made-up family gift ledger against annual-exclusion and split-gift rules. |
| [go-test-json-check](https://github.com/bde-labs/go-test-json-check) | Check one saved Go test JSON stream for test2json event rules. |
| [gosum-check](https://github.com/bde-labs/gosum-check) | Offline checker for Go go.sum checksum formatting, module/go.mod pairing, conflicting hashes, and h1 dirhash computation. |
| [gpos-rr-check](https://github.com/bde-labs/gpos-rr-check) | Check one saved GPOS line for three decimal strings and two published ranges. |
| [gs1-check-digit](https://github.com/bde-labs/gs1-check-digit) | Check one saved GTIN, GSIN, or SSCC digit string with the GS1 check digit. |
| [hecm-proceeds-check](https://github.com/bde-labs/hecm-proceeds-check) | Recheck made-up FHA HECM quotes for claim amount, principal limit, and upfront costs. |
| [hedera-addr-check](https://github.com/bde-labs/hedera-addr-check) | Check one saved Hedera address and ledger id offline. |
| [hin-check](https://github.com/bde-labs/hin-check) | Check one saved 12-character hull identification number offline. |
| [hl-order-wire-check](https://github.com/bde-labs/hl-order-wire-check) | Offline checker for unsigned exchange order wire envelopes, price and size grids, flags, and nonce windows. |
| [hls-playlist-check](https://github.com/bde-labs/hls-playlist-check) | Check one HLS playlist for RFC 8216 structure rules and for local-file URIs. |
| [hmda-demographic-check](https://github.com/bde-labs/hmda-demographic-check) | Encode made-up HMDA forms and check demographic row codes against the 2026 filing guide. |
| [hoepa-trigger-check](https://github.com/bde-labs/hoepa-trigger-check) | Test whether a made-up mortgage meets the federal HOEPA high-cost triggers. |
| [home-sale-exclusion-check](https://github.com/bde-labs/home-sale-exclusion-check) | Check made-up section 121 home-sale worksheets for ownership, use, and exclusion arithmetic. |
| [hpi-master-check](https://github.com/bde-labs/hpi-master-check) | Check a saved FHFA House Price Index master CSV for row shape, base period, and series gaps. |
| [hpml-escrow-check](https://github.com/bde-labs/hpml-escrow-check) | Check whether a made-up mortgage is a higher-priced mortgage loan and which escrow rules apply. |
| [http-digest-check](https://github.com/bde-labs/http-digest-check) | Offline checker for RFC 9530 Content-Digest and Repr-Digest fields in one saved HTTP message. |
| [http-frame-check](https://github.com/bde-labs/http-frame-check) | Offline RFC 9112 checker that finds where a saved HTTP/1.1 message ends and lists request-smuggling signals. |
| [hud-income-limit-check](https://github.com/bde-labs/hud-income-limit-check) | Check a HUD Section 8 income-limit workbook for size math, order, and year-over-year caps. |
| [hvs-table-check](https://github.com/bde-labs/hvs-table-check) | Check a Census Housing Vacancy Survey Table 8 workbook for inventory sums and published rates. |
| [iban-check](https://github.com/bde-labs/iban-check) | Check one saved IBAN string for shape, check digits, and remainder 1. |
| [ibond-rate-check](https://github.com/bde-labs/ibond-rate-check) | Offline checker for Series I savings bond inflation and composite rate arithmetic, holding periods, and purchase limits. |
| [imsc-text-check](https://github.com/bde-labs/imsc-text-check) | Offline static subset checker for UTF-8 TTML subtitles targeting IMSC 1.3 Text Profile and EBU-TT-D 1.0.1. |
| [info-return-check](https://github.com/bde-labs/info-return-check) | Offline checker for published 2026 and 2027 federal 1099-NEC, 1099-MISC, and 1099-K reporting thresholds on synthetic CSV rows. |
| [installment-sale-check](https://github.com/bde-labs/installment-sale-check) | Check made-up Form 6252 installment-sale worksheets for line math, gross profit, and deferred-tax interest. |
| [instruction-chain-check](https://github.com/bde-labs/instruction-chain-check) | List the Codex and Copilot instruction files that apply to one path in a described tree. |
| [intent-order-check](https://github.com/bde-labs/intent-order-check) | Offline checker for synthetic ERC-7683 intent orders, ERC-7930 address envelopes, framed ABI values, and dependency plans. |
| [intraday-margin-check](https://github.com/bde-labs/intraday-margin-check) | Recheck one account-day of margin arithmetic against the FINRA Rule 4210 minimums. |
| [ipseckey-rr-check](https://github.com/bde-labs/ipseckey-rr-check) | Check one saved IPSECKEY line for precedence, gateway, algorithm, and key. |
| [issn-check](https://github.com/bde-labs/issn-check) | Check one saved ISSN with modulus-11 weights 8 through 2. |
| [jcs-canon-check](https://github.com/bde-labs/jcs-canon-check) | Offline RFC 8785 JSON canonicalizer: exact signing bytes, SHA-256, and I-JSON input checks. |
| [jp-corp-num-check](https://github.com/bde-labs/jp-corp-num-check) | Check one saved Japanese corporate number offline. |
| [jv-waterfall-check](https://github.com/bde-labs/jv-waterfall-check) | Recheck a joint-venture distribution waterfall tier by tier, to the cent. |
| [k8s-error-goroutine-check](https://github.com/bde-labs/k8s-error-goroutine-check) | Keep the non-nil messages from a list of goroutine results, and print them in byte order. |
| [k8s-minimum-check](https://github.com/bde-labs/k8s-minimum-check) | Check that one integer is at least a stated lower bound. |
| [kid-mod11-check](https://github.com/bde-labs/kid-mod11-check) | Check one saved Norwegian KID with modulus 11 offline. |
| [l32-rr-check](https://github.com/bde-labs/l32-rr-check) | Check one saved L32 line for a 16-bit preference and four decimal locator octets. |
| [lease-schedule-check](https://github.com/bde-labs/lease-schedule-check) | Recheck a lessee lease schedule against ASC 842 classification and payment math. |
| [lending-risk-check](https://github.com/bde-labs/lending-risk-check) | Recheck made-up Aave-style and Comet-style lending risk numbers from local JSON. |
| [lfs-pointer-check](https://github.com/bde-labs/lfs-pointer-check) | Offline Git LFS pointer and Batch API request/response validator modeling git lfs pointer --check and --strict. |
| [lien-deadline-check](https://github.com/bde-labs/lien-deadline-check) | Check made-up Texas construction lien notice, affidavit, and reserve dates from local JSON. |
| [lihtc-rent-check](https://github.com/bde-labs/lihtc-rent-check) | Recheck made-up affordable-housing rent limits and applicable fractions from local JSON. |
| [like-kind-exchange-check](https://github.com/bde-labs/like-kind-exchange-check) | Recheck made-up section 1031 exchange deadlines and Form 8824 lines from local JSON. |
| [llpa-check](https://github.com/bde-labs/llpa-check) | Recheck made-up loan-level price adjustment grids and stacked fees from local JSON. |
| [lm-eval-results-check](https://github.com/bde-labs/lm-eval-results-check) | Offline arithmetic consistency checker for lm-evaluation-harness results.json accuracy, standard error, and group-mean scores. |
| [loc-rr-check](https://github.com/bde-labs/loc-rr-check) | Check one saved LOC line for coordinates, altitude, and size encoding. |
| [loss-draft-check](https://github.com/bde-labs/loss-draft-check) | Check mortgage insurance loss-draft repair draws against one restated rule set. |
| [lossmit-timeline-check](https://github.com/bde-labs/lossmit-timeline-check) | Check mortgage servicing dates against Regulation X loss-mitigation timing rules. |
| [loudness-report-check](https://github.com/bde-labs/loudness-report-check) | Compare delivery-report loudness claims with an ITU-R BS.1770-5 measurement of a local WAV. |
| [lt-entity-check](https://github.com/bde-labs/lt-entity-check) | Check one saved Lithuanian legal entity code offline. |
| [lu-entity-check](https://github.com/bde-labs/lu-entity-check) | Check one saved Luxembourg entity identifier offline. |
| [luld-band-check](https://github.com/bde-labs/luld-band-check) | Recheck US equity Limit Up-Limit Down bands from local settings and events. |
| [mcp-shot-code-check](https://github.com/bde-labs/mcp-shot-code-check) | Offline validator for Match Charting Project tennis CSV structure, shot-code grammar, serve pairs, and winner parity. |
| [mic-ref-check](https://github.com/bde-labs/mic-ref-check) | Offline checker for trade Market Identifier Codes (MICs) against a local ISO 10383 registry CSV. |
| [min-check](https://github.com/bde-labs/min-check) | Offline validator for synthetic 18-digit Mortgage Identification Numbers (MINs), check digits, and Org ID membership. |
| [mlbom-check](https://github.com/bde-labs/mlbom-check) | Checks CycloneDX machine learning bills of materials for internal consistency. |
| [mmsi-check](https://github.com/bde-labs/mmsi-check) | Classify one saved nine-digit maritime identity by its ITU-R M.585-10 prefix. |
| [moldudp-gap-check](https://github.com/bde-labs/moldudp-gap-check) | Offline checker for recorded MoldUDP64 packets: sequence gaps and ITCH message lengths. |
| [mrz-check](https://github.com/bde-labs/mrz-check) | Check one saved MRZ data element by its check digit. |
| [n-number-check](https://github.com/bde-labs/n-number-check) | Check one saved U.S. aircraft registration number offline. |
| [naptr-rr-check](https://github.com/bde-labs/naptr-rr-check) | Check one saved NAPTR line for order, preference, flags, and replacement. |
| [nfip-premium-check](https://github.com/bde-labs/nfip-premium-check) | Check flood insurance premium arithmetic in synthetic declarations. |
| [nfl-pbp-check](https://github.com/bde-labs/nfl-pbp-check) | Offline consistency checker for synthetic 372-column nflverse-format play-by-play CSV files. |
| [nid-rr-check](https://github.com/bde-labs/nid-rr-check) | Check one saved NID line for a 16-bit preference and a 64-bit node identifier. |
| [nl-account-check](https://github.com/bde-labs/nl-account-check) | Check one saved Dutch account number with the 11-proof and reject a Postbank number. |
| [no-org-check](https://github.com/bde-labs/no-org-check) | Check one saved Norwegian organisation number offline. |
| [nrc-table-check](https://github.com/bde-labs/nrc-table-check) | Offline consistency checker for U.S. Census New Residential Construction (NRC) permits, starts, and completions CSV tables. |
| [nsec3-rr-check](https://github.com/bde-labs/nsec3-rr-check) | Check a saved NSEC3 RDATA line for field and type findings. |
| [nsec3param-rr-check](https://github.com/bde-labs/nsec3param-rr-check) | Check one saved NSEC3PARAM line for hash algorithm, flags, iterations, and salt. |
| [nxt-rr-check](https://github.com/bde-labs/nxt-rr-check) | Check one saved NXT line for the next name and the type bitmap. |
| [openpgpkey-rr-check](https://github.com/bde-labs/openpgpkey-rr-check) | Check one saved OPENPGPKEY line for a single base64 key and its padding. |
| [oracle-config-check](https://github.com/bde-labs/oracle-config-check) | Offline checker for oracle configuration files and common wiring errors. |
| [orcid-check](https://github.com/bde-labs/orcid-check) | Check one saved ORCID https URI against the published checksum loop. |
| [osv-record-check](https://github.com/bde-labs/osv-record-check) | Check one saved OSV JSON record for schema 1.9.3 field rules. |
| [pl-nip-check](https://github.com/bde-labs/pl-nip-check) | Check one saved Polish TIN offline. |
| [psbt2-field-check](https://github.com/bde-labs/psbt2-field-check) | Offline validator for BIP-370 PSBT version 2 structure, required and forbidden fields, value bounds, and locktime rules. |
| [ptc-reconcile-check](https://github.com/bde-labs/ptc-reconcile-check) | Offline checker for synthetic Form 8962 Premium Tax Credit worksheets (2025-2026) and Table 2 verification. |
| [punycode-check](https://github.com/bde-labs/punycode-check) | Strict offline RFC 3492 Punycode codec and RFC 5890/5891 A-label, U-label and domain-name checker. |
| [px-rr-check](https://github.com/bde-labs/px-rr-check) | Check one saved PX line for a 16-bit preference and two absolute domain names. |
| [qof-test-check](https://github.com/bde-labs/qof-test-check) | Offline arithmetic checker for synthetic Form 8996 Qualified Opportunity Fund 90% asset test, penalty, and improvement schedules. |
| [qr-reference-check](https://github.com/bde-labs/qr-reference-check) | Check one saved Swiss QR reference with modulo 10 recursive. |
| [request-fee-check](https://github.com/bde-labs/request-fee-check) | Replay made-up EIP-7002 and EIP-7251 request-contract blocks offline: recompute fees, reverts, queue state and drain time. |
| [retro-plays-check](https://github.com/bde-labs/retro-plays-check) | Offline checker for synthetic Retrosheet-format play-by-play CSV rows and optional gameinfo reconciliation. |
| [rrsig-rr-check](https://github.com/bde-labs/rrsig-rr-check) | Check one saved RRSIG line for covered type, algorithm status, times, signer, and signature length. |
| [s10-check](https://github.com/bde-labs/s10-check) | Check one saved 13-character UPU S10 identifier offline. |
| [safe-batch-check](https://github.com/bde-labs/safe-batch-check) | Check saved Safe Transaction Builder batch JSON files for checksum, address, calldata and selector faults before signing. |
| [safetensors-header-check](https://github.com/bde-labs/safetensors-header-check) | Check the header of a .safetensors file for holes, overlaps, size and dtype faults without loading tensor data. |
| [sarif-upload-check](https://github.com/bde-labs/sarif-upload-check) | Offline checker for selected SARIF properties in GitHub code scanning uploads. |
| [savers-match-check](https://github.com/bde-labs/savers-match-check) | Check Saver's Match arithmetic for synthetic households: eligibility, MAGI percentage, contributions and the match amount. |
| [sbe-layout-check](https://github.com/bde-labs/sbe-layout-check) | Offline schema validator, layout checker, and hex message decoder for synthetic FIX SBE 1.0 fixtures. |
| [scene-csv-check](https://github.com/bde-labs/scene-csv-check) | Check a PySceneDetect list-scenes CSV for gaps, overlaps, off-by-one frames and time or timecode mismatches. |
| [scte35-event-check](https://github.com/bde-labs/scte35-event-check) | Offline checker for synthetic SCTE 35 Part 1 and Part 2 cue messages, CRC framing, and event counters. |
| [se-tax-check](https://github.com/bde-labs/se-tax-check) | Recompute 2026 Schedule SE self-employment tax line by line and flag each stated line that disagrees, with the likely wrong step. |
| [security-id-check](https://github.com/bde-labs/security-id-check) | Offline validator for synthetic ISIN, CUSIP, FIGI, and SEDOL security identifier records in CSV or JSON. |
| [sink-rr-check](https://github.com/bde-labs/sink-rr-check) | Check one saved SINK presentation line: two coding octets and base64 data. |
| [spdx-doc-check](https://github.com/bde-labs/spdx-doc-check) | Offline checker for synthetic SPDX 2.3.1 JSON SBOM files with optional CISA 2026 field presence reporting. |
| [srv-rr-check](https://github.com/bde-labs/srv-rr-check) | Reports whether one saved DNS SRV line has a legal priority, weight, port, and target. |
| [ss-taxable-check](https://github.com/bde-labs/ss-taxable-check) | Recompute IRS Publication 915 Worksheet 1 taxable Social Security benefits with exact fractions and name the wrong line. |
| [sse-stream-check](https://github.com/bde-labs/sse-stream-check) | Replay saved Server-Sent Events streams by the WHATWG rules and name the parsing shortcut behind a wrong event count. |
| [sshfp-rr-check](https://github.com/bde-labs/sshfp-rr-check) | Check one saved SSHFP line for algorithm, fingerprint type, and hex length. |
| [svcb-rr-check](https://github.com/bde-labs/svcb-rr-check) | Check a saved SVCB or HTTPS file for alias mode, duplicate keys, and parameter consistency. |
| [systemd-time-span-check](https://github.com/bde-labs/systemd-time-span-check) | Check one saved systemd time span and print its microsecond total. |
| [tap-report-check](https://github.com/bde-labs/tap-report-check) | Check one saved TAP 14 text report for version, plan, test point, and bailout rules. |
| [tape-condition-check](https://github.com/bde-labs/tape-condition-check) | Rebuild consolidated high, low, last and volume from trade sale conditions (CTA and UTP tables) and flag a stated bar that disagrees. |
| [tlsa-rr-check](https://github.com/bde-labs/tlsa-rr-check) | Check one saved TLSA line for usage, selector, matching type, and hash length. |
| [trec-days-check](https://github.com/bde-labs/trec-days-check) | Offline deadline calculator and verifier for synthetic Texas TREC form 20-19 paragraph 5 contract dates. |
| [tw-ban-check](https://github.com/bde-labs/tw-ban-check) | Check one saved Taiwan business administration number offline. |
| [uri-rr-check](https://github.com/bde-labs/uri-rr-check) | Reports whether one saved DNS URI line has a legal priority, weight, and quoted target. |
| [uuid-check](https://github.com/bde-labs/uuid-check) | Offline RFC 9562 UUID parser and list checker: versions, timestamps, name-based rebuilds and errata-corrected vectors. |
| [va-loan-math-check](https://github.com/bde-labs/va-loan-math-check) | Offline recheck of VA home-loan math on JSON loan files: funding fee, guaranty and entitlement, down payment and residual income. |
| [value-acceptance-check](https://github.com/bde-labs/value-acceptance-check) | Offline checker for mortgage casefile CSV rows against Fannie Mae value acceptance (appraisal waiver) exclusions and exercise steps. |
| [vault-rounding-check](https://github.com/bde-labs/vault-rounding-check) | Offline checker that redoes ERC-4626 vault share and asset conversions in exact integers and flags rounding in the wrong direction. |
| [verify-scope-check](https://github.com/bde-labs/verify-scope-check) | Offline checker that labels an agent's 'it works' claims as backed, proxy-only or unbacked from a JSON Lines event timeline. |
| [vex-statement-check](https://github.com/bde-labs/vex-statement-check) | Offline completeness and consistency checker for OpenVEX 0.2.0 and CSAF 2.0/2.1 VEX documents. |
| [vin-check](https://github.com/bde-labs/vin-check) | Check one saved 17-character VIN check digit offline. |
| [voucher-rent-check](https://github.com/bde-labs/voucher-rent-check) | Offline verifier for synthetic HUD Housing Choice Voucher income, TTP, HAP, and 40% cap calculations. |
| [xsd-duration-check](https://github.com/bde-labs/xsd-duration-check) | Check one saved XML Schema duration against the XSD 1.1 lexical expression. |
| [zonemd-rr-check](https://github.com/bde-labs/zonemd-rr-check) | Reports whether one saved DNS ZONEMD line has a legal serial, scheme, hash algorithm, and digest length. |

## Get involved

Have an idea for a new check, hit a real-world edge case, or want to collaborate
on one of these tools? Open an issue or start a discussion in any repository, or
read [CONTRIBUTING.md](https://github.com/bde-labs/.github/blob/main/CONTRIBUTING.md).
