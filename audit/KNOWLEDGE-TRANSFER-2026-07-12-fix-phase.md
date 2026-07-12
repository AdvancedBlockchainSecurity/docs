# Apogee Security Audit → Fix Phase — Knowledge Transfer / Handoff

**Prepared:** 2026-07-12 · **For:** Claude Code running on the server, continuing all fix work · **Status of audit:** COMPLETE (4 rounds, converged) · **Status of fixes:** NOT STARTED

> **How to use this document.** Read it top to bottom before touching code. It is the single source of truth for *how* to work this codebase and *what* to fix. Sections 1–4 are the rules of engagement (violating them causes real harm — GitOps, production, secrets). Sections 5–8 are the platform + audit context. Section 9 is the full ticket inventory. Sections 10–12 are execution order, cautions, and your first actions. Linear is the live source of truth for ticket status; this doc is the map.

---

## 1. TL;DR — what you're inheriting

- A pre-launch security/quality audit of the **Apogee** platform (~18 `blocksecops-*` repos) produced **169 Linear tickets** (`ADV-16`…`ADV-203`) organized into **15 initiatives (I1–I15)** and a **6-sprint execution order**.
- **Verdict: NOT launchable as-is.** 87 tickets are launch-blocking, 82 post-launch.
- **Every finding is a CANDIDATE** — discovered by static/code analysis, none runtime-confirmed, none fixed yet. Your job is the fix phase: **verify each blocker in the live cluster first, then fix, then get it tested + approved before any merge/deploy.**
- **3 CRITICALs, 45 launch-blocking HIGHs.** Critical path: auth fail-closed + internal-service-auth → scanner trust boundary → tenant isolation + money integrity → AI-cost + secrets → infra.
- All 18 repos are currently **clean and synced to their remotes** (as of handoff — see §12).

---

## 2. Operating rules & hard constraints (NON-NEGOTIABLE)

These come from the owner's standing instructions. They override default behavior. The server has no access to the local `~/.claude` memory these were captured in, so they are reproduced here in full.

### 2.1 GitOps & GitHub (the most important rules)
- **Rule 0 — every GitOps operation requires explicit, per-step owner approval.** This includes: `docker build`/`push`, `kubectl apply`, `git commit`, `git push`, opening/merging PRs, version bumps, Terraform apply. **Each step needs fresh approval** — a previously approved plan is NOT pre-authorization for its GitOps steps.
- **Deploy is autonomous within an approved plan; GitHub ops are NOT.** Specifically: **never push a branch, open a PR, or merge until the owner has tested the live deploy and approved.** You may build/deploy to verify locally/in-cluster, but the git-remote side is gated on owner testing.
- **On the default branch, branch first.** Never commit directly to `main`. Use conventional-commit style matching each repo (`fix:`, `chore(scope):`, `feat(scope):`, usually with an `ADV-NN` reference; PRs merge via merge-commits).
- **NEVER add Claude / Claude Code / Anthropic attribution** to commits, PR bodies, or any GitHub output. **No `Co-Authored-By` trailer.** Push as the owner.
- **Never commit `.env` files** — not even for public-looking values.

### 2.2 Change discipline
- **No code changes until explicitly approved.** Research/plan first, then get the go-ahead.
- **Once a plan is approved, execute it autonomously** — no per-stage approval gates — *except* pause for: scope-creep, unexpected state, a genuine judgment call, or a verification failure. (This does NOT relax the GitHub-ops gate in §2.1.)
- **Before starting an approved plan, write a one-paragraph prose summary** of what's about to happen and what's out of scope.
- **"Continue" is not a blank check.** Default to the narrowest scope that satisfies the request. Pre-customer, prefer customer-facing work over internal polish.
- **Don't unilaterally exclude repos/services from a fix plan.** Default to a complete cross-repo fix unless the owner defers something.
- **Methodical, not reactive:** for any multi-fix effort, build a tracking doc + changelog first, baseline against last-known-good, and fix one thing at a time.

### 2.3 Standards & patterns
- **ALWAYS read and follow `docs/standards/` before any build, deploy, or code change.** Never use placeholders.
- **Verify against source-of-truth files** (base Dockerfiles, `solc-versions.txt`, ConfigMap `_note` comments, `docs/standards/`) before proposing fixes. Do not trust an exploratory agent's recommendation at face value.
- **Follow existing working patterns exactly.** For broken functionality, restore the working pattern; don't propose alternative architectures.
- **No build scripts. Use `docker build` directly.** No BuildKit container builders — plain `docker build` per standards.
- **No scripts for version bumps or deployment** — do that work manually.
- **Always pass `SERVICE_VERSION` / `BUILD_DATE` / `VCS_REF` as `--build-arg`** on service image builds (provenance/OCI labels).

