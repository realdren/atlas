# Atlas progress

## Done

- Phase 0 baseline complete (committed on `feat/phase-0`): read AGENTS.md, CONTRIBUTING.md, docs/ATLAS-DEV-GUIDE.md; `npm ci` + `npm test` ran (safety.test.mjs stops at Windows symlink EPERM — environmental, pre-existing).
- Phase 1 Step 1: Added `nvidia-nim` as a built-in custom server in `local.mjs`:
  - id: `nvidia-nim`, label: `NVIDIA NIM`, baseUrl: `https://integrate.api.nvidia.com/v1`, images: true
  - Added to `BUILT_IN` so it appears in the server list by default
  - No allowlist: any model NIM serves can be picked freely after adding the API key (deviates from guide's allowlist plan per user request)
- `test/local.test.mjs` updated: serverList assertions include `nvidia-nim`; added NIM-specific tests (id, label, baseUrl, images, serverList output, auto-rename on id collision)
- `test/local.test.mjs` passes standalone: "local: ok"
- Full `npm test`: all tests pass until same pre-existing safety.test.mjs symlink EPERM (Windows, no Developer Mode)

## In progress

- None. Phase 1 Step 1 ready to commit.

## Decisions

- No allowlist for NIM models — user selects freely after adding API key (deviates from guide's Phase 1 allowlist plan, per user instruction).
- `images: true` on NIM server so vision models are offered.
- `build.sh dev` not needed: no Rust or web files changed.
- Do not skip/disable/weaken the failing symlink test; it's environmental.

## Gotchas

- Windows PowerShell 5.1 rejects `npm ci && npm test` at parse time; use sequential commands.
- Cannot enable Windows Developer Mode (HKLM registry write denied).
- `npm test` stops at safety.test.mjs line 541 (symlink EPERM) — same as Phase 0 baseline.
