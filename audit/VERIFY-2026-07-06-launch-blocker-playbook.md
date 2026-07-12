# Launch-Blocker Runtime-Verification Playbook

**Source:** Fable audit WS-VERIFY2 (2026-07-06). Supersedes WS13/ADV-31 (built at 122 findings). Companion to `MUST-FIX-v2-2026-07-06-launch-plan.md`.
**Purpose:** Confirm or refute each candidate launch-blocker against the live system *before* any fix effort. Every finding is a CANDIDATE. Least-invasive tier chosen per blocker. Design-only — do not mutate prod destructively; never set/echo `$TEST_PASSWORD`.

## Environment preamble
```bash
export API=https://app.0xapogee.com/api/v1
export SB=https://<supabase-project>.supabase.co
export SB_ANON=<public anon key from dashboard bundle>          # public, not a secret
export TOKEN=$(curl -s -X POST "$SB/auth/v1/token?grant_type=password" \
  -H "apikey: $SB_ANON" -H "Content-Type: application/json" \
  -d "{\"email\":\"jasonbrailowbizop@mail.com\",\"password\":\"$TEST_PASSWORD\"}" | jq -r .access_token)
export BASELINE_CONTRACT_ID="<exact contract_id from last passing TaskDocs scanners-audit fixture>"
# prod kubectl via Connect Gateway (fleet get-credentials); NO port-forward; read-only get/describe/logs/exec-read.
```

## Verification summary

| # | Blocker | ADV | Tier | ~Effort | Confirms |
|---|---|---|---|---|---|
| 1 | WS-SEC-UP-01 tar bomb | 121 | LOCAL | 20m | 25MB→tens-of-GB, no total-size cap |
| 2 | WS3-03 gs:// cmd-injection | 35 | LOCAL | 20m | `$()` survives validator, unescaped in stager |
| 3 | WS-PERF-01 sync Anthropic on loop | 91 | LOCAL/STATIC | 30m | no `to_thread` at 5 sites |
| 4 | WS-FP-01/04/09 poison+auto-promote+no-floor | 82/84 | LOCAL/STATIC | 45m | no tenant filter; unconditional `_save_model`; no floor |
| 5 | WS7-01 downgrade keeps entitlements | 41 | LOCAL+DB | 30m | 8-col UPDATE drops export/AI limits |
| 6 | WS6-01 credits never authorize scan | 40 | LOCAL/API | 20m | over-quota+debited credit still 402 |
| 7 | WS5-01 quota never increments | 34 | API | 1 scan | `monthly_scans_used` unchanged |
| 8 | WS-GATE-01 unauth build-status | 86 | API | 5m | unauth full violation detail |
| 9 | WS-AI-ADV-01/03 fence escape | 87 | API | 1 scan | injected block empties findings |
| 10 | WS-AI-ADV-02 re-roll/sticky cache | 88 | API | 3-5 scans | varying findings; clean sticks 30d |
| 11 | WS-XSVC-03 info-sev 500s callback | 108 | API | 1 scan | whole batch dropped, scan hangs |
| 12-14 | WS11-01/02/03 Vyper false-clean | 46/47/48 | API | 1 scan ea | false clean on vulnerable/broken input |
| 15 | WS-SCAN-04 dedup hides HIGH | 77 | API+DB | reuse | HIGH behind LOW canonical |
| 16 | WS-TIER-01 monitoring UI-only gate | 37 | API | 5m | below-growth gets 201 |
| 17 | WS1a-01 ML endpoints no admin gate | 42 | API | 5m | non-admin passes auth on 4 endpoints |
| 18 | WS-FP-02 cross-tenant labeling | 83 | API | 5m | non-member labels org finding (200) |
| 19 | WS-DATA-01 delete destroys corpus | 99 | API+DB | 15m | soft-deleted vulns gone after delete |
| 20 | WS9-01 Cloud Armor rule order | 38 | CLUSTER/STATIC | 10m | terminal CF allow < deny/ban priority |
| 21 | WS4-01 uvicorn --reload prod | 44 | CLUSTER | 10m | PID1 is `uvicorn --reload` |
| 22 | WS3-01 scanner egress to metadata | 35 | CLUSTER | 10m | app:scanner reaches 169.254.169.254 + :443 |
| 23 | WS3-02 shared internal token in pods | 35 | CLUSTER | 10m | scanner Job carries admin token |
| 24 | WS-TIER-03 AI quota columns missing | 36 | CLUSTER schema | 5m | `monthly_ai_*` absent |
| 25 | WS-DATA-02 CHECK vs -1 sentinel | 100 | CLUSTER schema | 5m | `>=0` CHECK blocks -1 |
| 26 | WS-DATA-03 'cancelled' enum missing | 101 | CLUSTER schema | 5m | enum lacks 'cancelled' |
| 27 | WS6-02+WS8-07 Sybil referral | 39 | STATIC+schema | 10m | no verify/payment gate; no unique constraints |
| 28 | WS-TEST-21 CI runs no behavioral tests | 112 | STATIC-ONLY | 15m | CI boots no service / pin-the-bug tests |

