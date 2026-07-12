# Launch Remediation Plan v2 — Threat Model + MUST-FIX + Roadmap

**Source:** Fable audit WS-SYNTH2 capstone (2026-07-06). Supersedes the WS12/13/14 synthesis (built at 122 findings). Input: the full 229-finding tracker `AUDIT-2026-07-04-fable-launch-readiness.md` + `FIX-DESIGN-2026-07-06-aiml-defense-line.md`.
**Status:** Analysis/synthesis — candidates, nothing fixed. Deploy R720-gated.

> **Ticket note:** the pre-FP findings (WS1–16, WS-TIER, WS-SCAN, WS3/5/6/7/9) ARE filed in Linear as **ADV-34–81**; the synthesis marks them `[ADV-TBD]` only because the tracker *doc* doesn't cross-reference ADV numbers for them. A finding-ID→ADV map is the first Phase-0 clerical task. The AI/ML + data clusters have concrete numbers: FP poisoning **ADV-82/83**, promotion-gate+floor **ADV-82/84**, AI-scanner **ADV-87/88/89**, WS-DATA-01 **ADV-99**, WS-DATA-02/03 **ADV-100/101**, WS-XSVC **ADV-108–111**, WS-PERF **ADV-91–98**, test guards **ADV-112–118**, security **ADV-119–123**.

## ONE-LINE LAUNCH VERDICT
**Not launchable as-is** — two CRITICAL self-serve kill chains (Chain B free-scans/LLM-cost, Chain A scanner-escape), a fake-clean-at-scale chain that collapses the product's core trust promise, and silent irreversible ML-corpus loss on an ordinary delete all hold on static analysis. The **irreducible minimum** is Phase 0 (CI + WS9-01) + Phase 1 (the WS-DATA-01→Cluster-1→FP-A+B→sandbox→AI-scanner sequence, the cost trio, the WS4-01/WS-XSVC-03/WS11 false-clean-and-DoS substrate, the money trio), with the **enterprise-priv-esc set hard-gated behind "no enterprise onboarding"** and **x402 left disabled** — after which a free-tier-user-facing MVP with a small manual customer set is defensible.

---

## THE 10 THINGS TO FIX BEFORE ANY CUSTOMER (ranked, choke-point-aware)
1. **CI that actually runs behavioral tests (WS-TEST-21, ADV-112)** — nothing else is safe to ship without it; rewrite the tests that currently pin the bug as correct (WS-TEST-01/05/06/14/17/19).
2. **WS9-01** — one Terraform reorder re-arms the entire WAF + the 20/min scan-abuse ban. Cheapest, highest-leverage, zero code risk.
3. **WS-DATA-01 (ADV-99)** + co-land (D1+D2+D3+WS-DATA-05, WS-DATA-03 enum) — stop silent irreversible ML-corpus destruction; protects the substrate for #5.
4. **Cluster-1 `store_scan_results` refactor** (WS5-01 with WS5-06; WS5-05 with WS5-14) — retires 13 findings incl. the sole standalone CRITICAL, the data-loss set, the quota ceiling.
5. **FP A+B defense-line (ADV-82/83/84)** + WS1a-01 + WS-FP-02 — one release; kills poisoning, fake-clean-at-scale, missing severity floor.
6. **Scanner-sandbox Cluster-2** (WS3-02 with WS3-01, +WS3-03) — the choke point that breaks Chain A (both arms).
7. **AI-scanner Cluster C (ADV-87/88/89)** + **WS-GATE-01 (ADV-86)** — coverage-attestation + nonce-fence break the fake-green-badge chain; GATE-01 closes unauth cross-tenant disclosure.
8. **Cost trio: WS-TIER-03 + WS-TIER-01 + WS5-01** — the three heads of Chain B (unbounded LLM, free monitoring, free scans).
9. **WS4-01 gunicorn substrate + WS-PERF-01 (ADV-91) / WS-SEC-UP-01 (ADV-121)** — de-fang the single-request whole-replica DoS (Chain H).
10. **False-clean: WS-XSVC-03 (ADV-108) + WS11-01/02/03 + WS-SCAN-04** (and gate the modern-DeFi marketing per WS-SCAN-01/06) — a product that silently reports "clean" on unscanned contracts voids its core promise.

