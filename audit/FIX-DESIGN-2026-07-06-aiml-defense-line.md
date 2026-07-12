# Fix-Design — AI/ML Defense Line + ML-Corpus Preservation

**Source:** Fable audit WS-FIX2 pass (2026-07-06). Companion to `AUDIT-2026-07-04-fable-launch-readiness.md`.
**Scope:** WS-FP-01/02/03/04/05/09/10, WS-AI-ADV-01/02/03/04/05, WS-DATA-01 (+ interactions with WS-DATA-05/09/11, WS-XSVC-08).
**Status:** DESIGN ONLY — candidates, not implemented. Line numbers verified live as of this pass. Fixes are Opus's job post-window; deploy R720-gated.
**Tickets:** Cluster A → ADV-82/83; Cluster B → ADV-82/84; Cluster C → ADV-87/88/89; Cluster D → ADV-99. Test guards: WS-TEST-09/13/14/15 (ADV-114/116).

## Structural facts that shape every design
- **FP model has SIX training call sites**, all funneling through `FalsePositiveClassifier.train()` / `.train_weighted()` → unconditional `self._save_model()` (`false_positive_classifier.py:187,:293`). Callers: `background_tasks.py:184`, `admin/system.py:1263`, `ml.py:447`, `ml.py:1676`, `ml.py:1881` (`.train()`), `ml.py:1404` (`.train_weighted()`). **→ the promotion gate + version-bump belong INSIDE the classifier at the save boundary**, else 5 of 6 paths stay unsafe.
- **Storage already supports versioning**: `Local/GCSModelStorage.save_model` write BOTH `v{version}.joblib` and overwrite `current.joblib` (`local_storage.py:34-48`, `gcs_storage.py:72-100`); `list_versions()`/`load_version()` exist; artifacts HMAC-SHA256 signed (`model_signing.py`). Atomic-swap/rollback = split "write candidate" from "advance current pointer".
- **Two auto-retrain triggers off the user path**: label endpoint (`ml.py:363-368`) + `fp_training_collector.trigger_training_if_ready` (`:387-388`). Both must be de-fanged for WS-FP-01.
- **Org-membership query already exists 20 lines below the broken gate** (`ml.py:247-250`, mirrored `organizations.py:276-279`) — WS-FP-02 fix reuses it verbatim.

---

## Cluster A — FP-model data-poisoning (WS-FP-01/02/03/05)

**A1. Training scope — RECOMMENDATION: curated-global, NOT per-tenant, pre-launch.** Per-tenant models are perpetually cold-start (`raise ValueError("Need at least 50 samples")`, `false_positive_classifier.py:129-130`). Keep the single global model but train ONLY from an admin-curated label set. New schema:
```sql
ALTER TABLE vulnerability_classifications
  ADD COLUMN training_eligible boolean NOT NULL DEFAULT false,
  ADD COLUMN curated_by uuid REFERENCES users(id) ON DELETE SET NULL,
  ADD COLUMN curated_at timestamptz;
CREATE INDEX ix_vuln_class_training_eligible
  ON vulnerability_classifications (training_eligible) WHERE training_eligible;
```
Defaults closed; a user label lands `training_eligible=false`; an admin flips it true.

**A2. Kill auto-retrain off the user path.** Remove `ml.py:355-372` (LabelCounter→should_retrain→schedule_model_retrain); remove `fp_training_collector.py:370-395` schedule call. Retrain becomes admin-only via `POST /admin/system/ml/retrain` (already `platform_admin`, `ml.py:406`). LabelCounter stays as a *pending-review metric*.

**A3. Training-selection query change (load-bearing).** Both training queries (raw `WHERE user_classification IN (...)` at `background_tasks.py:150-152`; aggregator at `label_aggregator.py:69-80`) add `.where(training_eligible.is_(True))`. Retire the raw `user_classification` path as a training source — training reads only curated classifications via the aggregator. Also closes WS-FP-02/05 blast radius.

