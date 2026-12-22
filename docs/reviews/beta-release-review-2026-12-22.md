# Beta → Main Release Review — 2026-12-22

## 🚦 Verdict: **GO on the code, but hold the merge until the logger firmware is ready**
No Critical, High or Medium findings, so nothing in the app blocks the release (blockers: **0**). The recommendation to hold is about timing: this release is one feature, and no released firmware supports it.

**PR:** #458 (`BETA` → `main`) · **Release:** v5.1.0 · **Since:** 5.0.0 (merged 2026-10-04, never tagged)
**Run:** multi-agent (4 finders covering the seven dimensions, one adversarial verifier per finder) · **Diff:** 23 files, 5 commits + 1 merge
**Excluded:** node_modules, dist, generated supabase client, lockfile line-noise

### Firmware status

- The logger side of plan 0031 (firmware plan 0019) exists only on the unmerged DovesDataLogger branch `claude/project-thread-5cf43q`. Firmware v4.2.0 (2026-12-15), `master` and `BETA` do not contain it.
- That branch conflicts with firmware `BETA` in `BirdsEye/settings.h` and `CHANGELOG.md`.
- The app and that branch match: tokens, HMAC construction, timeouts, lockout, session-ending notices and PIN rules. Both golden vectors were recomputed independently, and the firmware host tests pass.
- With released firmware the app falls back to the old behaviour about 2 s slower, on every connect. This was traced through the code for firmware v2.0.0 to v4.2.0.
- **Nothing was tested on a real logger.** Plan 0031 lists the hardware check as outstanding.

### Release contract checklist
| Gate | Status |
|------|--------|
| Coach on production npm (both package.json + vite.config.ts) | ✅ already production; pinned to exactly `0.5.0`, not `~0.5.0`, same as `main` |
| `package.json` version == topmost CHANGELOG heading | ✅ once #457 merges |
| CHANGELOG heading dated | ✅ once #457 merges; re-date if the release waits |
| CHANGELOG complete vs commits | ✅ |
| No beta/preview-only config leaked | ✅ |
| Lint / typecheck / test / build | ✅ run locally on #457 (3300 tests) |

## Summary

| Severity | Count |
|----------|-------|
| Critical | 0 |
| High     | 0 |
| Medium   | 0 |
| Low      | 3 |

## Findings

### [Low] UI-1 — PIN description assumes unreleased firmware
- **Location:** `src/lib/deviceSettingsSchema.ts:162`, `src/locales/en/drawer.json:542`
- **Impact:** owners on v4.2.0 were pointed at a Transfer → PIN page they don't have. The "dropped the connection" message likewise sends them to the main menu, where older firmware doesn't advertise.
- **Status:** description fixed in #457. The message is **not** changed; it only shows if an older logger drops during the first seconds of connecting.

### [Low] I18N-1 — Ungrammatical pt-BR disconnect message
- **Location:** `src/locales/pt-BR/drawer.json:543`
- **Status:** fixed in #457.

### [Low] DOC-1 — Wire spec gaps
- **Location:** `docs/ble-protocol.md:213`, `:411`
- **Impact:** the PIN-learning sentence sat under `AUTH:BUSY` instead of `PINGET`, `remote_transfer` was missing from the settings table, and the 5 s advertising pause after `AUTH:TIMEOUT` was undocumented.
- **Status:** fixed in #457.

## Must-fix before merge

None in the app code. #457 must merge into `BETA` first.

## Notes for the firmware branch (not app issues)

- The idle timer refreshes only on requests, so a download longer than 10 minutes would end in `AUTH:IDLE` and a reboot (`BirdsEye/bluetooth.ino:646`, `:1200`). The web app stops at 5 minutes, so it can't hit this; another client could.
- Debug builds still print a new PIN to serial on `SSET:bluetooth_pin` (`BirdsEye/bluetooth.ino:706`, `:1444`). Both traces predate the branch and are off by default.

## What was not covered

- Real hardware, a real BLE link, and the PIN dialog in a running browser.
- The native app's own implementation of the handshake, which lives in another repo.
- Whether the browser's reconnect waits out the logger's 5 s advertising pause.
- No automated test covers the reconnect cap, a wrong PIN after a reconnect, or the Device tab filling in the stored PIN.