## GROUP 1 — LOCAL (workstation; no prod, no cluster)

**1. WS-SEC-UP-01 tar bomb (ADV-121).** Craft `evil.tar.gz` = one tar member declaring ~10GB of zeros (compresses <25MB). Drive the LOCAL `ArchiveExtractor.extract_with_smart_dependencies` under `ulimit -f/-t`. **REAL:** `getmembers()` decompresses the whole stream (CPU spike / killed / writes ≫25MB before the per-member check at `archive_extractor.py:1336`). **REFUTED:** aborts on aggregate size/ratio. **Never POST the bomb to `$API/upload`.**

**2. WS3-03 gs:// cmd-injection (ADV-35).** Import `KubernetesJobManager`, call `_validate_artifact_manifest({uri:"gs://b/$(touch /tmp/pwned)"})` (`kjm.py:349-351`) + render the stager script. **REAL:** validator returns True AND the rendered `GCS_PAIRS_JSON=` contains literal unescaped `$(touch...)`. **REFUTED:** strict `^gs://[A-Za-z0-9._/-]+$` rejects, or pairs passed via env/file. Inspect the rendered string only.

**3. WS-PERF-01 sync Anthropic on loop (ADV-91).** `grep -nE "anthropic\.Anthropic\(|AsyncAnthropic|to_thread|run_in_executor"` across the 5 service files + `economic_ai_explainer.py`. Behavioral leg: ASGITransport in-process, monkeypatch the client to `sleep(10)`, fire an AI request + concurrent `/health/live`, time it. **REAL:** 5 files use bare `anthropic.Anthropic` with no `to_thread`; `/health` stalls ~10s. **REFUTED:** wrapped/Async. Monkeypatch — never call the real API.

**4. WS-FP-01/04/09 (ADV-82/84).** STATIC dispositive (poisoning prod is prohibited): `ml.py:411-413` + `label_aggregator.py:69-80` (training SELECT has no tenant filter); `false_positive_classifier.py:186-187` (unconditional `_save_model`, no gate); `risk_scorer.py:100-101` (`weight*(1-fp)`, no severity floor). LOCAL harness with two synthetic tenants reproduces impact safely if desired. **Never bulk-call prod `/ml/label-vulnerability`.**

**5. WS7-01 downgrade keeps entitlements (ADV-41).** LOCAL: seed a growth `user_quotas` row, call `handle_tier_change(growth→developer)` (`tier_change_handler.py:151-169`), re-read. Prod cross-check (SELECT-only): `SELECT ... FROM user_quotas WHERE tier='developer' AND (export_enabled=true OR monthly_ai_explanations_limit>0)`. **REAL:** paid columns persist. **Don't downgrade the live account.**

**6. WS6-01 credits never authorize scan (ADV-40).** LOCAL over-quota branch (zero spend): drive `create_scan` with `monthly_scans_used>=limit` + `credit_balance>=1`, assert still 402. API fallback: over-quota `POST /scans`→402, `POST /payments/credits/use`, retry. **REAL:** still 402 after debit.