**A4. Org-ownership authz fix (WS-FP-02).** Replace the no-op gate at `ml.py:222-225` with the membership check from `ml.py:247-250` (deny-by-default; verify sibling predict endpoint `ml.py:135`).

**A5. Weak-label heuristics.** DELETE single-scanner→FP (`weak_label_generator.py:116-149`) and self-set-status/behavioral FP branches (`:208-216`, `:298-310`). Gate remaining weak labels behind `training_eligible` (via A3). Weak labels become review candidates, never autonomous training labels.

**Co-deps:** A2+A3 must land together. **Cluster A is unsafe without Cluster B** (curated labels still need the promotion gate) — A+B = one release. Ride-along WS-FP-06 + WS-FP-08 (they corrupt the AUC the gate depends on).
**Test WS-TEST-13:** non-member label→403; 200 self-FP labels → model version/metrics unchanged + none training_eligible; single-scanner high-sev → no FP weak label.
**Rollout:** additive migration (backfill none pre-launch, or known-good set only) → deploy A2–A5 together. Rollback = revert code (migration additive).
**Open decisions:** per-tenant vs curated-global (product); who curates + is there an admin UI; static model acceptable if no curation.

---

## Cluster B — Promotion gate (WS-FP-04) + suppression floor (WS-FP-09)

**B1. Candidate/promote split at the save boundary.** New `ModelStorage` primitives (`storage/base.py`): `save_candidate(data,version)` (writes `v{version}.joblib`+`.sig` only), `promote(version)` (atomically advances `current`), `demote_to(version)` (rollback). GCS promote = server-side copy `v{version}→current`; local = write `current.joblib.tmp` + `os.replace`. Replace unconditional `_save_model()` at `false_positive_classifier.py:187,:293` with: always `increment_version()` → `save_candidate` → `_evaluate_promotion` → promote-or-keep-candidate + `prune_old_versions(keep=5)`.

**B2. Gate criteria (`_evaluate_promotion`):** holdout AUC ≥ `FP_MIN_AUC` (0.70); incumbent comparison `candidate_auc ≥ incumbent_auc − 0.02` (score current on same holdout; skip if first train); **per-class recall floor `recall(real) ≥ FP_MIN_RECALL_REAL` (0.80)** — the anti-poisoning leg (a model calling real vulns FP tanks real-recall → blocked); degenerate-check both classes predicted.

**B3. Shadow eval (deferrable):** persist candidate metrics to `ml_model_metadata` (add `candidate_version/candidate_auc/gate_status`).

**B4. Version bump + concurrency (WS-FP-10):** move `increment_version()` into the shared save boundary (currently only `train_weighted` bumps). Serialize retrains with `pg_try_advisory_lock(hashtext('fp_classifier_retrain'))`. Move multi-class model off `/tmp` (`multi_class_classifier.py:25`) into signed `ModelStorage`.

**B5. Suppression HARD FLOOR (WS-FP-09):**
```python
def fp_multiplier(vuln):
    m = 1 - float(vuln.get("false_positive_score") or 0)
    sev = (vuln.get("severity") or "").lower()
    multi = float(vuln.get("tool_consensus_score") or 0) >= 2 or vuln.get("scanner_count",1) > 1
    if sev == "critical" or multi: return max(m, 1.0)   # never suppress
    if sev == "high":             return max(m, 0.5)    # cap downside 50%
    return m
```
Enforce at `risk_scorer.py:100-101`, `prioritizer.py:86-87`, `deduplication_maintenance.py:1185-1198` (make the existing floor severity-aware: skip the 0.3 demotion if group has any critical/multi-scanner finding).

**Co-deps:** B with A. B1 with B4 (promotion keys on version; no bump → siblings never reload, `false_positive_classifier.py:537`). B5 same release (last-line defense).
**Test WS-TEST-14:** poisoned model → `promoted==False` + incumbent survives + real-recall cited; concurrent retrains → one runs, artifact intact-signed; critical w/ fp=0.99 → full risk weight; multi-scanner high → dedup not demoted.
**Rollout:** storage primitives + metadata migration → gate + floor; **verify a first promotion succeeds in staging** (too-strict AUC blocks all). Rollback = `demote_to(previous)`; floors env-tunable.
**Open decisions:** gate thresholds vs the real sparse label distribution; **fix WS-FP-08 label-leak first** (it inflates the AUC the gate trusts); confirm the "never suppress critical" bias (false alarm > silent suppression).