### 2.4 Production, cluster & testing
- **Prod `kubectl` is via GKE Connect Gateway** (fleet-membership `get-credentials`), no IP allowlist. Watch for un-reconciled Terraform drift.
- **NEVER use `kubectl port-forward` for production.** Use in-cluster access. (Port-forward is acceptable only for *local*-namespace internal debugging — postgresql-local/redis-local/gmp-system.)
- **E2E / tests run on the LOCAL system, not against the K8s/GCP cluster.**
- **When asked to "test X" or "test scanners," run the in-cluster smoke test FIRST** and only fix what's verified-broken in the cluster. Do NOT ship pre-emptive fixes from static predictions.
- **Reproduce NetworkPolicy egress blocks locally** by building + running scanner images with `--network=none` before any registry push.
- **Re-testing scanners:** reuse the exact `contract_id` from the last passing audit; never upload a new fixture or scaffold.
- **Standing authorization** to call the Apogee API directly to trigger verification scans for the owner's test account (`jasonbrailowbizop@mail.com`). The test-account password is **session-only — never persist or hardcode it.**
- **Supabase pauses intermittently** — dashboard "NetworkError when attempting to fetch resource" / auth errors are usually Supabase being down, not a platform bug. Check before chasing a ghost.
- **Scanner Jobs run on the Spot-VM node pool** (GKE). Skip redundant canary scans when a real code-path test is already queued (scanner Jobs cost Spot compute + image pull + storage).

### 2.5 Scope boundaries
- **`blocksecops_com` (the marketing website) is OUT OF SCOPE** — skip it in automation/fix work.
- **Cairo / StarkNet is NOT supported** — Cairo references should be removed, not fixed (see ADV-175).
- **Scanner-library detector source (SolidityDefend / SolidityBOM / RustDefend) is audited SEPARATELY by the owner** — it is not in the `~/Git/0xApogee` tree. Do not attempt to fix detector internals here.
- **BYO customer AI keys (Anthropic/OpenAI/Gemini) are Phase-2, deferred until after MVP launch** — never fold BYO wiring into launch work.
- **Legal/compliance determinations are NOT engineering work** (ADV-138). Route to the owner/counsel; never treat a compliance question as an owner decision-gate.

---

## 3. The operating model (who does what)

The audit used a three-model division of labor. For the **fix phase you are "Opus"** — the implementer.

- **Fable** (`claude-fable-5`, read-only) did security *discovery*. Discovery is COMPLETE — do not re-run generic Fable passes; they now only re-find filed tickets (the audit has converged). The one remaining Fable-worthy target is the scanner-library detector repos, which aren't in this tree.
- **Sonnet** documented findings and filed/updated Linear tickets.
- **Opus (you)** applies fixes — **verify-in-cluster-first, R720-gated, GitHub-ops gated on owner testing.**

---

## 4. The "candidate" rule and the verification gate

**Nothing in this audit is runtime-confirmed.** Findings were derived from reading code, manifests, and docs. Before writing a fix for a blocking finding, **confirm it is actually broken in the live cluster** under real NetworkPolicy + real tokens. This prevents fixing phantom bugs and burning the owner's trust.

Priority findings that are **explicitly flagged as needing live in-cluster confirmation before any fix**: **ADV-158, ADV-149, ADV-162, ADV-168, ADV-170, ADV-186** (and generally any I1/I2/I3 blocker). The runtime-confirm playbook lives at `docs/audit/VERIFY-2026-07-06-launch-blocker-playbook.md` — each blocker is tagged LOCAL / API / CLUSTER / STATIC-ONLY with a batched run-order.

---

## 5. Platform overview

**Apogee** = a blockchain smart-contract security scanning SaaS. Migrated from on-prem PowerEdge to **GCP GKE**. Auth via **Supabase**; **PostgreSQL** + **Redis** + **Celery**; **FastAPI** backend, **React** dashboard, an **admin-portal**, a **Python CLI**, **VS Code / JetBrains / nvim** IDE plugins, and a **Rust** contract-parser (currently a stub — ADV-180).

**Repos (all under `~/Git/0xApogee/`):**

| Repo | Role |
|---|---|
| `blocksecops-api-service` | **Primary backend (FastAPI).** Most tickets land here. |
| `blocksecops-dashboard` | React frontend (has a k8s manifest-version CI, see §11). |
| `blocksecops-admin-portal` | Admin React app (no backend of its own; admin API lives under api-service `/api/v1/admin/*`). |
| `blocksecops-ai-scanner` | LLM-based scanner. |
| `blocksecops-tool-integration` | Scanner sandbox / tool runners (Slither, Mythril, etc.). |
| `blocksecops-orchestration` | Scan orchestration (internal FastAPI + Celery workers). |
| `blocksecops-data-service` | Data/cache service (internal). |
| `blocksecops-intelligence-engine` | Embeddings / ML intelligence (internal). |
| `blocksecops-notification` | Notifications + WebSocket (`/ws` is internet-facing). |
| `blocksecops-shared` | Shared libs + tier-config (Python + Rust + TS). |
| `blocksecops-contract-parser` | Rust parser — **currently a 222-line stub** (ADV-180). |
| `blocksecops-gcp-infrastructure` | Terraform + K8s manifests. |
| `blocksecops-cli` | Python CLI (on branch `feat/initial-cli`). |
| `blocksecops-vscode`, `-intellij`, `-nvim` | IDE plugins. |
| `blocksecops-vulnerabilities` | Vulnerability data. |
| `blocksecops_com` | Marketing site — **OUT OF SCOPE.** |

