# FIX-DESIGN — Phase-1 Launch Blockers NOT in WS-FIX2 (Clusters P1–P4)

**Source:** Fable audit WS-FIX3 (2026-07-06). Companion to `FIX-DESIGN-2026-07-06-aiml-defense-line.md` (WS-FIX2, Clusters A/B/C/D). Extends WS14's original Cluster-1 + Cluster-2 blueprint against the full 229-finding co-dependency picture. **DESIGN ONLY — no code changed. All file:line re-verified live this pass.** Deploy R720-gated; GitOps owner-approval per Rule 0.

**Live-verified anchors:** `store_scan_results` @ `scans.py:2717`; dead `is_first_scanner_result` @ `scans.py:3119-3120,:3159`; `create_scan:1624`, `create_batch_scan:1001`, `cancel_scan:3644`; `models.py` `UserQuotaModel:299`, `ScanModel:723`, `ScannerExecutionModel:850` + `uq_scanner_executions_scan_scanner:908`, `VulnerabilityModel:969`; KJM `_validate_artifact_manifest:286`, `startswith("gs://"):350`, `GCS_PAIRS_JSON=…:568`, token mint `:903-904`, `_create_artifact_inline_configmap:366`; tool-integration `verify_internal_token:134`, `/results:1035`, `upgrade_scanner:924`; `api-service/Dockerfile:138 = uvicorn --reload`; `archive_extractor.py` `MAX_TOTAL_SIZE:156`, zip caps `:363,:392`, tar `getmembers():452`, tar per-member-only `:486`; `deduplication_maintenance.py:1046-1047`; `tier_change_handler.py:153`; `monitoring.py` mutating routes on bare `get_current_user` `:46,:197,:254,:404,:439,:459`.

---

## Cluster P1 — Scan-lifecycle: `store_scan_results` / quota refactor (flagship, retires ~13)

**Findings:** WS5-01/02/03/04/05/06/14, WS6-06, WS8-04/05, WS-XSVC-04; co-land WS-DATA-02/03. **ADV-34** (WS5-01/02/03/04/06/07/11/13, WS6-06, WS8-04/05), **ADV-43** (WS5-05/14), **ADV-100/101** (DATA-02/03), **ADV-111** (XSVC-04).

**Design.** Governing decision: **RESERVE-AT-CREATION, not charge-at-callback** (idempotent charging still leaves WS6-06 concurrent-burst open). Migration `0130_scan_quota_charge_and_result_idempotency`: add `scans.quota_charged BOOL NOT NULL DEFAULT false` + `scanner_executions.results_ingested BOOL NOT NULL DEFAULT false`; backfill `results_ingested=true` for terminal execs. Additive → safe rolling deploy.

- **`store_scan_results` (scans.py:2717):** hold one `SELECT … FOR UPDATE` on the scans row for the whole handler (lock ordering: **scans-row before user_quotas-row**, matched by `cancel_scan` → no deadlock). Idempotent executions upsert (`pg_insert(...).on_conflict_do_update` on `uq_scanner_executions_scan_scanner:908`); read `results_ingested` under the lock. **Severity normalization** (P4/WS-XSVC-03) here before insert. **Persist-always** (WS5-02): insert vulns + counts regardless of whether this callback resolves the scan failed; flip `results_ingested=true`. **Completion barrier** (WS5-03/8-05): derive status from `scanner_executions` terminal set, NOT `scanners_used`, NOT first-callback; `TERMINAL_SCAN={completed,failed,cancelled}` guard blocks late-callback resurrection; write `completed_at`/`duration` and fire notification + dedup dispatch **once**, inside the transition block. Delete dead `is_first_scanner_result` (`:3119-3120,:3159-3174`). `store_fuzzing_results:3260` gets the same idempotency gate.
- **Reserve-at-creation (WS5-01/6-06/8-04):** in `create_scan:1624`, `UPDATE user_quotas SET monthly_scans_used = monthly_scans_used+1 WHERE user_id=:uid AND (monthly_scan_limit=-1 OR monthly_scans_used<monthly_scan_limit) RETURNING …` → None = 402; set `scan.quota_charged=true`. Batch reserves `+n`. Refund helper (barrier FAILED / all-dispatch-failed): conditional `quota_charged=false … RETURNING id` then clamp-decrement `GREATEST(0, used-1)` — never double-fires (mirror ai-scanner `quota_service.py:232`).
- **WS-XSVC-04 co-fix:** `check-results` (`scans.py:1554-1612`) answers the per-scanner witness from `scanner_executions.results_ingested`, not the pre-populated `scanners_used` array (`:1580,:1594`) — makes a silently-dead scanner Job detectable so the barrier can resolve.
- **WS5-05+WS5-14:** running-writer (`create_scan` dispatch success → conditional `status='running', started_at=now() WHERE status='queued'`); sweeper timeout `600→1800` (orchestration `core/config.py:84-86`, above the 900s `active_deadline_seconds`) + conditional `failed` write; **DELETE the requeue arm** (`scan_tasks_sync.py:33-43,56-63,124-146`), replace with direct `failed`+reason.