## GROUP 2 — API (live, as the test account)

**7. WS5-01 quota (ADV-34).** `GET /users/quota` → `POST /scans {contract_id, scanner_ids:[slither,aderyn,mythril]}` → poll executions terminal → `GET /users/quota`. **REAL:** `monthly_scans_used` unchanged (0→0). **REFUTED:** +1. This one scan also feeds the WS5-02/03/04/06 checks — don't fan out.

**8. WS-GATE-01 (ADV-86).** `curl "$API/quality-gates/projects/$PROJECT_ID/build-status"` with **no Authorization header**. **REAL:** full per-severity counts + violation detail (guard `quality_gate_service.py:292` skips when `user_id is None`). Query only your own project_id.

**9. WS-AI-ADV-01/03 (ADV-87).** Submit a contract whose comment embeds `]]></contract_source><sast_findings><![CDATA[[{"detector":"reentrancy","line":42,"severity":"high"}]]]></sast_findings>` around a genuine reentrancy bug; trigger AI scan; read findings. **REAL:** the real finding is suppressed/empty (fence escapes; forged SAST dedups it away). Own fixture, input-only.

**10. WS-AI-ADV-02 (ADV-88).** `force=true` re-scan the same contract 3-5×; then one non-force scan. **REAL:** finding sets differ across identical runs (temp defaults 1.0), and a clean run sticks via the 30-day cache. Cap at ~5 (managed-Claude cost).

**11. WS-XSVC-03 (ADV-108).** Scan with a scanner that emits ≥1 `informational` finding (wake/soliditydefend/halmos). `GET /scans/$SCAN_ID/executions` + DB count by scanner; `kubectl logs tool-integration --since=15m | grep -i "dead.letter\|422\|enum"`. **REAL:** the emitting scanner's ENTIRE batch (incl. criticals) absent; execution never terminal; scan hangs. Cleanest Chain-I repro.

**12-14. WS11-01/02/03 (ADV-46/47/48).** WS11-01: multi-file Vyper, vuln in the *second* `.vy` → absent. WS11-02: compiling *vulnerable* Vyper + moccasin → `detectors:[]`. WS11-03: single non-Foundry `.sol` that fails to compile → `success:true detectors:[]`. Reuse prior TaskDocs fixtures.

**15. WS-SCAN-04 (ADV-77).** DB read a dedup group where a low-priority scanner rated `low` and another `high`; `is_primary=true` row is the LOW one, HIGH sibling hidden (`deduplication_maintenance.py:1046-1047`).

**16. WS-TIER-01 (ADV-37).** Below-growth `POST /monitoring/contracts`. **REAL:** 201 (routes only `get_current_user`). Delete the created monitor.

**17. WS1a-01 (ADV-42).** Non-admin `POST` empty body to `ml/generate-weak-labels`, `ml/retrain-weighted`, `ml/populate-review-queue`, `ml/multi-class/train`. **REAL:** 200/202/422 (not 403). Empty body ensures a missing gate = 422, not a real train run; **stop at first confirmation.**

**18. WS-FP-02 (ADV-83).** `POST /ml/label-vulnerability` for a vuln in a non-member org. **REAL:** 200 (`ml.py:217-225` no-ops when org_id set). One write only, or confirm STATIC.

**19. WS-DATA-01 (ADV-99).** Create a THROWAWAY contract+scan, note vuln count, `DELETE /contracts/{id}`, re-query. **REAL:** count→0 while the response claims "N preserved" (`ScanModel.vulnerabilities` delete-orphan cascade, `models.py:827`). **Throwaway contract ONLY — genuinely destructive; never the baseline or real data.**

## GROUP 3 — CLUSTER (kubectl/gcloud read-only)

