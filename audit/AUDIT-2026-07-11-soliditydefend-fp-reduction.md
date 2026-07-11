# Security Audit — SolidityDefend false-positive reduction (8 detectors)

- **Date:** 2026-07-11
- **Scope:** `SolidityDefend` — `crates/detectors/src/{access_control,centralization_risk,dos_unbounded_operation,erc20_approve_race,external,proxy_storage_collision,timestamp,validation/array_bounds}.rs`, plus `crates/detectors/tests/test_front_running.rs`, `tests/validation/ground_truth.json`, `docs/detectors/all_detectors.json`, `Cargo.toml` (version bump).
- **Linear:** ADV-204
- **Change class:** static-analysis detector logic (string/AST heuristics) + test/data updates. No runtime service, no network, no persistence.

## Result: PASS (no FAIL, no WARN)

| # | Check | Result | Notes |
|---|-------|--------|-------|
| 1 | Secrets / tokens / keys | PASS | No secrets in the diff. Only heuristic match was the word "token" in changelog prose. |
| 2 | Input validation | N/A | No user-facing input surface; detectors consume already-parsed AST/source. |
| 3 | Auth boundaries | N/A | No endpoints or routes added. |
| 4 | XSS / injection (shell / SQL / eval) | PASS | No `Command`/`process`/SQL/`eval` sinks added. Detector edits are `str::contains` and AST-walk predicates only. |
| 5 | Supply chain / new dependencies | PASS | `Cargo.toml` change is the version bump 2.0.12 → 2.0.13 only. No new crates. |
| 6 | External URLs / network calls | PASS | No `reqwest`/`fetch`/socket calls added. |
| 7 | Consent gates (BSO-SEC-031/041) | N/A | No sub-processor or data-processing surface. |
| 8 | Inter-service auth (BSO-SEC-028) | N/A | No token comparison paths touched. |
| 9 | Dynamic-registry anti-pattern | N/A | No scanner/model/provider list literals; change is internal detector logic. |

## Observations

- The edits **narrow** detector output (add suppression guards, fix a boolean-precedence bug, downgrade one severity). They cannot broaden the attack surface of the tool.
- One behavioral note verified during review: the `centralization-risk` fix corrects an `A || B || (C && guard)` operator-precedence bug so the owner-gate guard now applies to all arbitrary-transfer patterns — a correctness fix, not a security-relevant change to the scanner itself.
- No secrets, credentials, or environment values appear in any changed file. `.env` is not staged.

## Verification evidence

- `git diff` grep for secrets / network / injection sinks / new deps — all clean (see Phase 2 of the ship run).
- Full detector + validation test suites green (see companion Phase 3 record on ADV-204).