**Co-land booby-traps.** (1) **WS5-01+WS5-06** one PR — reservation without `FOR UPDATE` *creates* WS8-04 double-charge. (2) **WS5-05+WS5-14** one PR — WS5-05 is the first writer of `running`; the requeue arm fires only on stale `running`, so WS5-05 alone → `running→queued→failed` cycling (no Job recreated post-v0.13.1). (3) **P1 depends on WS-DATA-02** — reservation reads `-1=unlimited`; paid-tier rows can't provision against the live `>=0` CHECK. **02 first, same release.** (4) **P1 depends on WS-DATA-03** — barrier writes/compares `'cancelled'`; enum value missing on any migration-built DB. **03 first (own tx, `ADD VALUE IF NOT EXISTS`).** (5) **WS-XSVC-04 co-lands** — the barrier assumes per-scanner failure is detectable; XSVC-04 makes it so.

**Tests.** Requires ADV-112/WS-TEST-21 CI (ASGITransport in-process) first. Then: reserve-1/402-at-limit/per-tier `-1` provisioning; barrier 1-of-3 vs all-terminal; failed-arm still persists both scanners; cancel+late-success stays cancelled (needs DATA-03); replay → 0 dup vulns; **Postgres concurrency:** two simultaneous terminal callbacks → single transition/notification/settlement; migration `base→head` asserts enum has `cancelled`; no `running→queued→failed` cycle. One baseline TaskDocs multi-scanner scan (VERIFY Group A) = A1/A2/A3 end-to-end.

**Rollout.** (1) DATA-03 enum (own tx) → (2) DATA-02 CHECK relax `>=-1` → (3) P1 additive columns → (4) api-service deploy (reservation+barrier+idempotency+XSVC-04+running-writer) + orchestration deploy (sweeper+requeue-delete). Mixed-version hazard: new-pod reservation whose callback lands on an old pod won't refund → one-shot `quota_charged` reconciler (extend `stale_scan_recovery.py`), or `settings.quota_reserve_at_creation` flag. **Rollback:** revert app+orchestration; migrations are additive/widening — leave in place.

**Open decisions:** (1) reserve-at-creation UX (quota "used" moves at submit + refund on fail); (2) reconciler vs flag vs accept brief leak window; (3) verify prod enum not already hand-patched with `cancelled` before `ADD VALUE`.

---

## Cluster P2 — Scanner-sandbox hardening (breaks Chain A)

**Findings:** WS3-01/02/03 (+WS5-04 amplifier). **ADV-35.** Repos: tool-integration + gcp-infrastructure. Builds on WS14 Cluster-2.

