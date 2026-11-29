# Atlas progress

## Done

- Phase 0 baseline complete (committed on `feat/phase-0`): read AGENTS.md, CONTRIBUTING.md, docs/ATLAS-DEV-GUIDE.md; `npm ci` + `npm test` ran (safety.test.mjs stops at Windows symlink EPERM — environmental, pre-existing).
- Phase 1 complete (committed on `feat/models`): Added `nvidia-nim` as a built-in custom server in `local.mjs` (no allowlist, free model selection). OpenRouter verified already supported through gg-core.
- Phase 2 complete (committed on `feat/rename-atlas`), 9 steps:
  - Step 1: Inventory — listed every "jarvis" occurrence grouped by kind, no changes
  - Step 2: Display strings — product name, window titles, README, onboarding text, rebrand.mjs → Atlas
  - Step 3: Identifiers — tauri.conf.json identifier `com.erictech.jarvis` → `com.realdren.atlas`; secrets.mjs keychain service → `com.realdren.atlas`; hands/main.swift `secretService` → `com.realdren.atlas`; keychain label `Jarvis:` → `Atlas:`
  - Step 4: Data folder — `~/Jarvis` → `~/Atlas`; migration extends Roamies→Jarvis→Atlas; never deletes old folder
  - Step 5: Env vars — `ATLAS_DATA_DIR`, `ATLAS_AGENT`, `ATLAS_TRACE` read first, old names as fallbacks
  - Step 6: File and folder names — `git mv showcase/jarvis/` → `showcase/atlas/`, `Jarvis.entitlements` → `Atlas.entitlements`, binaries `jarvis-*` → `atlas-*`, build.sh/bundle.sh/build.rs refs, get.sh/get.ps1/release.yml asset names, Cargo.toml names
  - Step 7: System prompt/persona — sidekick.mjs stablePrompt: "You live in Atlas", "this is Atlas", "Questions about Atlas itself", "Atlas's own code"
  - Step 8: Credits — added "Renamed Atlas and extended by realdren" next to existing credits; all existing credits kept
  - Step 9: Final check — CI and release.yml binary names updated to `atlas-*`; remaining "jarvis" hits are intentional (upstream URLs, certificate names, `window.Jarvis` JS API, font names, look IDs, slide content)

## In progress

- None. Phase 2 complete.

## Decisions

- No allowlist for NIM models — user selects freely after adding API key (deviates from guide's allowlist plan per user request).
- Skipped Phase 1 curl validation against NIM (user chose option 2; needs NIM API key).
- Do not skip/disable/weaken the failing symlink test; it's environmental.
- Remaining "jarvis" occurrences are intentional: upstream repo URLs, "Jarvis Self-Signed" certificate identity, `window.Jarvis` JS API namespace, "Jarvis Arabic" font, look ID 'jarvis', slide presentation content about the original Jarvis.

## Gotchas

- Windows PowerShell 5.1 rejects `npm ci && npm test` at parse time; use sequential commands.
- Cannot enable Windows Developer Mode (HKLM registry write denied).
- `npm test` stops at safety.test.mjs line 541 (symlink EPERM) — same as Phase 0 baseline.
- `./build.sh dev` cannot run: no bash in this PowerShell environment (Windows limitation).

## Phase 3 (next)

- Updater off or pointed at your repo, install scripts pointing at your repo, CI green, then a tag.
- Repo URL in get.sh/get.ps1/README still points to EricTechPro/jarvis (Phase 3: point to your repo)
