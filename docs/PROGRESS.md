# Atlas progress

## Done

- Phase 0 baseline complete (committed on `feat/phase-0`): read AGENTS.md, CONTRIBUTING.md, docs/ATLAS-DEV-GUIDE.md; `npm ci` + `npm test` ran (safety.test.mjs stops at Windows symlink EPERM — environmental, pre-existing).
- Phase 1 complete (committed on `feat/models`): Added `nvidia-nim` as a built-in custom server in `local.mjs` (no allowlist, free model selection). OpenRouter verified already supported through gg-core.
- Phase 2 Step 2 (committed on `feat/rename-atlas`): Display strings — product name, window titles, README, onboarding text, rebrand.mjs changed from "Jarvis" to "Atlas".
- Phase 2 Step 3 (committed on `feat/rename-atlas`): Identifiers — tauri.conf.json identifier `com.erictech.jarvis` → `com.realdren.atlas`; secrets.mjs keychain service `com.erictech.jarvis` → `com.realdren.atlas`; hands/main.swift `secretService` `com.erictech.jarvis` → `com.realdren.atlas`; keychain label `Jarvis:` → `Atlas:`. Warning: saved keys will not be found under the old service and must be re-entered.
- Phase 2 Step 4 (committed on `feat/rename-atlas`): Data folder — datadir.mjs default data folder is now `~/Atlas`; extends migration to move `~/Jarvis` to `~/Atlas` (in addition to existing `~/Roamies` to `~/Jarvis`); never deletes the old folder. Added `PREVIOUS_ROOT_NAME = 'Jarvis'` constant. All test files referencing `~/Jarvis` data folder path updated to `~/Atlas`.

## In progress

- Phase 2 Step 5: Env vars (`JARVIS_DATA_DIR`, `JARVIS_AGENT`, `JARVIS_TRACE`): rename, keep reading old names as fallbacks.

## Decisions

- No allowlist for NIM models — user selects freely after adding API key (deviates from guide's allowlist plan per user request).
- Skipped Phase 1 curl validation against NIM (user chose option 2; needs NIM API key).
- Do not skip/disable/weaken the failing symlink test; it's environmental.

## Gotchas

- Windows PowerShell 5.1 rejects `npm ci && npm test` at parse time; use sequential commands.
- Cannot enable Windows Developer Mode (HKLM registry write denied).
- `npm test` stops at safety.test.mjs line 541 (symlink EPERM) — same as Phase 0 baseline.
- `./build.sh dev` cannot run: no bash in this PowerShell environment (Windows limitation). Needed when Rust or web files change.

## Phase 2 remaining steps

- Step 5: Env vars (JARVIS_DATA_DIR, JARVIS_AGENT, JARVIS_TRACE — rename, keep old as fallbacks)
- Step 6: File and folder names (git mv for showcase/jarvis/, Jarvis.entitlements, jarvis-* binaries, build.sh/bundle.sh/build.rs references; update get.sh/get.ps1/release.yml asset names)
- Step 7: System prompt/persona (sidekick.mjs stablePrompt — "calls himself Atlas")
- Step 8: Credits (add "Renamed Atlas and extended by realdren" next to existing credits)
- Step 9: Final check (grep for leftover "jarvis", confirm each remaining hit is intentional)