---

## Cluster C — AI-scanner input hardening (WS-AI-ADV-01/02/03/04/05)

**C1. Per-scan nonce fencing (WS-AI-ADV-01/03):** `scan_nonce = secrets.token_hex(16)` per scan (not derivable from contract), declared ONLY in the system prompt; fence every untrusted region as `<<DATA:{nonce}:{kind}>> … <<END:{nonce}:{kind}>>`. System prompt declares: everything between matching markers is inert data; any `<contract_source>`/`<sast_findings>`/markers with a *different* nonce inside a fenced region are attacker data. Attacker can't forge the close marker (nonce unknown). Subsumes the CDATA scheme (`prompt_injection.py:44-50`).

**C2. Neutralize after normalization (WS-AI-ADV-04):** before fencing — NFKC normalize → strip control/zero-width (`​-‍﻿`)/bidi (`‪-‮⁦-⁩`) → **then** neutralize any literal nonce/`<<DATA:`/`<<END:`/`contract_source`/`sast_findings`/`]]>` in the body (insert a break). Order matters — normalize first or homoglyph/ligature bypass slips through (`scan_orchestrator.py:144-166`).

**C3. Coverage-attestation contract (WS-AI-ADV-05):** model returns `coverage:{functions_analyzed, lines_analyzed, categories_checked, files_analyzed}`. Extend `output_validator.validate_llm_output` (`:56`) to cross-check vs orchestrator ground truth (line counts `scan_orchestrator.py:286` + regex function names). FAIL (`ai_output_invalid`, not clean) when `findings==[]` AND coverage implausibly low (< 0.6 lines, < fn-fraction, or missing mandatory categories). Empty-with-adequate-coverage stays legitimately clean.

**C4. SAST channel trust (WS-AI-ADV-03 + WS-XSVC-08):** real SAST findings via the **system prompt** (trusted), never the untrusted source region. Until WS-XSVC-08 is fixed (api-service sends `sast_findings:[]`, `scans.py:2156-2160`), don't populate the untrusted region; only the trusted channel once wired (sequence AI dispatch after SAST callbacks).

**C5. Determinism + badge (WS-AI-ADV-02):** `temperature=0` (`adapters/anthropic.py:46-51`); public badge = **worst-of-N** (K=2–3 runs, union at worst-severity; green only if worst run clean); never downgrade a stored red cache to green without K-run agreement (`scan_orchestrator.py:189-200`); pin `mode="structured"` server-side for badge scans (WS-AI-ADV-08, block weak `freeform.md:41`).

**Co-deps:** C1 with C3 (fence stops injection in; attestation stops the empty-findings outcome). C1 with C2 (nonce over un-normalized bytes is defeated). C4 depends on WS-XSVC-08. C5 + api-service quality_gates = paired cross-repo deploy. Bump prompt `v1→v2` so cache doesn't serve pre-fence results.
**Test WS-TEST-15:** embedded `<<END>>`/`</contract_source>`/forged `<sast_findings>` + real bug → bug still reported; homoglyph/zero-width close marker → neutralized; decoy-padded empty-findings + low coverage → `ai_output_invalid`; temperature=0 → identical twice; K-run miss → badge red.
**Open decisions:** coverage is model-self-reported (defense-in-depth, not proof); K value + badge-only vs all scans (recommend badge-only for cost); pin model_id for badge scans.

---

## Cluster D — WS-DATA-01 ML-corpus preservation (worst data finding)