**Product fact that matters for severity:** Apogee exposes a **public, unauthenticated CI security badge + build-status** derived from the contract owner's OWN scan (`quality_gates.py`, "suitable for embedding in README"). So a scanned party can mint a green Apogee trust signal third parties rely on — this is why "a contract can bias its own scan to look clean" (the scanner-trust-boundary chain, I1) is launch-blocking, not academic.

---

## 6. The audit — what was done (4 rounds)

- **Round 1** (→ ADV-34–123): MVP security workstreams (auth, org/tier, scanner sandbox, prod-config, scan-lifecycle, money, races, gcp-infra, deps, correctness) + extension passes (admin-portal, CLI/IDE, detection quality, FP-model, quality-gate/badge, AI-scanner adversarial, scalability, data-model, cross-service, test-coverage gaps).
- **Round 2** (→ ADV-124–177): ~20 more discovery passes (notification, shared, the full non-scanner AI surface, platform IDOR sweep, payment post-webhook, session lifecycle, injection, logging, storage isolation, k8s posture, scanner ingestion, encryption-at-rest, tenant isolation, config fail-open, data/intel/orch services, supply-chain). **Many findings reconciled onto round-1 tickets — strong convergence signal.**
- **Round 3** (→ ADV-178–187): owner-requested comprehensive sweep (SQLi + all injection sinks, dashboard renderer, contract-parser, admin router, CLI, exhaustive injection re-verify, races, API logic). **Near-total convergence, ZERO new high/critical.** Injection is CLEAN across all backends (SQLi all bound/ORM/whitelisted; command list-form; deser HMAC-gated; SSRF allowlisted; no XXE).
- **Round 4** (→ ADV-190–203, 2026-07-11, "final sweep before handing to server"): 5 passes — ops-docs runbooks, CI/CD workflows, subscriptions/billing, full API-route authz inventory (~520 routes), races + data-leaks. **App-code layer fully converged** — 2 of 3 app-code filing agents found ~zero net-new; everything mapped to existing tickets. **The genuine net-new value was two never-before-audited surfaces: CI/CD supply-chain (I14, ADV-192–196) and operational-docs/runbooks (I15, ADV-197–202)**, plus 3 small app residuals (ADV-190/191/203). Billing was independently verified genuinely hardened (webhook sig-verify, event idempotency, server-side pricing, no mass-assignment); response serialization tight.

**Convergence conclusion:** the application code has been audited to convergence across 4 rounds. Confidence is high that the serious app-layer issues are captured. Remaining risk lives in (a) things only confirmable at runtime, and (b) the scanner-library detectors (out of tree).

---

## 7. Reference documents (all in `docs/audit/`)

- **`AUDIT-2026-07-04-fable-launch-readiness.md`** — the canonical durable findings report (all rounds, incl. a "Round 4 — Final Sweep" section).
- **`MUST-FIX-v2-2026-07-06-launch-plan.md`** — threat model + MUST-FIX set + exploit chains + root-cause clusters + phased roadmap + finding→ADV map.
- **`MUST-FIX-R2-2026-07-10-capstone-synthesis.md`** — round-2 capstone: 7 exploit chains (α–η), 6 root causes, verdict, MUST-FIX delta.
- **`VERIFY-2026-07-06-launch-blocker-playbook.md`** — the 28-blocker runtime confirm/refute playbook (LOCAL/API/CLUSTER/STATIC-ONLY tags). **Use this to satisfy §4.**
- **`FIX-DESIGN-2026-07-06-aiml-defense-line.md`** — concrete fix design for the FP-model/AI-scanner/ML-corpus clusters.
- **`FIX-DESIGN-2026-07-06-phase1-remainder.md`** — fix design for the rest of Phase 1 (scan-lifecycle/quota refactor, scanner-sandbox, DoS substrate, cost/money).

There is also a live roadmap board artifact (mission-control HTML) the owner holds; the roadmap *data* is in `scratchpad/audit-roadmap.md` on the audit workstation (not in-repo).

---

## 8. Linear structure

