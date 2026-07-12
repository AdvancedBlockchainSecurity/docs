# Apogee 2nd-Round Fable Audit — Capstone Synthesis (WS-SYNTH3)

**Date:** 2026-07-10
**Status:** Candidates only — nothing runtime-confirmed or fixed; builds on MUST-FIX-v2-2026-07-06; deploy R720-gated.

---

# WS-SYNTH2-R2 — Capstone Synthesis (2nd-round Fable audit, Apogee)

**Status:** Analysis over already-filed candidates. Nothing changed in code. Chain steps below are marked **[V]** = verified against source this pass, **[I]** = inferred from a filed finding not re-opened here. Builds on `MUST-FIX-v2-2026-07-06-launch-plan.md`; does not redo it.

## 1. Top end-to-end exploit chains (ranked)

### CHAIN α — One malicious contract → forged public "clean" badge + cross-tenant artifact theft + tool-integration namespace RCE *(worst; upgrades round-1 Chain A+G)*
Entry: free-tier user uploads a contract whose build/fuzz step runs attacker code in the scanner pod.
1. Untrusted contract build → code execution in the scanner Job pod. **[I]** round-1 ADV-35/WS3-01.
2. Pod runs with `service_account_name="tool-integration"` and no `automount_service_account_token=False` (`kubernetes_job_manager.py:939`) **[V]**; that SA's RBAC grants `deployments: [get,patch]`, `configmaps: [create,get,list,watch,delete,patch,update]`, `jobs: [create,get,list,watch,delete]` (`k8s/base/rbac.yaml:20-37`) **[V]** → patch a Deployment in `tool-integration-prod` for persistent RCE (ADV-155).
3. Pod env carries plaintext `INTERNAL_SERVICE_TOKEN` (`kubernetes_job_manager.py:902-904`) and `CALLBACK_URL=/api/v1/scans/{scan_id}/results` (`:895`) **[V]**.
4. With the shared token, `POST /scans/{ANY_scan_id}/results` → `store_scan_results` (`presentation/api/v1/endpoints/scans.py:2717`, guarded only by `Depends(verify_internal_service)` at `:2722`, scan fetched by path `scan_id`, no per-scan/pod binding) **[V]**. First-terminal-wins guard (`:2857-2865`) **[V]** means the forged CLEAN result locks out the real scanner's result; the public badge shows clean **[I ADV-158 `:3131`]**; victim quota is charged (`is_first_scanner_result`, `:3120,3159`) **[V]**.
5. Parallel arm: scanner egress reaches GKE metadata (169.254.169.254) → mints `apogee-tool-integration` GSA token (`storage.objectViewer`) → reads the shared artifact bucket, keyed only by `contract_id` UUID **[I ADV-35/WS-INFRA-02 + WS-FILE-02]**.
**Impact:** a publicly-trusted "clean" badge is forgeable on a vulnerable contract with no AI and no sandbox escape required — any token-holding pod does it. Plus cross-tenant source/artifact theft and persistent namespace compromise. Single most damaging finding of the round.

### CHAIN β — Any in-cluster foothold → lateral movement across unauthenticated internal services + tenant-cache poisoning
Entry: one compromised/curious pod in `api-service` / `intelligence-engine` / `orchestration` (Chain α gives you this).
1. data-service `/cache/*` (`routes/cache.py:13-71`) has no auth dependency — routes take only `request: Request` **[V]**; netpol admits those 3 namespaces on :8001 **[V]**; Redis shared + un-partitioned → read/write/evict/enumerate any tenant's cache (ADV-162).
2. api-service caches tenant-derived data in that same Redis → `POST /cache/set` poisons an entry api-service later serves a victim; or `DELETE /cache/clear` (`pattern="*"`) flushes it (platform DoS, ADV-95) **[I]**.
3. intelligence-engine `POST /api/v1/embeddings` (`src/api/embeddings.py:178`) has no `Depends` **[V]**; when `EMBEDDING_PROVIDER=openai` each call spends the platform OpenAI key (`:196,231`) **[V]** and `model.encode` runs sync on the event loop → cost + DoS oracle (ADV-168/169).
4. orchestration `get_scan`/`get_scan_status`/`get_scan_findings` (`api/routes/scans.py:117,189,230`) omit the `Depends(verify_internal_service)` that `create_scan` has at `:52`, filter `WHERE ScanModel.id==` only **[V]** → read any scan by UUID (ADV-170); worker tasks carry no tenant context (ADV-171) so anyone reaching the Redis broker overwrites arbitrary scan results.
**Impact:** cross-tenant read, tenant-data cache poisoning, shared-key cost abuse, result tampering — from one foothold, because internal services authenticate the network, not the caller.