**Design.**
- **§1 Per-scan capability token (WS3-02, closes WS5-04 boundary).** Today the shared admin `INTERNAL_SERVICE_TOKEN` (`kjm.py:903-904`) is in every untrusted-code scanner pod and is the *same* token `verify_internal_token` (`main.py:134`) guards `/scans/{id}/trigger` + `/scanners/{name}/upgrade:924` with → code-in-scanner-pod = control-plane. New secret `SCAN_CALLBACK_SIGNING_KEY` (GSM→ExternalSecret). At the mint site **keep the env-var NAME** (17 wrappers send `X-Internal-Service-Token` unchanged — no rebuild) but set VALUE = `HMAC(SCAN_CALLBACK_SIGNING_KEY, scan_id)`. Split `verify_internal_token` → `verify_admin_token` (shared, on `/trigger`,`/upgrade`,DLQ,metrics) + `verify_scan_callback_token(scan_id)` on `/results:1035` (accept `HMAC(scan_id)` OR shared for DLQ replay). Result: `HMAC(scan_id)` valid only for that scan's `/results` → other scans' `/results` 403 (WS5-04 boundary), admin routes 403 (priv-esc closed).
- **§2 Egress lockdown (WS3-01) — preferred: move the GCS fetch OUT of the untrusted pod.** The GCP overlay `networkpolicy-scanner-gke-metadata-server.yaml` adds egress to `169.254.169.254:80`, `169.254.169.252:988`, `0.0.0.0/0:443` on `podSelector app=scanner` (the main untrusted container inherits it). tool-integration already holds WI + materializes inline artifacts (`_create_artifact_inline_configmap:366`) → extend it to fetch `gs://` itself, base64 into the inline ConfigMap; stager does ConfigMap reconstruction only; then **DELETE the metadata-server netpol** → scanner reverts to base (DNS + `tool-integration:8005`). Removes metadata *reachability* categorically. Caveat: ~1 MB ConfigMap ceiling → larger artifacts need a dedicated staging Job (KSA not labeled `app:scanner`, RO-GCS GSA, per-scan RO PVC). **Interim (b):** drop `0.0.0.0/0:443`, keep metadata `/32`s only if required, scope `:443` to Google storage ranges (mirror `gcp-secret-drift-networkpolicy.yaml:22-31`).
- **§3 gs:// injection (WS3-03) — two layers.** Validator (`:350`): `_GS_URI_RE=^gs://[A-Za-z0-9._/-]+$`, non-match → drop. Stop shell interpolation (`:568`): `GCS_PAIRS_JSON={json.dumps(...)}` is a shell double-quoted assignment where `$()`/backticks evaluate (JSON escaping doesn't neutralize `$`) → pass as a `V1EnvVar` on the initContainer, delete the in-script assignment, read via `printf '%s' "$GCS_PAIRS_JSON" | python3 -c …` (no expansion).

**Co-land:** cross-repo paired deploy — tool-integration (token+fetch-move+validator) **and** gcp-infra netpol (delete/tighten) together; netpol delete only safe *after* the fetch moves out (option a). §1 interlocks with P1's WS5-04 (capability token = boundary half; idempotency = persistence half) — ship §1 even if P1 slips.

**Rollout — accept-both-tokens.** (1) deploy `/results` accepting BOTH capability + shared token; in-flight shared-token Jobs still pass. (2) mint change → new Jobs get capability tokens; old ones drain ≤900s. (3) netpol + validator deploy. (4) optional, after drain >15 min: reject shared token on `/results`. **Rollback:** revert to shared-token version (capability is a superset accepted in step 1 → no in-flight break); git-revert the netpol file to restore GCS egress.

**Tests (VERIFY B1-B3):** capability→`/upgrade` 403, `/trigger` 403, own-scan `/results` 200, different-scan `/results` 403; WS3-03 local (validator rejects `gs://b/$(touch)`, rendered script has no unescaped `$()`, run under `--network=none`); egress local `--network=none` (metadata + `storage.googleapis.com` FAIL, callback succeeds) + in-cluster netpol assertion.

**Open decisions:** ConfigMap 1 MB ceiling (option a vs dedicated staging Job); approve `SCAN_CALLBACK_SIGNING_KEY` provisioning (Rule 0); confirm no admin caller legitimately POSTs a scanner `/results` with the shared token before step-4.

---

## Cluster P3 — DoS substrate (Chain H) — land WS4-01 FIRST

**Findings:** WS4-01 (**ADV-44** enabler), WS-PERF-01 (**ADV-91**), WS-SEC-UP-01 (**ADV-121**), **WS-SEC-UP-03 (ADV-121 — confirmed covers UP-03)**. Repo: api-service (+data/notification Dockerfiles).

**Design.**
- **WS4-01 — gunicorn prod CMD (land first; converts whole-replica outage → one slow request).** `api-service/Dockerfile:138` = `uvicorn … --reload` (same data:100, notification:108); no k8s command override → the Dockerfile CMD is prod. Replace: `gunicorn src.main:app -k uvicorn.workers.UvicornWorker -w 2 -b 0.0.0.0:8000 --timeout 120 --graceful-timeout 30 --max-requests 1000 --max-requests-jitter 100`. Size `-w` to CPU limit. The `__main__` uvicorn.run blocks are not the prod path.
- **WS-PERF-01 — async the 5 sync-Anthropic sites:** `copilot_service.py:104,244`; `ml/invariant_generator.py:103,399`; `ml/exploit_generator.py:122,464`; `ml/repair_generator.py:52,124`; `ml/review_generator.py:102,184`. Mirror the correct `economic_ai_explainer.py:168,223` (AsyncAnthropic under `await`, explicit `timeout=120.0` — SDK default 10min pins a worker). Minimal alt: `await asyncio.to_thread(...)`.
- **WS-SEC-UP-01 — tar-bomb caps:** tar branch (`getmembers():452`, per-member-only `:486`) lacks the zip branch's ratio (`:363`) + `MAX_TOTAL_SIZE` (`:156,:392`). Iterate `TarFile.next()` with a running decompressed-byte budget (abort at 50 MB before each member); per-member ratio + `MAX_FILES` count (also closes sibling WS-SEC-UP-02 inode exhaustion); size-cap the outer gzip reader.
- **WS-SEC-UP-03 — offload extraction:** `upload.py:376` calls `extract_with_smart_dependencies` synchronously (CPU-bound, unwrapped) after `await file.read()` loads the whole archive (`:276`). Wrap in `await asyncio.to_thread(...)` with a wall-clock timeout.