- **Team:** `Advanced Blockchain Security` (ADV) — id `83f0063d-fc9c-4e23-a2f1-1a3ade496494`.
- **Project:** `Apogee Core Platform`.
- **Every audit ticket carries `source:audit`.** Label convention (follow exactly): unprefixed **type** labels `security` / `docs` / `Bug` / `supply-chain`; **severity** `sev:critical|high|medium|low`; **repo** `repo:api-service` (short form, no `blocksecops-` prefix); plus roadmap labels.
- **Roadmap labels (the mechanism — Linear has no API-exposed Initiative objects):**
  - `init:i1-…` … `init:i15-…` — one per ticket (the initiative bucket).
  - `seq:sprint-0` … `seq:sprint-5`, `seq:post-launch` — one per ticket (execution order).
  - **Linear enforces single-select per label group** — a ticket can't hold two `type:*`, two `init:*`, or two `seq:*`. `save_issue.labels` **REPLACES** the whole set → when editing, `get_issue` → merge → `save_issue` with the full union.
- **Priority is required** on every ticket: critical→1 (Urgent), high→2, medium→3, low/info→4.
- To drive work: **group by `init:*`** for buckets, **filter by `seq:*`** for order. Start at `seq:sprint-0`.
- **Do NOT dump all issues** (`list_issues` without a filter overflows ~109KB / times out). Query by label filter or by identifier.

---

## 9. Full ticket inventory (169 tickets, I1–I15)

Priority column omitted for width — it maps from severity (critical→Urgent, high→High, medium→Medium, low→Low). `—` sev = unlabeled at filing. Repos shown where the ticket named one.

### LAUNCH-BLOCKING (I1–I8, plus 4 Round-4 HIGHs in I14/I15)

**I1 — Scanner Trust Boundary** (2 crit, 12 high, 8 med, 2 —; 24 tickets) — untrusted contract → RCE/evasion, forged "clean" verdicts, FP-model poisoning, AI-scanner prompt-injection/re-roll, sandbox/RBAC.
- `ADV-35` (crit, tool-integration) Scanner sandbox hardening: per-scan capability token, egress lockdown, gs:// injection
- `ADV-82` (crit, api-service) FP model poisonable platform-wide + auto-promoted with no gate
- `ADV-158` (high, api-service) Scanner result callback has no scan↔scanner binding → forged clean badge
- `ADV-155` (high, tool-integration) Scanner Job pods: SA token auto-mounted grants K8s API RBAC to untrusted code
- `ADV-89` (high, ai-scanner) no positive-analysis floor — empty findings = clean
- `ADV-88` (high, ai-scanner) non-deterministic scan + sticky cache → re-roll-until-clean
- `ADV-87` (high, ai-scanner) prompt-injection defense broken (escapable CDATA fence, forged SAST block)
- `ADV-84` (high, api-service) FP score suppresses real findings (no severity floor) + label leakage
- `ADV-83` (high, api-service) Training-data poisoning inputs to FP model
- `ADV-76` (high, tool-integration) Inert fuzzers report completed:0 + unscannable integer overflow
- `ADV-48` (high, tool-integration) Scanners report false-clean on compile failure (non-Foundry uploads)
- `ADV-47` (high, tool-integration) Moccasin scanner performs no vulnerability detection
- `ADV-46` (high, tool-integration) Multi-file Vyper: only first .vy scanned, rest skipped
- `ADV-42` (high, api-service) Admin gate missing on ML train/mutation endpoints (enabler for ADV-82)
- `ADV-186` (med, tool-integration) Scanner-sandbox code injection via untrusted build inputs (hardhat.config.js, Cargo.toml)
- `ADV-172` (med) orchestration path-traversal guard defeatable (sibling-dir bypass)
- `ADV-159` (med, api-service) Scanner result-ingestion: unbounded fields, free-form severity, no replay idempotency
- `ADV-151` (med, api-service) Scanner-container input sanitization: solc_version/contract_name injection
- `ADV-90` (med, ai-scanner) Weak-mode + refusal abuse — quality gate must fail-closed
- `ADV-85` (med, api-service) FP model training/lifecycle correctness (weight alignment, versioning)
- `ADV-81` (med, ai-scanner) AI-scanner suppression bias + vaporware pattern registry
- `ADV-59` (med, tool-integration) Moccasin heredoc injection drops findings; Mythril severity default
- `ADV-111` (—, api-service) check-results per-scanner witness unreliable (scanners_used pre-populated)
- `ADV-108` (—, api-service) info-severity finding crashes store_scan_results callback (silent data loss)

**I2 — Internal-Service Authentication** (3 high, 2 med; 5 tickets) — services trust the network, not the caller.
- `ADV-168` (high, intelligence-engine) Embeddings API has no app-layer auth → unauth compute + OpenAI-key spend
- `ADV-162` (high, data-service) `/cache/*` router entirely unauthenticated
- `ADV-95` (high, data-service) `/cache/clear` unauthenticated unbounded wildcard wipe
- `ADV-171` (med, orchestration) worker tasks carry no tenant context
- `ADV-170` (med, orchestration) scan-read endpoints unauthenticated + untenanted *(severity disagreement flagged: assessed HIGH vs filed MED — owner to decide)*