### CHAIN γ — Bans ineffective + silent auth downgrade (two fail-open arms)
- **Ban bypass:** primary `get_current_user` (`infrastructure/auth/middleware.py:28-134`, 53 importers) never checks `user.is_active` **[V]**; the hardened twin (`infrastructure/security/dependencies.py:88,181`, 3 importers) does **[V]**. A banned/GDPR-disabled user keeps full API access until token expiry; auto-provision force-sets `is_active=true` (`:103`), defeating `require_email_verified` too (ADV-149).
- **Auth downgrade:** `verify_supabase_jwt` (`infrastructure/auth/supabase_client.py:162`) HS256-verifies a `kid`-less token against `settings.jwt_secret_key` with no environment check **[V]** — unlike `jwt.py:103` which gates the same fallback on `env=='local'`. `supabase_url` is not in the prod-required-secrets list → a missing/typo'd ConfigMap key silently downgrades all customer auth to a shared symmetric secret (ADV-166). Compounded: `environment` defaults to `"local"` (`config.py:49`); base cronjob/celery-worker manifests inherit `environment:local` in prod via a lowercase/uppercase key mismatch (ADV-165/WS-CONFIG-01) **[I]**.
**Impact:** enforcement bans are cosmetic; a single config omission collapses the asymmetric-JWT model.

### CHAIN δ — DB read → forged security alerts + customer channel hijack
Entry: any read of the app DB (SQLi elsewhere, backup leak, or the over-broad `drift-audit-reader` reading every Secret cluster-wide, ADV-156).
1. `MonitoredContractModel.webhook_secret` + `webhook_url` plaintext (`specialized_models/monitoring.py:67-68`) **[V]**; signing secret round-trips plaintext to HMAC-sign outgoing alerts (`chain_monitor.py`→`webhook_delivery.py`) **[I]**.
2. `NotificationChannelModel.webhook_url` plaintext (`models.py:1514`) **[V]** — Slack/Teams/Discord incoming-webhook URLs are bearer capabilities.
**Impact:** attacker forges correctly-signed security alerts into every customer's incident pipeline (or suppresses real ones), and posts phishing into customers' channels. Inconsistent with `WebhookModel.secret`, which Fernet-encrypts the identical secret type (ADV-160).

### CHAIN ε — Cross-tenant source/finding exfil via service-layer IDOR
Entry: authed free user who knows/guesses a victim `vulnerability_id`/`scan_id`.
1. `code_review_service` methods (`_get_cached_suggestion:159`, `get_suggestions_for_vulnerability:189`, `get_suggestion:178`) filter only on `vulnerability_id`/`suggestion_id`, no join to `user_id`/org **[I ADV-130/WS-TENANT-01]**; `GET /review/suggestions/{vuln_id}` returns victim `code_context` (source) + AI analysis + `user_id`; cache-miss `POST` re-sends victim source to Anthropic under the attacker's session.
2. `assignments.py` create/list/stats unscoped (ADV-142); `get_comment` IDOR (ADV-143); copilot RAG cross-tenant splice (ADV-127) **[I]**.
**Impact:** cross-tenant read of proprietary source + findings, plus attacker-attributed provider exfiltration. Fix must land at the service/query layer, not just endpoints.

### CHAIN ζ — Unbounded AI spend (round-2 amplification of Chain B's LLM head)
No global spend circuit-breaker for any generative feature — per-row tokens persisted but never summed vs a ceiling; the only `CircuitBreaker` is failure-count-based, wraps embedding/CVE clients only (ADV-139) **[I]**. copilot/repair/review no monthly quota (ADV-140); invariant/exploit quotas are dead columns (ADV-36); rate limits per-IP + XFF-spoofable in-cluster (ADV-167/WS-CONFIG-05); AI flags default `True`, off-switch needs redeploy (ADV-167). **Impact:** sustained uncapped Claude spend.

### CHAIN η — Free entitlement without payment *(latent, money-gated)*
`handle_checkout_session_completed` hardcodes `status=ACTIVE`, never reads `session.payment_status`/`stripe_sub.status` (ADV-146/WS-MONEY-01); credit-purchase grants without `payment_status=='paid'` (WS-MONEY-02) **[I]**. Dormant while checkout is card-only; live free-entitlement the moment an async/delayed payment method is enabled.

## 2. Cross-cutting root causes (systemic fixes that kill the class)

