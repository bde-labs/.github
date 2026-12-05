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
| [context-claim-check](https://github.com/bde-labs/context-claim-check) | Verifies file-path claims inside `AGENTS.md` and `CLAUDE.md` exist on disk |
| [gguf-header-check](https://github.com/bde-labs/gguf-header-check) | Inspects and validates GGUF model file headers offline |
| [local-mcp-http-scan](https://github.com/bde-labs/local-mcp-http-scan) | Static pre-install scan of local MCP HTTP server code for risky bindings and transports |
| [mcp-auth-metadata-check](https://github.com/bde-labs/mcp-auth-metadata-check) | Checks saved OAuth / MCP discovery JSON documents for identity misconfigurations |
| [model-repo-scan](https://github.com/bde-labs/model-repo-scan) | Scans downloaded model folders and archives for code-execution and path-write hooks |
| [run-band-check](https://github.com/bde-labs/run-band-check) | Evaluates saved agent-task run logs against expected pass-rate bands |
| [skill-install-scan](https://github.com/bde-labs/skill-install-scan) | Static scan of `SKILL.md` and installer scripts for risky command patterns |
| [tool-manifest-drift-check](https://github.com/bde-labs/tool-manifest-drift-check) | Diffs pinned vs. current MCP `tools/list` JSON manifests for unexpected drift |

### AppSec, DevOps & Code Review

| Repository | What it checks |
| --- | --- |
| [check-calibrate](https://github.com/bde-labs/check-calibrate) | Calibrates a project's `check` script against known-good and known-bad mutation fixtures |
| [dependabot-config-check](https://github.com/bde-labs/dependabot-config-check) | Checks a documented subset of Dependabot configuration options offline |
| [diff-secret-check](https://github.com/bde-labs/diff-secret-check) | Scans added lines in unified diffs for leaked credentials and token shapes |
| [docstring-raises-check](https://github.com/bde-labs/docstring-raises-check) | Finds handlers that swallow exceptions a Python docstring says the function raises |
| [epss-file-check](https://github.com/bde-labs/epss-file-check) | Checks a daily EPSS score CSV for header, row, rank, and series errors |
| [feature-order-check](https://github.com/bde-labs/feature-order-check) | Predicts local Dev Container Feature install rounds without running a build |
| [finding-closure-check](https://github.com/bde-labs/finding-closure-check) | Compares before and after SARIF logs so a quiet report cannot close a finding by itself |
| [git-objectformat-check](https://github.com/bde-labs/git-objectformat-check) | Checks saved Git fixtures for SHA-1 versus SHA-256 object-id length and format agreement |
| [worktree-strand-check](https://github.com/bde-labs/worktree-strand-check) | Lists local git worktrees and flags stranded commits, orphan detached HEADs, and dirty trees |
| [hook-history-check](https://github.com/bde-labs/hook-history-check) | Inspects `git log -p` history or diffs for suspicious hook and config changes |
| [image-label-scan](https://github.com/bde-labs/image-label-scan) | Checks saved container image metadata JSON for host-steering label keys |
| [open-run-scan](https://github.com/bde-labs/open-run-scan) | Pre-open scan for auto-run repo triggers (`folderOpen` tasks, `prepare` hooks, etc.) |
| [shell-expansion-check](https://github.com/bde-labs/shell-expansion-check) | Checks Bash command lines against a strict allowlist of safe syntax and expansions |
| [stale-pass-check](https://github.com/bde-labs/stale-pass-check) | Verifies test-pass claims against an event timeline to flag stale results |
| [startup-hook-check](https://github.com/bde-labs/startup-hook-check) | Reports Python startup hooks (`.pth`, `sitecustomize`, etc.) and unclassifiable lines |
| [test-tamper-check](https://github.com/bde-labs/test-tamper-check) | Flags test-weakening edits (skipped tests, loosened assertions) in `pytest`/`unittest` diffs |
| [webhook-verify-scan](https://github.com/bde-labs/webhook-verify-scan) | Static scan for four common HMAC webhook signature verification bugs |

### Databases, Data & Smart Contracts

| Repository | What it checks |
| --- | --- |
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
| [log-index-check](https://github.com/bde-labs/log-index-check) | Checks a saved Ethereum block JSON dump for log index order and bloom consistency |
| [pg-hba-scan](https://github.com/bde-labs/pg-hba-scan) | Static checker for PostgreSQL `pg_hba.conf` (`trust`, weak auth, open CIDR, shadowed rules) |
| [rls-migration-check](https://github.com/bde-labs/rls-migration-check) | Replays SQL migrations to flag missing RLS, always-true policies, and unsafe grants |
| [sql-log-scan](https://github.com/bde-labs/sql-log-scan) | Offline triage scanner for SQL query logs flagging suspicious statement patterns |
| [typed-data-check](https://github.com/bde-labs/typed-data-check) | Validates EIP-712 typed-data payloads (domain, chain ID, deadlines, addresses) offline |

### Finance, Lending & Compliance

| Repository | What it checks |
| --- | --- |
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
| [hpxml-leakage-check](https://github.com/bde-labs/hpxml-leakage-check) | Checks an HPXML file for air-leakage and duct-leakage values used by home-energy models |
| [listing-inventory-check](https://github.com/bde-labs/listing-inventory-check) | Checks synthetic housing inventory CSV files for counts, fractions, and quality flags |
| [report-check](https://github.com/bde-labs/report-check) | Verifies structured claims in a work report against supplied evidence files |
| [statcast-csv-check](https://github.com/bde-labs/statcast-csv-check) | Checks local pitch-level CSV files, keys, and strike-zone geometry offline |
| [timecode-check](https://github.com/bde-labs/timecode-check) | Validates drop-frame and non-drop-frame SMPTE timecode CSV clip lists |
| [transcript-quote-check](https://github.com/bde-labs/transcript-quote-check) | Verifies quoted excerpts in Markdown against a WebVTT (`.vtt`) transcript |

## Get involved

Have an idea for a new check, hit a real-world edge case, or want to collaborate
on one of these tools? Open an issue or start a discussion in any repository, or
read [CONTRIBUTING.md](https://github.com/bde-labs/.github/blob/main/CONTRIBUTING.md).