*(Money — WS6-01/WS6-02/WS7-01 — and the enterprise-priv-esc set are non-negotiable but gate on the named event: selling credits, taking real cards, onboarding the first enterprise org.)*

---

## 1. MUST-FIX SET

### TIER 0 — CRITICAL, unconditional blockers
- **WS5-01 (+co-land WS5-06)** — quota never increments (dead `is_first_scanner_result`); every tier unlimited scans. Sole standalone CRITICAL.
- **WS-FP-01 (ADV-82/83)** — global FP model + un-gated auto-retrain; any free user poisons the platform-wide model.
- **WS-FP-04 (+WS-FP-09 floor) (ADV-82/84)** — no promotion gate; poisoned model auto-promotes, no rollback, no severity floor.

### TIER 1 — HIGH blockers
- **Scan-lifecycle (Cluster-1 refactor retires all):** WS5-02 (failed callback drops all findings), WS5-03 (no completion barrier), WS5-04 (no idempotency → double-insert), **WS5-05+WS5-14 co-land** (stale-sweeper vs deadlines + requeue-arm), **WS5-06** (row lock, co-land WS5-01), WS6-06/WS8-04/WS8-05 (burst/double-charge/resurrection).
- **Cost/money:** WS-TIER-03 (AI quotas dead → unbounded Claude spend), WS-TIER-01 (monitoring UI-only gate), WS9-01 (Cloud Armor allow short-circuits WAF+ban), WS6-01 (credits never authorize a scan — blocker only if selling credits), WS6-02+WS8-07 (Sybil free enterprise months), WS7-01 (downgrade doesn't revoke entitlements).
- **Sandbox (Chain A):** WS3-01 (metadata+internet egress → WI-token theft), WS3-02 (shared internal token → priv-esc+forgery), WS3-03 (gs:// command injection).
- **Product-trust/false-clean:** WS-XSVC-03 (ADV-108, info-severity 500s callback → dropped criticals), WS11-01 (only first .vy scanned), WS11-02 (Moccasin no detection), WS11-03 (compile-fail=clean), WS-SCAN-04 (dedup hides HIGH behind LOW), WS-SCAN-01/06 (modern-DeFi zero deterministic coverage but marketed core).
- **Fake-green-badge:** WS-AI-ADV-01/03/04 (ADV-87, escapable fence), WS-AI-ADV-02 (ADV-88, re-roll+sticky cache), WS-GATE-01 (ADV-86, unauth build-status disclosure).
- **ML corpus/data:** WS-DATA-01 (ADV-99, delete destroys corpus), WS-DATA-02 (ADV-100, CHECK vs -1 sentinel breaks paid provisioning), WS-DATA-03 (ADV-101, 'cancelled' enum missing).
- **Auth-boundary:** WS1a-01 (4 ML train endpoints missing admin gate), WS-FP-02 (ADV-83, cross-tenant labeling).
- **Free-tier DoS:** WS-SEC-UP-01 (ADV-121, tar bomb), WS-PERF-01 (ADV-91, sync LLM on event loop), WS-SEC-UP-03 (sync extraction), **WS4-01** (single-worker dev server — the enabler).
- **GDPR:** WS-DATA-11 (ADV-103, erasure leaves PII in 6 tables) — blocker if EU.

### TIER 2 — CONDITIONAL (promote before the named event)
- **Enterprise org takeover — WS2-01, WS1a-ext-01/02, WS8-01 (+05/06):** HARD GATE before the first enterprise customer. OK at launch only if no enterprise self-serve signup (don't "fix" WS2-02's broken Roles page into a live escalation path).
- **WS4-02** — Stripe test key in prod; promote when real cards are taken.
- **admin-portal WS15-01/02** — before support uses impersonation on real customers.
- **dev-tools WS16-01/04/06** — before publishing CLI/IDE plugins.
- **WS10-02 torch.load RCE + WS10-01/03/04 CVEs + WS10-06 no lockfile** — blocker if the CVE path is reachable.

### FAST-FOLLOW (week 1)
WS-XSVC-01/02 (ADV-109, scheduled maintenance dead), WS-SEC-FE-02 (ADV-119, cache leak), WS-DATA-06 (ADV-102, credit floor), WS-PERF-02/03/04/16 (ADV-92/93/95), WS-FP-06/07/08/10 (**06/08/10 ride with the Cluster-B gate**), WS9-04/05, WS-TIER-02/04/05/06/07/08+WS2-03, WS-XSVC-04 (ADV-111, co-land WS5 quota), WS-DATA-04/05.

### POST-LAUNCH
Cluster-4 TOCTOU (WS8-02/03/08/09/12), WS9 hygiene, WS-SEC-CRY-01/02/03 (ADV-123), WS-SEC-SSRF-01/02/04 (ADV-122), WS-DATA-07/08/09/10/12/13/14 (ADV-105/106/107), WS11-05..08, WS-AI-ADV-06..10 (ADV-89/90).

### Reframed/refuted during filing — don't spend blocker effort
- **WS-PERF-05** half-refuted (single-pass serialization; only the unpaginated-breakdown half is real) → fast-follow.
- **WS-PERF-18/19** likely dead code (orchestration lacks the internal token per WS-XSVC-02) → verify-then-drop.
- **WS-DATA-07** partly already-enforced (`uq_pattern_tool_scanner_detector` exists) → only the partial-unique backstop is the gap.
- **WS1b-01/02** cleared post-WS2 (server tier-authoritative).
- **WS-XSVC-05** dead client guard; server BSO-BUG-170 covers it → log-noise only.
- **WS6-03/04/05, WS8-10** latent x402 — keep unwired; do NOT wire crypto payments at launch.

---

## 2. EXPLOIT CHAINS

**CHAIN A — Sandbox escape → control-plane priv-esc + cloud-cred theft.** `WS3-01→WS3-02→(WS5-04)→(WS3-03)→WS9-*`. Free user uploads malicious fuzzer contract → arbitrary code in scanner pod → reads `$INTERNAL_SERVICE_TOKEN` → forge any scan's results / spawn Jobs / poison scanner-versions ConfigMap; parallel arm → metadata server → WI token → exfil. **Choke:** WS3-02 breaks the control-plane arm; WS3-01 the cloud-cred arm — both needed (one Cluster-2 PR).

**CHAIN B — Free unlimited scans → compute+LLM runaway.** Three independent heads: compute `WS5-01+WS9-01+WS-TIER-05+WS4-04`; LLM `WS-TIER-03`; monitoring `WS-TIER-01`. **No single fix closes it** — all three heads are in the MUST set; WS9-01 is the cheapest backstop.

**CHAIN G — Fake-clean at scale / brand-laundering. (highest new-severity)** `(WS-AI-ADV-01‖02)→WS-AI-ADV-05 empty=clean→WS-GATE green badge→third parties trust`, amplified by `WS-FP-01→WS-FP-09` (poison the platform-wide model, no severity floor). **Choke:** WS-AI-ADV-05 coverage-attestation breaks the self-scan arm; WS-FP-09 floor breaks the platform-wide arm.

**CHAIN H — Trivial full-API DoS.** `(WS-SEC-UP-01‖WS-PERF-01‖WS-SEC-UP-03‖WS-PERF-10)→WS4-01 single-worker→one request freezes a replica incl /health→k8s kills the pod`. **Choke:** WS4-01 substrate de-fangs all four.

**CHAIN I — Silent findings loss.** `WS-XSVC-03 (info 500s callback)→WS5-02→WS5-03/11→scan shows clean` with real criticals never persisted. **Choke:** WS-XSVC-03 severity normalization at ingest.

**CHAIN J — ML defense-line collapse.** `WS-DATA-01 (delete destroys corpus) ‖ WS-FP-01+04+03/05 (poison+auto-promote)`. The only modern-DeFi coverage is both destroyable and poisonable by a free user. **Choke:** WS-DATA-01 first (protects the corpus), then FP A+B.

**CHAIN K — Cross-tenant exposure.** `WS-GATE-01 (unauth build-status)→WS-FP-02 (cross-tenant label)→WS-SEC-FE-02 (cache serves prior org)`. **Choke:** WS-GATE-01 (highest-severity leg — unauth, full detail).

**Retained from WS12:** Chain C (tier bypass), D (org→owner takeover, enterprise-gated), E (referral/credit fraud), F (ESO exfil, post-launch).

---

## 3. ROOT-CAUSE CLUSTERS v2 (N = findings a systemic fix retires)

**Grown:** Cluster 1 First-callback-wins aggregation **N=13** (+WS-XSVC-04/05); Cluster 2 UI-only tier gate **N≈12**; Cluster 6 over-scoped credentials **N=6**; Cluster 7 authz-deviates-from-sibling **N≈12**; Cluster 8 prod-ships-dev-config **N≈9**.

**NEW (the extension's big story):**
- **Cluster 10 — Blocking work on a single-worker event loop. N=8.** WS4-01 (enabler) + WS-PERF-01/04/10/13 + WS-SEC-UP-03 + WS-XSVC-06 + WS5-16. Fix = gunicorn+N-workers **plus** AsyncAnthropic/to_thread at every blocking site. = Chain H.
- **Cluster 11 — No positive-analysis/curation gate on the ML+AI line. N≈22.** All WS-FP + all WS-AI-ADV + WS1a-01 + WS-GATE-01 + WS-SCAN-10. The platform trusts absence-of-findings and unreviewed labels as truth. Fix = curated training + promotion gate + coverage attestation + nonce-fence. = Chains G+J.
- **Cluster 12 — ORM cascade / FK-nullability contradictions (model vs migration). N=6.** WS-DATA-01/04/05/06/09/14. Fix = one reconciling migration + strip ORM cascades (mirror 062) + a lint asserting model matches migration DDL. = destroy-arm of Chain J.

**Bounded:** Cluster 3 (N=3), Cluster 4 TOCTOU (N=11), Cluster 5 netpol egress (N=2), Cluster 9 orphaned features (N=8).

---

## 4. SEQUENCED ROADMAP

### PHASE 0 — Unblock
1. **WS-TEST-21** — CI boots the service + runs behavioral tests (ASGITransport in-process + author missing `test.yml`s); rewrite the pin-the-bug tests. Nothing below has a guard without this.
2. **File ADV tickets** for every `[ADV-TBD]`/build the finding→ADV map.
3. **WS9-01** — Terraform reorder (safest highest-leverage; instant Chain-B backstop).

### PHASE 1 — Launch blockers (order D→A+B→C per WS-FIX2)
- **1a. WS-DATA-01 first (ADV-99):** co-land D1 migration + D2 cascade removal + D3 delete-path + WS-DATA-05 columns + WS-DATA-03 enum. **Booby-trap:** D1 without D2 → ORM still hard-deletes; D2 without D1 → FK violation 500s every delete.
- **1b. Cluster-1 refactor:** **WS5-01 with WS5-06** (reserve-at-creation + FOR UPDATE); **WS5-05 with WS5-14** (running-writer + requeue-arm); co-land WS-XSVC-04; fix WS-DATA-02 (relax CHECK to `>=-1`) first.
- **1c. FP A+B (ADV-82/83/84):** A2+A3 together; B1+B4 (promote keys on version bump); A+B one release; B5 floor same release; ride-along WS-FP-08 (fix first), WS-FP-06, WS1a-01, WS-FP-02.
- **1d. Sandbox Cluster-2:** WS3-02 + WS3-01 + WS3-03 co-land; OR-branch token first, then flip minting; **cross-repo:** tool-integration + gcp-infra netpol.
- **1e. AI-scanner Cluster C (ADV-87/88/89) + WS-GATE-01:** nonce-fence(C1)+attestation(C3) together; C1+C2; bump prompt v2; **cross-repo paired:** AI-scanner C5 + api-service quality_gates worst-of-N; C4 depends on WS-XSVC-08.
- **1f. Cost + false-clean (parallel):** WS-TIER-03 migration+wiring; WS-TIER-01 require_tier; WS-XSVC-03 normalization; WS11-01/02/03 + WS-SCAN-04 (rewrite WS-TEST-16/17/18 alongside).
- **1g. DoS substrate:** WS4-01 gunicorn first, then WS-PERF-01 AsyncAnthropic + WS-SEC-UP-01/03.
- **1h. Money:** WS6-02(+WS8-07 unique constraint), WS7-01, WS6-01 (wire or disable); WS4-02 when real cards enabled.
- **1i. GDPR:** WS-DATA-11 if EU.

### PHASE 2 — Fast-follow (week 1)
WS-XSVC-01/02 (provision orchestration token first, then queue routing); WS-SEC-FE-02 (`queryClient.clear()`); WS-DATA-06; WS-PERF-02/03/04/16; Cluster-2 tier revenue leaks; WS9-04/05; WS-DATA-04/05.

### PHASE 3 — Post-launch
Cluster-4 TOCTOU + DB unique constraints; WS9 hygiene; WS-SEC-CRY key rotation; remaining WS-DATA/WS11/WS-AI-ADV/WS-SEC-SSRF tail; x402 hardening **before** ever wiring crypto payments.

**Enterprise gate (out-of-band):** WS2-01 + WS1a-ext-01/02 + WS8-01 before the first enterprise onboarding — launch OK only with no enterprise self-serve signup.

---

## Finding → ADV Ticket Map

**Method:** `list_issues` against Linear team `Advanced Blockchain Security` (`83f0063d-fc9c-4e23-a2f1-1a3ade496494`), full pull of all 123 team issues (`hasNextPage: false` — no pagination gap), titles+descriptions parsed for WS-finding-ID cross-references. Grouped tickets file one ADV per root-cause cluster covering multiple WS-IDs — see "Ticket covers" column. Ordering follows the "10 things before any customer" list (§ above) where a blocker maps cleanly to one of the ten; TIER-2 conditional blockers follow after.

### TIER 0 — CRITICAL, unconditional blockers

| Finding ID | ADV ticket | Ticket covers (other WS-IDs) | Priority |
|---|---|---|---|
| WS5-01 | ADV-34 | WS5-02,03,04,06,07,11,13, WS6-06, WS8-04,05 | CRITICAL |
| WS5-06 | ADV-34 | (co-land with WS5-01, see above) | CRITICAL |
| WS-FP-01 | ADV-82 | WS-FP-04 | CRITICAL |
| WS-FP-04 | ADV-82 | WS-FP-01 | CRITICAL |
| WS-FP-09 | ADV-84 | WS-FP-08 | CRITICAL |

### TIER 1 — HIGH blockers (grouped by the numbered "10 things")

**#3 — ML corpus/data (WS-DATA-01 first):**

| Finding ID | ADV ticket | Ticket covers (other WS-IDs) | Priority |
|---|---|---|---|
| WS-DATA-01 | ADV-99 | — (also referenced as a test-guard subject in ADV-114/TEST-C) | HIGH |
| WS-DATA-02 | ADV-100 | WS-DATA-08 | HIGH |
| WS-DATA-03 | ADV-101 | — | HIGH |

**#4 — Cluster-1 scan-lifecycle refactor:**

| Finding ID | ADV ticket | Ticket covers (other WS-IDs) | Priority |
|---|---|---|---|
| WS5-02 | ADV-34 | (same ticket as WS5-01 — see TIER 0) | HIGH |
| WS5-03 | ADV-34 | (same ticket as WS5-01) | HIGH |
| WS5-04 | ADV-34 | (same ticket as WS5-01) | HIGH |
| WS5-05 | ADV-43 | WS5-14 | HIGH |
| WS5-14 | ADV-43 | WS5-05 | HIGH |
| WS6-06 | ADV-34 | (same ticket as WS5-01) | HIGH |
| WS8-04 | ADV-34 | (same ticket as WS5-01) | HIGH |
| WS8-05 | ADV-34 | (same ticket as WS5-01; also referenced under TIER-2 enterprise gate) | HIGH |

**#5 — FP A+B defense-line:**

| Finding ID | ADV ticket | Ticket covers (other WS-IDs) | Priority |
|---|---|---|---|
| WS-FP-02 | ADV-83 | WS-FP-03, WS-FP-05, WS-FP-07 | HIGH |
| WS1a-01 | ADV-42 | — | HIGH |

**#6 — Scanner-sandbox Cluster-2:**

| Finding ID | ADV ticket | Ticket covers (other WS-IDs) | Priority |
|---|---|---|---|
| WS3-01 | ADV-35 | WS3-02, WS3-03 | HIGH |
| WS3-02 | ADV-35 | WS3-01, WS3-03 | HIGH |
| WS3-03 | ADV-35 | WS3-01, WS3-02 | HIGH |

**#7 — AI-scanner Cluster C + WS-GATE-01:**

| Finding ID | ADV ticket | Ticket covers (other WS-IDs) | Priority |
|---|---|---|---|
| WS-AI-ADV-01 | ADV-87 | WS-AI-ADV-03, WS-AI-ADV-04 | HIGH |
| WS-AI-ADV-03 | ADV-87 | WS-AI-ADV-01, WS-AI-ADV-04 | HIGH |
| WS-AI-ADV-04 | ADV-87 | WS-AI-ADV-01, WS-AI-ADV-03 | HIGH |
| WS-AI-ADV-02 | ADV-88 | — | HIGH |
| WS-GATE-01 | ADV-86 | — (also a test-guard subject in ADV-115/TEST-D) | HIGH |

**#8 — Cost trio + money:**

| Finding ID | ADV ticket | Ticket covers (other WS-IDs) | Priority |
|---|---|---|---|
| WS-TIER-03 | ADV-36 | — | HIGH |
| WS-TIER-01 | ADV-37 | — | HIGH |
| WS9-01 | ADV-38 | — | HIGH |
| WS6-01 | ADV-40 | — (blocker only if selling credits) | HIGH |
| WS6-02 | ADV-39 | WS8-07 | HIGH |
| WS8-07 | ADV-39 | WS6-02 | HIGH |
| WS7-01 | ADV-41 | — | HIGH |

**#9 — Free-tier DoS substrate:**

| Finding ID | ADV ticket | Ticket covers (other WS-IDs) | Priority |
|---|---|---|---|
| WS4-01 | ADV-44 | — | HIGH (enabler) |
| WS-PERF-01 | ADV-91 | WS-PERF-04, WS-PERF-08, WS-PERF-13, WS-PERF-15 | HIGH |
| WS-SEC-UP-01 | ADV-121 | — | HIGH |
| **WS-SEC-UP-03** | **UNFILED — needs a ticket** | n/a | HIGH — gap |

**#10 — False-clean / product-trust:**

| Finding ID | ADV ticket | Ticket covers (other WS-IDs) | Priority |
|---|---|---|---|
| WS-XSVC-03 | ADV-108 | — | HIGH |
| WS11-01 | ADV-46 | — | HIGH |
| WS11-02 | ADV-47 | — | HIGH |
| WS11-03 | ADV-48 | — | HIGH |
| WS-SCAN-04 | ADV-77 | WS-SCAN-05 | HIGH |
| WS-SCAN-01 | ADV-75 | WS-SCAN-06 | HIGH |
| WS-SCAN-06 | ADV-75 | WS-SCAN-01 | HIGH |

**GDPR:**

| Finding ID | ADV ticket | Ticket covers (other WS-IDs) | Priority |
|---|---|---|---|
| WS-DATA-11 | ADV-103 | — | HIGH — blocker if EU |

### TIER 2 — CONDITIONAL (promote before the named event)

**Enterprise org takeover (hard-gate before first enterprise customer):**

| Finding ID | ADV ticket | Ticket covers (other WS-IDs) | Priority |
|---|---|---|---|
| WS2-01 | ADV-52 | WS1a-ext-01, WS1a-ext-02, WS1a-ext-05, WS1a-ext-06, WS8-01 | CONDITIONAL |
| WS1a-ext-01 | ADV-52 | (same ticket as WS2-01) | CONDITIONAL |
| WS1a-ext-02 | ADV-52 | (same ticket as WS2-01) | CONDITIONAL |
| WS8-01 | ADV-52 | (same ticket as WS2-01) | CONDITIONAL |
| WS8-06 | ADV-55 | WS6-04, WS6-05, WS7-04, WS8-02, WS8-03, WS8-08, WS8-09, WS8-10, WS8-12 (G2 TOCTOU residual) | CONDITIONAL |

**Real cards taken:**

| Finding ID | ADV ticket | Ticket covers (other WS-IDs) | Priority |
|---|---|---|---|
| WS4-02 | ADV-45 | — | CONDITIONAL |

**admin-portal (before support impersonates real customers):**

| Finding ID | ADV ticket | Ticket covers (other WS-IDs) | Priority |
|---|---|---|---|
| WS15-01 | ADV-71 | WS15-06 | CONDITIONAL |
| WS15-02 | ADV-79 | WS15-03 | CONDITIONAL |

**dev-tools (before publishing CLI/IDE plugins):**

| Finding ID | ADV ticket | Ticket covers (other WS-IDs) | Priority |
|---|---|---|---|
| WS16-01 | ADV-73 | WS16-04, WS16-06 | CONDITIONAL |
| WS16-04 | ADV-73 | (same ticket as WS16-01) | CONDITIONAL |
| WS16-06 | ADV-73 | (same ticket as WS16-01) | CONDITIONAL |

**Dependency/CVE (blocker if the CVE path is reachable):**

| Finding ID | ADV ticket | Ticket covers (other WS-IDs) | Priority |
|---|---|---|---|
| WS10-02 | ADV-51 | WS10-01, WS10-03 | CONDITIONAL |
| WS10-01 | ADV-51 | (same ticket as WS10-02) | CONDITIONAL |
| WS10-03 | ADV-51 | (same ticket as WS10-02) | CONDITIONAL |
| WS10-04 | ADV-50 | — | CONDITIONAL |
| WS10-06 | ADV-49 | — | CONDITIONAL |

### Confirmed known mappings (per WS-SYNTH2 note)

All spot-checks against the doc's own preamble note confirmed exactly: WS-FP → ADV-82/83/84, WS-AI-ADV → ADV-87/88/89, WS-GATE-01 → ADV-86, WS-DATA-01 → ADV-99, WS-DATA-02/03 → ADV-100/101, WS-XSVC-03 → ADV-108, WS-PERF-01 → ADV-91, WS-SEC-UP-01 → ADV-121.

### Unfiled gap (actionable Phase-0 item)

- **WS-SEC-UP-03** (synchronous/blocking archive extraction on the request thread — one of the four heads of Chain H alongside WS4-01/WS-PERF-01/WS-SEC-UP-01) has **no corresponding Linear ticket** in ADV-1 through ADV-123. It is currently only tracked inside the narrative TIER-1 "Free-tier DoS" bullet and the Cluster-10 root-cause writeup, not as a standalone or grouped ticket. Needs a ticket filed before Phase 0 is considered complete — recommend grouping it into ADV-91 (WS-PERF-01) or ADV-121 (WS-SEC-UP-01) as a ride-along, since it shares the same Cluster-10 fix (gunicorn + async offload) and blast radius, or filing standalone if the extraction fix path is scoped separately from the LLM/event-loop fixes.