1. **Internal services trust the network, not the caller.** Instances: ADV-162 (data-service `/cache/*`), ADV-168 (IE embeddings), ADV-170/171 (orchestration read + worker), notification `/send`. **Fix:** mandatory app-layer service-auth (`compare_digest` internal key or mTLS, fail-closed) on every internal route — the `_verify_internal_service_key` pattern already exists on data-service `/data/*`; extend to `/cache/*`, embeddings, orchestration reads. NetworkPolicy is not an auth boundary.
2. **Shared platform secret instead of per-scope/per-scan capability.** Instances: ADV-35/WS3-02 (shared `INTERNAL_SERVICE_TOKEN` in scanner pods), ADV-158 (callback no scan↔scanner binding), ADV-155 (shared SA token automounted). **Fix:** per-scan capability token minted at Job creation, hash on the scan row, required on callback; `automount_service_account_token=False`; minimal per-job SA.
3. **Env-gating fragmentation fails open.** Instances: ADV-165/WS-CONFIG-01 (4 incompatible `is_production` defs; base cronjob/worker inherit `environment:local`), ADV-166 (HS256 downgrade, no env gate, `supabase_url` not required), WS-CONFIG-04/06, WS-LOG-09, rate-limiter default-local-open. **Fix:** one `is_production()` helper, one canonical `ENVIRONMENT` key on all manifests, add `supabase_url` to prod-required-secrets, fail-closed when unset.
4. **Authz at endpoints, not the service/query layer.** Instances: ADV-130/WS-TENANT-01, ADV-149, ADV-142/143, ADV-127/WS-AI-ISO-02. **Fix:** push the tenant predicate into the repository/service query; consolidate on the single hardened `get_current_user`.
5. **Reversible/at-rest secrets skip the hardened helper that already exists.** Instances: ADV-160 (monitoring signing secret + notification webhook URLs plaintext while `WebhookModel.secret` is Fernet-encrypted), WS-CRYPTO-03 (invite token), ADV-153 (wallet address logged). **Fix:** route every secret/bearer-capability column through `encryption_service` at write + hashed-lookup for tokens; a lint/test asserting no plaintext secret columns.
6. **No global spend/trust ceiling on the AI line.** Instances: ADV-139, ADV-167, round-1 Cluster-11. **Fix:** global spend circuit-breaker summing persisted tokens vs a ceiling; feature flags default-off in prod.

## 3. Updated MUST-FIX delta (vs MUST-FIX-v2)

**Round 2 does NOT overturn the round-1 verdict — it adds blockers and upgrades the fake-clean severity model.**

Launch-BLOCKING, add to Phase 0/1:
- **ADV-158 (scanner callback no scan↔scanner binding)** — upgrades the round-1 badge/brand-laundering model: the public clean badge is forgeable by any pod holding the shared token, no AI, no sandbox escape; first-terminal-wins locks out the real result. Co-land with WS3-02 (same remediation: per-scan capability token).
- **ADV-155 (scanner SA-token automount + `deployments get/patch` RBAC)** — new persistent-RCE vector distinct from round-1 ADV-35; the sandbox PR must also set automount=False and strip deployments/configmaps write verbs.
- **ADV-162 + ADV-168 + ADV-170/171 (unauthenticated internal services)** — a class not in MUST-FIX-v2. New Phase-1 "internal-service auth" workstream.
- **ADV-149 (is_active never checked on the 53-file primary path)** — bans/GDPR-disable ineffective platform-wide.
- **ADV-166 + ADV-165 (HS256 downgrade on missing SUPABASE_URL + env fragmentation)** — add `supabase_url` to prod-required-secrets, unify env-gating, fix the base cronjob/worker `ENVIRONMENT` key.
- **ADV-160 (plaintext monitoring signing secret + notification webhook URLs)** — blocking if monitoring/notification channels ship at launch; rides ADV-123/WS-SEC-CRY.
- **ADV-130 / ADV-142 / ADV-143 / ADV-127 (cross-tenant reads)** — guess-a-UUID cross-tenant source disclosure.
- **ADV-139 (global AI spend breaker) + ADV-167 (flags default-off)** — capstone of round-1 Chain B's LLM head.
- **ADV-146 (entitlement without payment_status)** — blocking only at the named money event (async payment method / selling credits).
- **Pull-forward: ADV-156 (drift-audit-reader reads every Secret cluster-wide + unrestricted egress + mutable image)** — filed medium, strong lateral/exfil primitive; recommend Phase 1.

**Post-launch (not blocking):** ADV-124, ADV-126, ADV-131/132/133, ADV-134/135/136/138 (blocking only if EU), ADV-144/145, ADV-147/148, ADV-150, ADV-151/152/153, ADV-154, ADV-157, ADV-159, ADV-161/163/164/169/172, and the WS-DEPS-2 hygiene set.

