# Atlas progress

## Done

- Phase 0 baseline complete (committed on `feat/phase-0`): read AGENTS.md, CONTRIBUTING.md, docs/ATLAS-DEV-GUIDE.md; `npm ci` + `npm test` ran (safety.test.mjs stops at Windows symlink EPERM — environmental, pre-existing).
- Phase 1 complete (committed on `feat/models`): Added `nvidia-nim` as a built-in custom server in `local.mjs` (no allowlist, free model selection). OpenRouter verified already supported through gg-core.
- Phase 2 Step 2 (in progress): Display strings — product name, window titles, README, onboarding text, rebrand.mjs changed from "Jarvis" to "Atlas":
  - README.md: `<h1>Jarvis</h1>` → `<h1>Atlas</h1>`, "Talk to your computer like Jarvis." → "like Atlas.", "Jarvis reads your notes" → "Atlas reads your notes", alt texts, `docs/art/jarvis-orb.gif` alt text
  - panel/index.html: `<title>Jarvis</title>` → `<title>Atlas</title>`, `<h1 id="title">Jarvis</h1>` → `<h1 id="title">Atlas</h1>`, `aria-label="Quit Jarvis"` → `"Quit Atlas"`
  - onboarding/index.html: `<title>Welcome to Jarvis</title>` → `<title>Welcome to Atlas</title>`, `Hi, I'm JARVIS.` → `Hi, I'm ATLAS.`
  - onboarding.js: "Switch on Jarvis" → "Switch on Atlas", "Switch Jarvis on!" → "Switch Atlas on!", "Open Jarvis at login" → "Open Atlas at login", "in the Jarvis panel" → "in the Atlas panel" (x4), "open Jarvis again from your apps" → "open Atlas again", LOOKS label 'JARVIS' → 'ATLAS'
  - panel.js: update button texts ("Jarvis X is installed" → "Atlas X is installed", etc.), Quit button aria-labels, update available quip, "Remove X from Jarvis" → "from Atlas", wake word fallback 'Jarvis' → 'Atlas'
  - rebrand.mjs: sign-in page text "GG Coder → Jarvis" → "GG Coder → Atlas"
- No source code, safety rules, or dependencies changed.
- `npm test`: all tests pass until same pre-existing safety.test.mjs symlink EPERM (Windows, no Developer Mode).
- `./build.sh dev` not run: bash not available in this PowerShell environment (Windows limitation).

## In progress

- Phase 2 Step 2 nearly complete: ready to commit display string changes.

## Decisions

- No allowlist for NIM models — user selects freely after adding API key (deviates from guide's allowlist plan per user request).
- Skipped Phase 1 curl validation against NIM (user chose option 2; needs NIM API key).
- Look internal id 'jarvis' kept in onboarding.js LOOKS; only the display label changed to 'ATLAS'. Id changes come in later steps.
- Do not skip/disable/weaken the failing symlink test; it's environmental.

## Gotchas

- Windows PowerShell 5.1 rejects `npm ci && npm test` at parse time; use sequential commands.
- Cannot enable Windows Developer Mode (HKLM registry write denied).
- `npm test` stops at safety.test.mjs line 541 (symlink EPERM) — same as Phase 0 baseline.
- `./build.sh dev` cannot run: no bash in this environment.