**I3 — Auth Fail-Closed** (4 high, 4 med, 1 low; 9 tickets) — is_active bypass, HS256 downgrade, env-gating fragmentation, session/impersonation fail-open.
- `ADV-166` (high, api-service) Primary user-auth HS256 fallback gated on SUPABASE_URL presence, not environment *(2nd code path `supabase_client.py:161` amplified in R4)*
- `ADV-165` (high, api-service) Fragmented is_production checks fail open (4 definitions)
- `ADV-149` (high, api-service) Deactivated/banned users retain full API access
- `ADV-71` (high, admin-portal) impersonation token exchange + no end-impersonation control
- `ADV-182` (med, api-service) Impersonation token: view-only scope enforced nowhere + XSS-readable sessionStorage
- `ADV-181` (med, api-service) Privileged fingerprint-backfill endpoints gated by bare superuser JWT
- `ADV-150` (med, api-service) Session lifecycle: admin 8h cap unenforced, no revocation, TOTP replay
- `ADV-56` (med, api-service) Authz-gate consistency residual (set_ai_opt_out gating, etc)
- `ADV-183` (low, api-service) CLI admin-creation provenance check advisory-only, proceeds on failure

**I4 — Tenant Isolation & Access Control** (6 high, 3 med, 2 low, 1 —; 12 tickets) — cross-tenant reads, IDOR/BOLA, org priv-esc.
- `ADV-143` (high, api-service) get_comment skips entity-access check → cross-tenant leak
- `ADV-142` (high, api-service) assignments.py never wired to ownership checks — cross-tenant IDOR
- `ADV-130` (high, api-service) code-review AI feature cross-tenant leak (suggestions cache/feedback)
- `ADV-127` (high, api-service) AI-feature cross-tenant IDOR: copilot RAG + repair/review
- `ADV-86` (high, api-service) Public build-status endpoint leaks any project's findings (unauth)
- `ADV-52` (high, api-service) Enterprise org privilege-escalation cluster (incl. role-CRUD by any member + invite-email-binding, R4-amplified)
- `ADV-144` (med, api-service) Cross-tenant scoping: pattern-statistics aggregate + bulk-alert-ack
- `ADV-72` (med, admin-portal) role-gate wiring not enforced + CSV injection
- `ADV-190` (med, api-service) **[R4]** ML router cross-tenant read leaks: similar-vuln pool + global review-queue *(seq:post-launch)*
- `ADV-145` (low, api-service) authz hardening: invariant-gen/grant_team_access/set_ai_opt_out
- `ADV-191` (low, api-service) **[R4]** ML platform-wide aggregate endpoints — confirm intended or scope *(seq:post-launch)*
- `ADV-104` (—, api-service) org membership/ownership integrity — nullable role_id, ownerless orgs