**Irreducible ADD to Phase 1 (beyond MUST-FIX-v2):**
- *1d extend (sandbox):* ADV-155 automount off + RBAC strip; ADV-158 per-scan capability token (co-land WS3-02).
- *NEW 1j internal-service auth:* ADV-162, ADV-168, ADV-170/171.
- *NEW 1k auth fail-closed:* ADV-149, ADV-166, ADV-165.
- *1f/authz extend:* ADV-130, ADV-142, ADV-143, ADV-127.
- *cost extend:* ADV-139, ADV-167.
- *crypto:* ADV-160 (rides ADV-123).
- *money (gated):* ADV-146.
- *pull-forward:* ADV-156.

## 4. Updated verdict

**Unchanged: NOT launchable as-is** — round 2 reinforces round-1 and, through ADV-158, raises the fake-clean chain's severity: the product's central trust artifact (the public "clean" badge) is forgeable by any token-holding pod with no AI and no sandbox escape, and first-terminal-wins suppresses the real result. Minimal additional set beyond MUST-FIX-v2 for a defensible free-tier MVP: (1) per-scan callback capability token + scanner SA-automount off (ADV-158+155, co-land WS3-02); (2) app-layer auth on the three unauthenticated internal services (ADV-162/168/170-171); (3) auth fail-closed — is_active on the primary dependency, HS256 env-gate, unified env-gating (ADV-149/166/165); (4) cross-tenant service-layer reads (ADV-130/142/143/127); (5) global AI spend breaker + flags default-off (ADV-139/167); (6) encrypt plaintext webhook secrets (ADV-160). With enterprise onboarding hard-gated, x402 disabled, async-payment methods disabled (defers ADV-146), and monitoring/notification channels encrypted or off, a free-tier MVP with a small manual customer set is defensible.

## 5. Coverage note

**Covered (static + manifest; all candidates, none runtime-confirmed):** notification `/ws`; shared lib; full non-scanner AI surface (features/isolation/governance/data-egress/trust/cost); platform-wide IDOR/authz; payment post-webhook logic; session/token lifecycle; injection/deserialization; sensitive-data logging; storage isolation; GCP/K8s infra + scanner trust boundary; scanner callback/ingestion; encryption-at-rest; non-endpoint tenant isolation; deep per-repo audits of data-service, intelligence-engine, orchestration; platform-wide supply-chain.

**Genuinely un-audited edges:**
1. Dashboard deep re-pass — React app only touched via WS-SEC-FE/WS-PERF; the stored-XSS sinks for unsanitized AI output (ADV-129) need a frontend-renderer audit.
2. contract-parser Rust crate — untrusted-input parser, never audited.
3. Live runtime confirmation — the entire round is static; ADV-158 forgeability, ADV-149 ban-bypass, and unauth internal reads (ADV-162/168/170) need an in-cluster smoke test under real NetworkPolicy + tokens. Verify in-cluster before shipping pre-emptive fixes.
4. admin-portal + CLI/IDE — only round-1 WS15/16.
5. Scanner-library detector source (SolidityDefend/SolidityBOM) — pending clone; detection-quality claims rest on that.

---

# Round-3 Comprehensive-Audit Addendum (2026-07-10)

**Trigger:** user request — "check SQLi and any other vuln sinks … perform a fully comprehensive security audit for the platform and codebase." **Scope:** 8 Fable passes — WS-DASH (dashboard frontend), WS-PARSER (contract-parser Rust), WS-ADMIN (admin portal + admin API), WS-CLI (CLI + IDE client), WS-SINK + WS-SINK-API (exhaustive injection/sink sweep, all 6 backend packages × 10 classes), WS-RACE (concurrency/TOCTOU), WS-APILOGIC (OWASP API Top-10). All candidates; deploy R720-gated.

## Outcome: near-total convergence
The comprehensive round overwhelmingly RE-DISCOVERED already-filed findings — strong evidence rounds 1–2 already caught the serious issues. Reconciled-onto-existing (amplifying comments, no duplicate tickets): ADV-52 (invite-role→owner priv-esc, WS-APILOGIC-01), ADV-69 (docs exposure), ADV-167 (un-throttled AI POSTs), ADV-73/74/80 (CLI/IDE RCE + cred + binary-integrity, WS-CLI re-found WS16), ADV-34 (scan-quota reserve, WS-RACE-01), ADV-148/55 (credit-add/idempotency races), ADV-39 (double-referral), ADV-162 (cache router unauth — now sharpened to POISONING via `/cache/set`), ADV-122 (webhook SSRF — now + DNS-rebind TOCTOU), ADV-42 (payments admin gate — now + unbounded/unaudited gift_credits), ADV-150 (admin 8h cap), ADV-129 (dashboard AI-output — renderer confirmed SAFE, residual risk re-scoped to backend consumers: jspdf PDF / webhook delivery / GitHub PR comments), ADV-45 (Stripe test key — now + dashboard build-arg).