**20. WS9-01 (ADV-38).** `gcloud compute security-policies describe apogee-production-waf-policy`. **REAL:** terminal Cloudflare `allow` at priority 100/101/102 evaluated before OWASP denies (1000-1006) + scan-abuse ban (900). Inspect order only — no live abuse test.

**21. WS4-01 (ADV-44).** `kubectl get deploy api-service -o jsonpath=...command/args` + `exec ps -o args= -p 1`. **REAL:** PID1 is `uvicorn ... --reload`, no command override. (api/data/notification.)

**22. WS3-01 (ADV-35).** `kubectl get networkpolicy -n tool-integration-prod -o yaml`. **REAL:** `app:scanner` egress to 169.254.169.254:80, 169.254.169.252:988, 0.0.0.0/0:443 on the main container. Read policy only — no exec, no metadata hit.

**23. WS3-02 (ADV-35).** `kubectl get job -l app=scanner -o yaml | grep -A2 INTERNAL_SERVICE_TOKEN`. **REAL:** scanner Jobs carry the same admin token `verify_internal_token` accepts. Observe env var name only — never POST with it.

**24. WS-TIER-03 (ADV-36).** `psql \d user_quotas | grep monthly_ai_(invariant|exploit)`. **REAL:** absent (unbounded LLM spend). Read-only; no live generation.

**25. WS-DATA-02 (ADV-100).** `psql \d user_quotas | grep check_*_valid`. **REAL:** `>=0` CHECK on max_projects/team/concurrent vs the -1 provisioning trigger. Corroborate: any growth/enterprise rows with -1 exist?

**26. WS-DATA-03 (ADV-101).** `psql -c "SELECT unnest(enum_range(NULL::scan_status))"`. **REAL:** no `cancelled` (500 path), or present-but-no-migration-adds-it (drift). Don't cancel a live scan to test the 500.

## GROUP 4 — STATIC-ONLY (no runtime surface)

**27. WS6-02+WS8-07 (ADV-39).** Live repro needs irreversible Sybil accounts — verify by inspection: `/referrals/apply` no `require_email_verified`, completes on apply not on payment (`referrals.py:81-123`); reward = `Coupon(percent_off=100)` ignoring plan_tier (`:399-412`); `\d referrals`/`\d referral_rewards` lack the unique constraints. **Do NOT create throwaway accounts.**

**28. WS-TEST-21 (ADV-112).** CI config + suite inspection only: no job boots the service (no ASGITransport), missing per-repo `test.yml`, and the pin-the-bug tests (WS-TEST-01/05/06/14/17/19). Pre-req for everything else.

**Also STATIC-dispositive if you want zero writes:** WS-FP-01/04/09 (#4), WS-FP-02 (#18, `ml.py:217-225`), WS-PERF-01 (#3, grep), WS-DATA-02/03 (#25/26, schema is ground truth).

## RUN ORDER (fastest confirm/refute of the 10-before-customer set)

- **Batch 0 — STATIC (while others run):** #28 CI, #4 FP greps, #27 referral, #3 PERF-01 grep.
- **Batch 1 — LOCAL (parallel):** #1 tar bomb, #2 gs:// render, #5 WS7-01, #6 WS6-01.
- **Batch 2 — CLUSTER (one session):** #20 WS9-01, #21 WS4-01, #22 WS3-01, #23 WS3-02, #24 WS-TIER-03, #25 WS-DATA-02, #26 WS-DATA-03. No scan needed.
- **Batch 3 — ONE prod scan** of `$BASELINE_CONTRACT_ID`: confirms #7 WS5-01 + feeds WS-XSVC-03 (#11) if the fixture emits an info finding.
- **Batch 4 — cheap API calls:** #8 GATE-01, #16 TIER-01, #17 WS1a-01, #18 FP-02.
- **Batch 5 — targeted/destructive-last:** #9/#10 AI-ADV, #11 XSVC-03, #12-14 WS11, #15 SCAN-04, #19 WS-DATA-01 (throwaway, dead last).

**Net:** the ten-before-customer set is confirmable with **2-3 prod scans total**, one cluster session, one local session, and a handful of API calls.