**I5 — Money & Billing Integrity** (1 crit, 7 high, 4 med, 1 low, 2 —; 15 tickets)
- `ADV-34` (crit, api-service) Scan-lifecycle + quota refactor (retires ~11 findings — the quota/reserve/FOR-UPDATE root fix)
- `ADV-146` (high, api-service) Entitlement/credit granted without verifying Stripe payment_status
- `ADV-54` (high, api-service) Systemic server-side tier enforcement gaps
- `ADV-45` (high, dashboard) Stripe live publishable key missing — prod runs Stripe in test mode
- `ADV-41` (high, api-service) Downgrade must revoke export + AI-explanation entitlements
- `ADV-40` (high, api-service) Purchased credits must authorize a scan (currently unwired)
- `ADV-39` (high, api-service) Referral apply: no verify/payment gate + no unique constraint (Sybil; R4-amplified)
- `ADV-37` (high, api-service) Server-side tier gate missing on continuous-monitoring endpoints
- `ADV-148` (med, api-service) Credit/subscription correctness (x402_payment_id unique constraint, dunning gaps; R4-amplified)
- `ADV-147` (med, api-service) Stripe webhook robustness: no event-ordering/staleness guard
- `ADV-62` (med, api-service) Residual auth/crypto hardening (dunning states don't revoke entitlements)
- `ADV-55` (med, api-service) TOCTOU cap/uniqueness hardening (seat-limit bypass)
- `ADV-185` (low, api-service) Race hygiene: API-call counter check-then-increment
- `ADV-102` (—, api-service) credit-money integrity: negative balance race + ledger CASCADE-delete
- `ADV-100` (—, api-service) tier/quota constraint integrity — CHECK mismatches

**I6 — AI Cost & Spend Control** (2 high, 3 med, 1 low; 6 tickets)
- `ADV-139` (high, api-service) No global spend circuit-breaker for generative AI features
- `ADV-36` (high, api-service) AI invariant/exploit quota metering: **missing user_quotas columns** (the R1/R2 "race" is currently a *total bypass* because the columns don't exist; when restored, use `SELECT…FOR UPDATE` / reserve-before-LLM-call to avoid reintroducing a TOCTOU)
- `ADV-169` (med, intelligence-engine) blocking encode() DoS, stale AWS ingress, /docs exposure, unvalidated model name
- `ADV-167` (med, api-service) Config fail-open: AI/cost flags default ON + trusted-proxy XFF spoof
- `ADV-140` (med, api-service) Generative AI per-feature usage caps missing; per-IP not per-user
- `ADV-141` (low, api-service) AI cost hygiene: copilot loose rate bucket, quota TOCTOU

**I7 — Secrets & Encryption at Rest** (1 high, 1 med, 1 low; 3 tickets)
- `ADV-160` (high, api-service) Reversible secrets plaintext at rest (webhook secret + Slack/Teams/Discord URLs)
- `ADV-123` (med, api-service) Crypto hardening: at-rest key rotation (MultiFernet), stop logging secret prefixes
- `ADV-161` (low, api-service) Crypto hygiene: invite tokens plaintext, webhook decrypt wrong exception

**I8 — Infrastructure & Least-Privilege** (3 high, 5 med, 2 low, 1 Done; 11 tickets)
- `ADV-79` (high, admin-portal) GCP ingress hardening (CSP/IP-allowlist/rate-limit)
- `ADV-44` (high, api-service) Drop `uvicorn --reload` from production images
- `ADV-38` (high, gcp-infrastructure) Cloud Armor: reorder WAF below Cloudflare allow
- `ADV-157` (med, gcp-infrastructure) NetworkPolicy + namespace hygiene (missing default-deny)
- `ADV-156` (med, gcp-infrastructure) drift-audit cronjob over-privileged (ClusterRole reads all Secrets)
- `ADV-68` (med, gcp-infrastructure) PostgreSQL pg_hba SSL — initContainer writes non-SSL rule *(NOTE: a prod SSL-off issue was already fixed 2026-04-13; confirm current state before re-fixing)*
- `ADV-67` (med, gcp-infrastructure) Cluster hardening (Binary Authorization no-op, netpol too broad)
- `ADV-66` (med, gcp-infrastructure) ESO/IAM least-privilege (ML bucket grants to disabled SA)
- `ADV-154` (low, api-service) Storage-layer hardening: artifact-bucket IAM confirmation
- `ADV-136` (low, api-service) AI egress hardening: latent OpenAI key + broad scanner netpol
- `ADV-29` (—, gcp-infrastructure) **[Done]** Reconcile prod Terraform drift before next full apply

**I14 — CI/CD Supply-Chain Hardening** *(new, R4; 1 high, 2 med, 2 low; 5 tickets)* — only ADV-192 is launch-blocking (seq:sprint-5).
- `ADV-192` (high, shared) **[blocking]** pin GitHub Actions to commit SHAs + quarantine misplaced legacy publish pipeline (`blocksecops-shared/github/workflows/ci.yml` — no dot, never runs, but is a full PyPI/npm/crates auto-publish that CLAUDE.md wrongly calls live)
- `ADV-193` (med, cross-cutting/9 repos) add explicit `permissions:` blocks + `persist-credentials: false`
- `ADV-194` (med, cross-cutting/9 repos) checksum-verify curl'd kubeconform/yq in `validate-manifests.yml`
- `ADV-195` (low, api-service) harden `release.yml` against tag-name shell injection + GITHUB_OUTPUT delimiter injection
- `ADV-196` (low, api-service) publish-before-scan ordering (Trivy after push) + GHA build-cache scope

**I15 — Operational Docs & Runbook Hardening** *(new, R4; 3 high, 2 med, 1 low; 6 tickets)* — ADV-197/198/199 launch-blocking (seq:sprint-5).
- `ADV-197` (high, docs) **[blocking]** Remove `curl -sk`/`--insecure` against prod from admin/ops runbooks (systemic, dozens of files, sent with live bearer tokens)
- `ADV-198` (high, docs) **[blocking]** Vault root-token extraction from `.vault-init.json` documented as routine SOP → replace with scoped AppRole/short-TTL tokens
- `ADV-199` (high, docs) **[blocking]** Prod origin IP + Cloudflare-bypass recipe disclosed in runbooks (+ real home/lab IP + live Stripe webhook ID). **Remediation includes scrubbing git history + rotating**, not just editing the file.
- `ADV-200` (med, docs) MFA lockout-reset runbook — no mandatory audit log, unscoped bulk-disable SQL, **leaked real TOTP secret** (also needs history-scrub + rotate)
- `ADV-201` (med, docs) Inline DB passwords/PGPASSWORD across ~10+ runbooks + direct-DB tier/billing self-upgrade procedure not env-fenced
- `ADV-202` (low, docs) docs secret-hygiene sweep — realistic sample secrets, committed rotation metadata, `--no-verify` bypass

### POST-LAUNCH (I9–I13, plus the non-blocking Round-4 tickets)

**I9 — Frontend & Client Hardening** (11 tickets): `ADV-73` (high) untrusted-workspace RCE/cred-theft (VS Code cliPath); `ADV-178` (med, dashboard) cache not cleared on logout; `ADV-129` (med, api-service) AI repair diff no compile validation + LLM-output stored-XSS candidate; `ADV-119` (med, dashboard) cross-tenant react-query cache leak on org-switch/logout; `ADV-80` (med) CLI SolidityDefend binary integrity verify *(severity disagreement: assessed HIGH vs filed MED — owner to decide)*; `ADV-74` (med) dev-tools credential hygiene + transport; `ADV-184` (low) CLI hygiene (keyfile TOCTOU, API key on argv, rich-markup); `ADV-179` (low, dashboard) unvalidated pattern href / checkout_url redirect / CSP; `ADV-120` (low, dashboard) unsafe href schemes, local-overlay CSP, optimistic tier defaults; `ADV-61` (low, dashboard) hardcoded scanner registry drift, Supabase token in sessionStorage; `ADV-98` (—, dashboard) client-side perf hotspots.

**I10 — Supply Chain & Dependencies** (12 tickets): `ADV-53` (high) dependency-confusion + slopsquat; `ADV-51` (high, intelligence-engine) ML/web CVE remediation (torch/transformers/fastapi); `ADV-50` (high) bump cryptography off 41.x (data-service); `ADV-49` (high, shared) hash-pin Python lockfiles for all 7 services; `ADV-174` (med, tool-integration) scanner images violate digest-pin/checksum standard; `ADV-173` (med) notification undeclared PyJWT on WS-auth path; `ADV-65`/`ADV-64`/`ADV-63` (med) dependency-surface reduction / version-drift+TS-lockfile / prohibited-abandoned packages; `ADV-177` (low) orchestration dead queue libs + slither drift; `ADV-176` (low, intelligence-engine) openai import undeclared; `ADV-175` (low, shared) Cairo enum member left despite no-Cairo policy.

**I11 — Config & Observability Hygiene** (8 tickets): `ADV-163` (med, data-service) cache DoS XFF bypass + unbounded memory; `ADV-153` (med, api-service) log redaction full wallet address (GDPR PII); `ADV-152` (med, api-service) verbose exception text to clients (R4-amplified +gcs/health sinks); `ADV-124` (med) harden internet-facing notification `/ws` (cap, rate-limit, Origin); `ADV-69` (med, api-service) prod config (Flower unauth API, docs/openapi exposure); `ADV-187` (low, api-service) catastrophic-regex ReDoS residual; `ADV-164` (low, data-service) unauth /docs+/info + uvicorn --reload; `ADV-203` (low, api-service) **[R4]** rate-limit `@limiter.limit` misordered above `@router` in 7 admin files + Solana verify/link.

**I12 — GDPR / Compliance** (4 tickets): `ADV-134` (high, api-service) AI consent/opt-out gate enforced only on scan path; `ADV-135` (med, api-service) AI data-lifecycle consent-revocation + copilot erasure gap; `ADV-103` (med, api-service) GDPR erasure leaves plaintext PII in 6 tables; `ADV-138` (—) **legal determination — route to owner/counsel, NOT engineering.**

**I13 — Misc / Hygiene** (38 tickets, the catch-all incl. WS-TEST behavioral-test guards). Highlights: **`ADV-99` (Urgent, api-service) contract/scan deletion hard-deletes soft-deleted vulns + ML corpus** — Urgent priority, likely deserves a pre-launch fix despite the Misc bucket (owner judgment); `ADV-131` (high) stale LLM model IDs in prod; `ADV-128` (high) economic-explainer prompt-injection un-fenced interpolation; `ADV-77` (high) dedup severity-flattening undercount; `ADV-75` (high) modern-DeFi coverage gap marketed as core; `ADV-43` (high) stale-scan sweeper timeout; **test guards `ADV-112`–`ADV-118`** (CI doesn't run behavioral tests — many "regression" tests grep source and PIN THE BUG); `ADV-91`–`ADV-94`/`ADV-96` perf (blocking LLM on event loop, N+1); `ADV-100`–`ADV-107`/`ADV-110` data-model/migration hygiene; `ADV-132`/`ADV-133` LLM model-ID SoT + change governance; `ADV-126` shared Rust vs Python-fallback divergence; `ADV-180` contract-parser stub; `ADV-33` (meta-ticket) Opus audit of 6 narrow-pass-excluded repos; `ADV-16`/`ADV-17` **[Done]**.

---

## 10. Recommended execution order (sprints)

1. **Sprint 0 (parallel) — I3 + I2.** Auth fail-closed + internal-service auth. Prerequisites: nothing is "fixed" if a deactivated user or an unauthenticated caller walks around the fix. Different surfaces → fully parallel.
2. **Sprint 1 — I1 (Scanner Trust Boundary).** Highest-impact chain (RCE via untrusted contract, forged clean badges, poisonable FP model). After Sprint 0 because callback-binding (ADV-158) and ML-admin-gate (ADV-42, blocks the FP-poisoning chain ADV-82) assume I2/I3 are solid.
3. **Sprint 2 (parallel with tail of S1) — I4 (Tenant Isolation).** User-facing REST authz/IDOR; can start once I3 lands.
4. **Sprint 3 — I5 (Money & Billing).** Depends on I3 (auth) + I4 (org/ownership model) — every quota/credit check keys off "who is this."
5. **Sprint 4 (parallel) — I6 (AI Cost) + I7 (Secrets at rest).** Independent; both reuse I3's fail-closed config patterns.
6. **Sprint 5 (continuous, parallel from S0) — I8 (Infra) + the 4 R4 launch-blocking HIGHs (ADV-192, 197, 198, 199).** Infra/docs/CI toolchain, minimal cross-dependency; each closes a credential-adjacent path before public traffic ramps.
7. **Post-launch (parallel by owner):** I10 supply-chain (can actually start anytime), I9 frontend, I11 config-hygiene (+ADV-203), I12 GDPR (needs legal for ADV-138; engineering halves after I3/I4), I13 misc (grab WS-TEST guards alongside the initiative they guard), I14/I15 remainders.

**Also weigh outside the strict buckets:** `ADV-99` (Urgent data-loss, in I13) and the two severity-disagreement flags (`ADV-170`, `ADV-80`) for the owner.

---

## 11. Cautions, gotchas & judgment calls

- **Verify before you fix (see §4).** The whole audit is static. For every I1/I2/I3 blocker, run the `VERIFY-…-playbook.md` step first, in-cluster, under real netpol + tokens. Don't ship a fix for something you haven't reproduced.
- **Dashboard manifest CI:** any change under `blocksecops-dashboard/k8s/**` must keep the local-overlay `newTag` == `package.json` version AND preserve trailing newlines, or CI fails. (Lint-only changes elsewhere are unaffected.)
- **Test guards pin bugs:** many existing "regression" tests source-grep or assert the *buggy* behavior (ADV-112–118). When you fix a bug, expect to fix its test too — and add a real behavioral test, since CI doesn't currently run behavioral tests.
- **ADV-36 nuance:** the AI invariant/exploit "quota race" is currently a *total bypass* because the `user_quotas` columns don't exist. The fix is to add the columns AND meter atomically (`FOR UPDATE` / reserve-before-LLM) — not just add a lock.
- **ADV-99 (Urgent) sits in I13 (Misc)** by taxonomy but its priority argues for a pre-launch fix — owner call.
- **Severity disagreements to resolve:** `ADV-170` (assessed HIGH, filed MED), `ADV-80` (assessed HIGH, filed MED).
- **ADV-199 / ADV-200 remediation includes git-history scrub + secret rotation** (leaked origin IP `34.149.16.104`, real TOTP secret) — editing the current file is not enough.
- **ADV-138 is legal, not engineering.** Don't scope it as a code fix.
- **Injection is CLEAN** (R3 exhaustive re-verify) — don't spend fix effort hunting SQLi/command/deser/SSRF/XXE; they held under adversarial re-check.
- **Billing core is hardened** (webhook sig-verify, event idempotency, server-side pricing, no mass-assignment) — the I5 tickets are about the *edges* (payment-status verification, quota/credit/referral races), not the core Stripe wiring.
- **Terraform drift:** prod kubectl is via Connect Gateway with no IP allowlist; watch for un-reconciled TF drift before any infra apply (I8).

---

## 12. Repo state at handoff (2026-07-12)

All 18 repos verified clean and synced to their remotes at handoff:
- **`blocksecops-api-service`** — fast-forwarded to `origin/main` (picked up the v0.46.8→0.46.9 version-bump merge, PR #392). In sync.
- **`blocksecops-dashboard`** — had 10 uncommitted lint-only changes (eslint `--fix` style: case-block braces, `no-control-regex` disables, a scoped `.eslintrc` override, an unused-import removal, a duplicate-interface removal, a regex-class simplification). Committed and **merged via PR #238** (`chore(lint): resolve eslint warnings…`); `main` synced, tree clean. No runtime change.
- **`blocksecops-cli`** — on branch `feat/initial-cli` (clean, synced) — expected, not on main.
- **All other 15 repos** — on `main`, clean, synced.

**Start here:** confirm Linear access, filter to `seq:sprint-0` (I3 + I2), pick the first ticket, run its verification step from `VERIFY-2026-07-06-launch-blocker-playbook.md` in-cluster, and only then design the fix — branch-first, no attribution, and gate push/PR/merge on the owner testing the live deploy.