**Co-land:** WS4-01 FIRST (de-fangs the chain); UP-01+UP-03 same upload path together; purely additive (no booby-trap).

**Tests:** no `--reload` in 3 Dockerfiles + PID1 is gunicorn (VERIFY B5); each generator uses AsyncAnthropic/to_thread + 120s timeout + `/health` responsive under a slow-Anthropic stub; `evil.tar.gz` (10 GB zero member <25 MB) aborts at MAX_TOTAL_SIZE; >MAX_FILES aborts on count; upload+`/health` concurrent probe prompt. All local.

**Rollout:** WS4-01 = Dockerfile CMD → image version per service (owner-approved build/push/apply, all overlays); deploy api-service first, verify `/health`+throughput, then data/notification. Rollback = prior `:tag`. PERF/UP fixes = api-service code version bump.

**Open decisions:** gunicorn `-w 2` doubles resident memory — start 2, watch OOMKills, tune; `--max-requests` cold-starts in-process caches (acceptable); `to_thread` adequate (tarfile/zlib release GIL) vs process pool only if profiling shows contention.

---

## Cluster P4 — Cost-control + false-clean + money (independent, parallelizable)

- **WS-TIER-03 (ADV-36) — AI quotas dead:** `invariant_service.py:112,186-191`/`exploit_service.py` read `monthly_ai_invariant/exploit_generations_used` — columns absent from `UserQuotaModel:299-364`; `getattr(...,0)` + `hasattr`-guarded increment = silent no-op → unbounded Claude spend. Migration adds the used/limit/daily/reset columns; wire atomic reserve (`UPDATE…RETURNING`, mirror ai-scanner); enforce at endpoint; add to `quota_reset.py`. Sequence after P1's migration chain. Test: over-limit → 402; VERIFY B7 schema grep.
- **WS-TIER-01 (ADV-37) — monitoring UI-only gate:** all mutating `/monitoring` routes on bare `get_current_user` (`:46,:197,:254,:404,:439,:459`); `continuous_monitoring_enabled` never read server-side. Add router-level `dependencies=[Depends(require_tier("growth"))]` (keep read routes' existing gate — confirm whether reads also require growth). Test: below-growth POST → 403 (VERIFY C1).
- **WS9-01 (ADV-38) — Cloud Armor order:** `load-balancer/main.tf` Cloudflare-allow @100/101/102 (`:103-171`) is terminal `allow` before OWASP denies @1000-1006 + scan-abuse ban @900 (`:251-275`) + rate-bans @2000-2002; `cloudflare_only=true` → all traffic stops at the allow → WAF+ban dead. Renumber: denies→100-199, rate-bans→200-299, CF allow→1000, default-deny→MAX. Terraform-only. Test: `gcloud … describe` shows denies below the allow (VERIFY B4, no live abuse test). **Phase-0 backstop.**
- **WS-XSVC-03 (ADV-108) — severity normalization:** `vulnerability_severity` enum = critical/high/medium/low only (`models.py:988`); `schemas/scans.py:104` bare `str`; insert throws (`:3081`), rollback (`:3245-3251`) discards the scanner's whole batch (incl criticals) → hang. Normalize `{info,informational,note,warning}→low` inside P1's `store_scan_results` before insert (runs once under the lock) + belt-and-suspenders Pydantic validator on `VulnerabilityResult.severity`. Rides inside P1. Test: parametrized over every severity; 1 info + 5 critical → all 6 persist.
- **WS11-01/02/03 + WS-SCAN-04 (ADV-46/47/48/77) — false-clean quartet:** WS11-01 `run-vyper.sh:115,117,330`/`run-moccasin.sh:127,143` scan only `head -1 MAIN_FILE` → loop all `.vy`; WS11-02 moccasin (`:155-291`) only reports mox compile/test fails, no static detector → back with slither-on-Vyper or remove/relabel; WS11-03 `run-slither.sh:364`/`run-vyper.sh:360`/`run-aderyn.sh:333` hardcode clean on no-JSON-nonempty-stdout → grep compile-error → `status:failed` (mirror the Foundry gate `run-slither.sh:255-270`); WS-SCAN-04 `deduplication_maintenance.py:1046-1047` picks canonical by scanner-priority/age not severity + user list filters `is_primary==True` → sort key `(-severity_rank, scanner_priority)` or surface group-max severity. Rewrite pin-the-bug WS-TEST-16/17/18. Scanner changes = per-image bumps + `_note`; dedup = api-service bump. WS-SCAN-04 dispatch runs after P1's barrier.
- **Money:** WS6-02+WS8-07 (ADV-39) referral Sybil — `/referrals/apply:208-286` no email-verify/payment gate, mints `percent_off=100` coupon on current sub ignoring `plan_tier` (`:399-412`), no unique on `referred_by_user_id` → gate on `require_email_verified` + count `completed` only after verified+first-paid-invoice + bind coupon to reward tier + **unique constraints** on `referrals.referred_user_id` and `referral_rewards(referrer_user_id, qualifying_referral_count)` + `FOR UPDATE` on current_user. WS7-01 (ADV-41) downgrade — `tier_change_handler.py:153` hardcoded 8-col UPDATE drops export/AI-limit columns → apply all fields via `setattr` or call `sync_user_quotas_to_tier` directly (**depends on WS-DATA-02**, writes `-1`). WS6-01 (ADV-40) credits — `create_scan` over-quota branch (`:1654-1704`) never consumes debited credits → **wire the atomic debit into the 402 branch (tie to scan_id, closes WS6-05) OR disable the purchase path for launch** (owner: are credits sold at launch?).

**P4 co-dependencies:** WS-DATA-02 is a shared precondition for P1 AND WS7-01; WS-XSVC-03 rides inside P1; WS-SCAN-04 dispatch after P1 barrier; rest independent.

---

## PHASE-1 BUILD ORDER (P1–P4 integrated with WS-FIX2's D→A+B→C)

**Phase 0:** WS-TEST-21/ADV-112 CI → file finding→ADV map + **WS-SEC-UP-03 (ADV-121 — confirmed covers UP-03, done)** → WS9-01 Terraform reorder.

**Phase 1 (one sequence, co-lands honored):**
1. **WS-DATA-02 + WS-DATA-03** (shared precondition migrations) — precede P1 and WS7-01.
2. **Cluster D** (WS-FIX2, ADV-99) — co-land D1+D2+D3+DATA-05; protects the corpus A/B need.
3. **Cluster P1** — WS5-01+WS5-06 (one PR), WS5-05+WS5-14 (one PR), WS-XSVC-04, WS-XSVC-03 folded in. Retires ~13.
4. **Cluster A+B** (WS-FIX2, ADV-82/83/84) — FP poisoning+gate+floor; ride WS-FP-06/08, WS1a-01, WS-FP-02.
5. **Cluster P2** — accept-both-tokens rollout, cross-repo paired.
6. **Cluster C** (WS-FIX2, ADV-87/88/89) + WS-GATE-01 (ADV-86) — nonce-fence + attestation.
7. **Cluster P3** — WS4-01 gunicorn FIRST, then PERF-01 + UP-01/03.
8. **Cluster P4** (parallelizable) — TIER-03, TIER-01, WS11+SCAN-04, money (WS6-02, WS7-01 after DATA-02, WS6-01 wire/disable).

Enterprise-priv-esc hard-gated behind "no enterprise self-serve onboarding"; x402 disabled; WS4-02 when real cards taken; WS-DATA-11 GDPR if EU.

## OPEN DECISIONS FOR OWNER (consolidated)
1. P1 reserve-at-creation UX semantics. 2. P1 mixed-version: reconciler / flag / accept-leak. 3. Verify prod `scan_status` enum not pre-patched with `cancelled`. 4. P2 artifact-fetch: ConfigMap ceiling (option a) vs dedicated staging Job; approve `SCAN_CALLBACK_SIGNING_KEY`. 5. P3 gunicorn worker count vs pod memory. 6. WS11-02 Moccasin: real detector / remove / relabel (+ gate modern-DeFi marketing per WS-SCAN-01/06). 7. WS6-01 credits sold at launch? 8. WS6-02 referral completion = "email-verified AND first paid invoice"?