## Net-new tickets this round (10: 4 medium, 6 low, ZERO new high/critical)
| ADV | Sev | Finding |
|---|---|---|
| ADV-178 | med | Dashboard react-query cache not cleared on logout → prior user's tenant data served after session handoff (WS-DASH-01) |
| ADV-181 | med | Fingerprint-backfill maintenance endpoints on bare superuser JWT — no MFA/admin-session/audit (WS-ADMIN-01) |
| ADV-182 | med | Impersonation token: view-only scope enforced nowhere + non-functional in prod + XSS-readable sessionStorage (WS-ADMIN-02/03) |
| ADV-186 | med | Scanner-sandbox code injection: uploaded hardhat.config.js executed by node + unvalidated contract_name compiled into Cargo/Rust (WS-SINK-02/03; cross-ref ADV-35/151) |
| ADV-179 | low | Dashboard hardening: pattern-ref href + checkout_url redirect + CSP caveats (WS-DASH-02/03/05) |
| ADV-180 | low | contract-parser is a non-functional 222-line stub; real parsing lives elsewhere (WS-PARSER-01/02) |
| ADV-183 | low | CLI admin-creation `--created-by` super_admin check advisory-only (WS-ADMIN-04) |
| ADV-184 | low | CLI hygiene: keyfile TOCTOU + API key on argv + rich-markup output spoofing (WS-CLI-06/07/08) |
| ADV-185 | low | API-call-counter TOCTOU + get-or-create IntegrityError→500 (WS-RACE-06/07) |
| ADV-187 | low | Catastrophic-regex ReDoS residual — fixed ML regexes on attacker contract code stall a Celery worker (WS-SINK-05) |

## High-value confirmations (adversarial re-verification HELD)
- **Injection/SQLi — CLEAN across all 6 backend packages.** ~2700 SQL sites all bound/ORM/whitelisted (ilike f-strings bind the LIKE *value*, dynamic ORDER BY allowlisted); zero shell/subprocess-with-shell; deserialization joblib-HMAC-required-in-prod + Celery JSON-only; SSRF allowlisted; zero XML (no XXE); path-traversal neutralized (archive-extractor reads to memory, no write target); no SSTI / open-redirect. The WS-INJECT/ADV-151 verdicts survived adversarial re-check with cited evidence.
- **Mass-assignment SAFE by construction** (no `Model(**body)`, Pydantic `extra=ignore`, explicit per-field ownership updates) — the one gap (invite role) was already ADV-52.
- **Excessive-data-exposure SAFE** (explicit `*Response` schemas, secrets encrypted + returned once on create, audit payloads secret-filtered).
- **Admin router uniformly strong** (full MFA + admin-session + IP-binding on every `/api/v1/admin/*`; no priv-esc via update_user) — weaknesses only at the router's edges (ADV-181/182).
- **Dashboard renderer XSS-safe; contract-parser is a stub; CLI server-side IDE enrollment safe.**

## Owner-decision item
ADV-80 (unchecksummed SolidityDefend binary auto-downloaded from GitHub 'latest' and executed on every `--local` user) was filed MEDIUM in round 1; this round independently assessed it HIGH (silent RCE on release/account compromise). Flagged for owner severity re-rating — not changed unilaterally.

## Verdict — UNCHANGED
Round 3 does not overturn and does not add a new blocker class to "NOT launchable as-is." It hardens confidence (the injection/data-exposure/mass-assignment surface is clean) and gives the fix team concrete scanner-RCE targets (ADV-186 realizes Chain-α mechanically). The launch calculus remains driven by the round-1/2 blockers (scanner boundary ADV-35/158/186, internal-service auth ADV-162/168/170, auth fail-open ADV-149/166, cross-tenant reads, global AI spend, plaintext webhook secrets).

## Genuinely-unaudited remainder
Live runtime confirmation (the entire audit is static — ADV-158/149/162/168/170/186 need an in-cluster smoke test under real NetworkPolicy + tokens before any fix), and the scanner-library detector source (SolidityDefend/SolidityBOM/RustDefend — audited separately by the owner).