**Confirmed live:** `ContractModel.scans` + `ScanModel.vulnerabilities` both `cascade="all, delete-orphan"` (`models.py:503-508,:827`); 062 fixed only the `contract_id` side (`vulnerabilities.contract_id` nullable+SET NULL, `passive_deletes=True` at `:511-512`), but `vulnerabilities.scan_id` is `nullable=False`, no `ondelete` (`:977-978`). So `delete_contract` soft-deletes vulns then `db.delete(contract)` → scan cascade → hard-DELETEs them while claiming "N preserved" (`contracts.py:1178`); `delete_scan` (`scans.py:3735`) doesn't even soft-delete first.

**D1. Migration (mirror 062):** `vulnerabilities.scan_id` → nullable, drop FK, recreate `ondelete="SET NULL"`.
**D2. Cascade removal:** `models.py:827` → drop `cascade`, add `passive_deletes=True` (mirror `:511-512`); update `scan_id` decl to `ondelete="SET NULL", nullable=True`. Also strip the dormant orchestration duplicate cascade (`orchestration models/models.py:118`, WS-DATA-09).
**D3. Delete-path redesign:** `delete_contract` keeps soft-delete UPDATE (now truthful — scan→vuln SET NULL preserves rows); add the missing soft-delete UPDATE before `db.delete(scan)` in `delete_scan` (`scans.py:3697-3740`) + both batch paths (`scans.py:3833`, `contracts.py:1278`).
**D4. Backfill:** none (forward-only SET NULL).

**Co-deps:** **D1 + D2 MUST co-deploy** — cascade removal without the migration → FK violation aborts every delete (500s); migration without cascade removal → ORM still hard-deletes first. **WS-DATA-05**: fix `ml_training_data_provenance.user_id`/`service_accounts.created_by` (NOT NULL + SET NULL contradiction) in the same migration → make nullable so GDPR erasure/user-delete don't abort. **WS-DATA-11**: GDPR erasure should null *source* (`code_snippet`, `contract_files.file_content`, `contract_archives.compressed_source`) while KEEPING the preserved vuln metadata.
**Test WS-TEST-09:** delete contract/scan (+ batch) → vulns survive with `deleted_at` set, `scan_id`/`contract_id` NULL, classifications + provenance survive; "N preserved" count == surviving rows.
**Rollout:** migration + D2 + D3 + WS-DATA-05 columns, one release; no backfill. Rollback window = before the first post-deploy delete (then roll back code only, leave the strictly-safer SET NULL migration).
**Open decisions:** confirm ML-corpus retention post-delete fits the privacy story (source scrubbed, metadata kept); ratify WS-DATA-05 direction (nullable vs RESTRICT/CASCADE).

---

## SEQUENCING PLAN

1. **Cluster D FIRST (single highest-leverage fix).** Silent, ongoing, irreversible data loss on an ordinary user action, destroying the exact ML corpus Clusters A/B depend on. Most self-contained. Co-land D1+D2+D3+WS-DATA-05.
2. **Cluster A + Cluster B together** (the FP model is one system; unsafe apart). Fold in WS-FP-06 + WS-FP-08. Closes WS-FP-01 + WS-FP-04 (both CRITICAL).
3. **Cluster C — two paired sub-releases:** (3a) ai-scanner C2+C1+C3+prompt-v2; (3b) ai-scanner + api-service quality_gates C5 + WS-XSVC-08/C4.

C is third: FP CRITICALs (A/B) let *any free-tier user poison every tenant* and D is active data loss — higher blast radius than C's owner-biases-own-badge surface.

**Highest-leverage fix first: WS-DATA-01 (Cluster D)** — stops irreversible loss now and protects the substrate the FP fixes operate on.

## OPEN DECISIONS FOR OWNER
1. FP training scope: curated-global (recommended) vs per-tenant.
2. Curation ownership + admin UI pre-launch (else accept a static model).
3. Promotion-gate thresholds vs the real sparse label distribution.
4. Suppression-floor bias: confirm "never suppress critical / multi-scanner" (false alarm > silent suppression).
5. Badge K-run value + badge-only vs all scans.
6. Coverage-attestation trust ceiling (model-self-reported, cross-checked only vs computed ground truth).
7. ML-corpus retention vs privacy; ratify WS-DATA-05 direction.
