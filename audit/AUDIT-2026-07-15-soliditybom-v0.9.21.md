# Security Audit — SolidityBOM v0.9.21 ship cycle

**Date**: 2026-07-15
**Scope**: PR #101 — partial-BOM recovery fixes (ADV-221, ADV-222) and the example SBOM viewer (ADV-223)
**Repo**: SolidityBOM
**Auditor**: ship-cycle Phase 2

## Summary

One finding, **BSO-SEC-058** (Medium), found and fixed before release. All other checks pass.

The change surface is a Rust CLI library plus a new static HTML viewer and its nginx image. There is no API service, database, or authenticated endpoint in this repo, so several standard checks are not applicable and are recorded as such rather than silently skipped.

## Findings

### BSO-SEC-058 — XSS in viewer stat tiles via unescaped SBOM values (Medium) — FIXED

**File**: `examples/sbom/viewer.html` (stat-tile renderer)
**Ticket**: ADV-224

The stat-tile renderer interpolated `t.v` into `innerHTML` without escaping. Two tiles (`solc`, `Licenses`) derive from SBOM fields (`solidity:compiler:version`, SPDX license id) rather than constants. Because the viewer loads arbitrary user-supplied CycloneDX JSON through its file picker, a hostile SBOM achieved script execution in the page origin.

**Verified exploitable**: an SBOM carrying `<img src=x onerror="document.title='XSS-FIRED'">` in `solidity:compiler:version` changed the rendered DOM title to `XSS-FIRED` against the vulnerable code.

**Fix**: escape by default; require an explicit `raw: true` opt-in for the one tile that intentionally carries markup.

```js
${t.raw ? t.v : esc(t.v)}
```

**Re-verified after fix**: title unchanged, value rendered as inert escaped text, no live `<img>` element in the DOM.

**Rated Medium, not High**: the page is a static localhost viewer with no cookies, credentials, session, or authenticated origin to exfiltrate, and it requires the user to open a hostile file. Not remotely triggerable. Never present in a release.

## Checklist

| # | Check | Result |
|---|-------|--------|
| 1 | Secrets — hardcoded tokens/passwords/keys; `.env` staged | PASS — none in diff; no secret-like files staged |
| 2 | Input validation | PASS — SBOM JSON parsed via `JSON.parse` in a try/catch; malformed input surfaces an error rather than throwing uncaught |
| 3 | Auth boundaries | N/A — no endpoints or routes in this repo |
| 4 | XSS / injection | **FAIL → FIXED** — BSO-SEC-058 above. All other `innerHTML` sinks (`drawBars`, legend, table rows, tabs, provenance, license sentence) audited and already escaping. Color values interpolate from the fixed `TYPE_COLOR` map, never attacker-controlled |
| 5 | Supply chain | PASS — no new crates; viewer has zero JS dependencies and loads nothing from a CDN |
| 6 | External URLs | PASS — the only `fetch()` targets same-origin relative paths (`./<name>.json`); no external hosts referenced |
| 7 | Consent gates (BSO-SEC-031/041) | N/A — no sub-processor or personal data handling |
| 8 | Inter-service auth (BSO-SEC-028) | N/A — no inter-service calls |
| 9 | Dynamic registry anti-pattern | PASS — no hardcoded scanner/model/provider list. The viewer's `FILES` array names the four committed example artifacts, not a platform registry, and unreadable entries are skipped |
| 10 | Container hardening | PASS — base pinned (`nginxinc/nginx-unprivileged:1.27-alpine`), runs as uid 101 non-root on unprivileged port 8080, serves static files only. Contains no scanner binary and executes no user input |
| 11 | Path traversal / shell injection (new Rust) | PASS — no `Command::new`, no `unsafe`, no new env reads. `resolve_local_imports` reads only `.sol` paths already inside the compile working set |

## Notes

- The new Rust import scanner (`extract_import_specifiers` / `resolve_local_imports`) reads project sources the user explicitly pointed the tool at, which the compiler already reads. No new trust boundary is crossed.
- The viewer image serves pre-generated JSON only; it neither builds nor runs the scanner. The root `Dockerfile` remains the CLI image.
