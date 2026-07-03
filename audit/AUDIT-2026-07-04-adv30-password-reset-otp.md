# Security Audit — Password-Reset OTP Flow (ADV-30)

- **Date:** 2026-07-04
- **Scope:** `blocksecops-dashboard` branch `fix/adv-30-password-reset-otp` vs `main` — replaces the magic-link recovery flow with a typed 6-digit OTP (`verifyOtp` → `updateUser` → `signOut(others)`). Diff obtained via `git diff main...fix/adv-30-password-reset-otp`.
- **Linear:** ADV-30
- **Result:** PASS (no FAIL, no blocking WARN). No new BSO-SEC finding minted.

## Changed surface

| File | Change |
|---|---|
| `src/pages/ResetPassword.tsx` | Removes URL-hash / `PASSWORD_RECOVERY`-event flow; adds email + 6-digit code + password + confirm form; `verifyOtp({type:'recovery'})` then `updateUser` then `signOut({scope:'others'})` |
| `src/pages/ForgotPassword.tsx` | Copy change (link → code); adds "Enter reset code" link to `/reset-password` with `state={{ email }}` |
| `supabase/templates/recovery.html` | Replaces `{{ .ConfirmationURL }}` button with `{{ .Token }}` code display |
| `src/test/setup.ts` | Adds in-memory `Storage` polyfill + per-test clear (unrelated test-infra fix) |
| `tests/pages/ResetPassword.test.tsx` | Rewrites suite for the OTP flow (verify/update/signout ordering, negative cases) |
| `tests/pages/ForgotPassword.test.tsx` | Button-label assertions updated (link → code) |
| `package.json` | Version bump `0.55.6` → `0.55.7` |
| `k8s/overlays/gcp/kustomization.yaml`, `k8s/overlays/local/*.yaml` | Image `newTag` / `app.kubernetes.io/version` bump to `0.55.7`; trailing-newline normalization |

## Findings by checklist item

1. **Secrets** — PASS. No hardcoded secrets, tokens, passwords, or API keys in the diff. `recovery.html` contains only the Supabase server-side placeholder `{{ .Token }}`, never a literal code. `src/test/setup.ts:16` stubs `VITE_SUPABASE_ANON_KEY` with an obviously-fake JWT (`...test-anon-key`) — a test double, not a real key. The `StrongPass123` string in `tests/pages/ResetPassword.test.tsx` is a unit-test fixture password, not a live credential. The pre-existing `pk_test_` Stripe publishable key in `k8s/overlays/local/configmap-patch.yaml` is unchanged by this diff (only its trailing newline moved) and is a publishable (non-secret) key by design.
2. **Input validation** — PASS. All four inputs are validated in `validateForm()` before any network call: email regex `^[^\s@]+@[^\s@]+\.[^\s@]+$` (`ResetPassword.tsx:47`), code `^\d{6}$` (`ResetPassword.tsx:53`), password length ≥ 8 plus upper/lower/digit complexity (`ResetPassword.tsx:59-61`), and confirm-mismatch (`ResetPassword.tsx:67`). The code field additionally strips non-digits and caps length at 6 on input (`ResetPassword.tsx:133-134`, `handleFieldChange` `case 'code'`). `handleSubmit` returns early if `validateForm()` fails, so a weak/incomplete input never reaches `verifyOtp` (confirmed by the negative-path tests).
3. **Auth boundaries (OWASP ASVS 3.3.1)** — PASS. Ordering is correct and enforced: `verifyOtp({email, token, type:'recovery'})` (`ResetPassword.tsx:88`) runs first; on `verifyError` the handler sets an error and `return`s **before** `updateUser`, so the password is only changed after the emailed code is server-validated (test `shows an invalid-code error and does NOT update the password when verifyOtp fails` asserts `updateUser` and `signOut` are never called). `updateUser({password})` (`ResetPassword.tsx:103`) is followed by `signOut({scope:'others'})` (`ResetPassword.tsx:114`), invalidating all other sessions while keeping the current one for the success screen — satisfying ASVS 3.3.1. Possession of the emailed OTP is the sole proof of email ownership; no pre-existing session is trusted (an improvement over the old event-gated flow, which unlocked on any consumed recovery token in the URL hash).
4. **XSS / injection** — PASS. All dynamic values in `ResetPassword.tsx` / `ForgotPassword.tsx` render through JSX auto-escaping expressions (`{email}`, `{validationErrors.*}`, `{envConfig.appName}`); no `dangerouslySetInnerHTML`, `innerHTML`, `eval`, or `new Function` is introduced. `recovery.html` uses Supabase's Go server-side templating token `{{ .Token }}` — a platform-generated numeric OTP, not user-controlled data, rendered by Supabase before send; there is no client-side interpolation path an attacker could inject into.
5. **Error handling / enumeration** — PASS. The request side (`ForgotPassword.resetPasswordForEmail`) returns success regardless of whether the address exists (Supabase behavior; no existence oracle). The reset side uses a single generic message — "That code is invalid or has expired. Request a new code and try again." (`ResetPassword.tsx:97-99`) — for any `verifyOtp` failure, so it does not distinguish "no such email" from "wrong code" from "expired code." The `catch` surfaces `err.message` from `updateUser` (`ResetPassword.tsx:123`), which is reached only after a successful OTP verification and carries no stack trace or internal detail. Minor note (not a finding): the surfaced provider message is generic; no info-disclosure observed.
6. **Logging** — PASS. No `console.*` / logging calls anywhere in the changed pages. The 6-digit code, password, confirm value, and session token are never written to `console`, `localStorage`, or `sessionStorage` by this diff.
7. **Redirects** — PASS. `ForgotPassword.tsx:39` sets `redirectTo: `${window.location.origin}/reset-password`` — the origin is the browser's own current origin (not attacker-controllable via query/state) and the path suffix is a hardcoded literal. No user-supplied value flows into `redirectTo`. Supabase additionally enforces its `uri_allow_list` server-side (BSO-SEC-021 precedent), so any tampered origin would be rejected. No open-redirect vector.
8. **Supply chain** — PASS. `package.json` diff is a single-line version bump (`0.55.6` → `0.55.7`); no `dependencies` / `devDependencies` added, removed, or changed. No new `npm`/lockfile entries. Kustomize overlays carry the matching `newTag`/`version` bump only.

## Exposure delta

Net **reduction** in attack surface. The typed-OTP model removes the email-scanner/prefetch consumption problem of the old magic link and, more importantly, no longer grants the reset form to any already-authenticated session landing on `/reset-password` — possession of the emailed code is now the required proof. Global `signOut({scope:'others'})` on every successful reset evicts any attacker session established via a compromised old credential.

## Out of scope (unchanged / pre-existing)

- Supabase project config (Resend SMTP, `uri_allow_list`, OTP TTL, `password_min_length`) — managed outside this diff; verified live under the 2026-06-21 hardening audit and unchanged here.
- `VITE_STRIPE_PUBLISHABLE_KEY` in `k8s/overlays/local/configmap-patch.yaml` — pre-existing publishable key, only a trailing-newline move in this diff.
- `src/test/setup.ts` Storage polyfill — test-infrastructure fix bundled with this branch; no runtime/security surface.

## BSO-SEC sequence

No new findings discovered. Next available finding ID remains **BSO-SEC-057** (unconsumed; last minted was BSO-SEC-056, credential exposure public mirror, 2026-06-21).
