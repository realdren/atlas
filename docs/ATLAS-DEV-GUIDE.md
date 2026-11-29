# Atlas dev guide (for humans and coding agents)

Atlas is a fork of Jarvis (EricTechPro/jarvis, based on Roamies by Ken Kai). Read `AGENTS.md` first: it has the
architecture, commands, commit format and safety rules. This guide adds the working method for vibe coding with
OpenCode or Claude Code, and the plan for this fork's changes.

Put this file at `docs/ATLAS-DEV-GUIDE.md`. OpenCode reads `AGENTS.md` by itself. Claude Code reads `CLAUDE.md`,
so keep the two-line `CLAUDE.md` at the repo root (it imports `AGENTS.md` and this guide).

## 1. One-time setup

```bash
git clone https://github.com/realdren/<repo>.git && cd <repo>
git remote add upstream https://github.com/EricTechPro/jarvis.git
git config core.hooksPath .githooks          # rejects bad commit subjects
cd showcase/tauri && (cd sidecar && npm ci && npm test)   # baseline: must pass BEFORE any change
```

Start the agent from the repo root, on a branch per task: `git checkout -b feat/<task>`.
Linux needs the Tauri prerequisites, Rust and Node 22+ (see CONTRIBUTING.md).

## 2. Hard rules for the agent

1. Never commit secrets: API keys, `~/.gg/auth.json`, `secrets.json`, `.env`. Provider keys live in the secret store
   (`sidecar/secrets.mjs`), never in `settings.json` or source.
2. Every tool that touches files, commands, URLs or other apps goes through `sidecar/safety.mjs`. Any rule change
   needs a new case in `test/safety.test.mjs`.
3. Do not edit the updater key, `plugins.updater.pubkey`, `release.yml` or `update-feed.yml` unless the task says so.
4. Do not edit `LICENSE`, `THIRD_PARTY_NOTICES.md` or the credits (Roamies, Ken Kai, gg-framework, Eric Tech).
   Add a line for Atlas changes; never remove existing ones. License is AGPL-3.0.
5. Never run a blind find-and-replace on "jarvis". Credit links and migration code legitimately contain it.
6. Do not touch `sidecar/beats/*.pcm` or the art files. Change dependencies only with npm (exact pinned versions,
   keep `package-lock.json` in step) and only when asked.
7. Commit format is enforced: `<emoji> [type] scope: subject`, for example
   `🔧 [chore] rename: product name to Atlas`. Never use `--no-verify`.
8. One task per branch and per session. Keep diffs small. No drive-by refactors.
9. Before saying a task is done: `cd showcase/tauri/sidecar && npm test` passes, and `./build.sh dev` builds if
   Rust or web files changed. Run `shellcheck` on any shell script you edit.
10. Do not run the app against real accounts or click around the user's desktop to "test". Use the tests.

## 3. The loop (use it for every task)

1. **Plan first.** Ask for a plan with no edits: files to change, tests to add, risks. Read it. Correct it.
2. **Implement in small steps.** One concern at a time, tests alongside.
3. **Run the checks** yourself, then have the agent run them again and paste the result.
4. **Review the diff** (`git diff`) before committing. Look for secrets and leftover debug code:
   `git diff --staged | grep -n -i "nvapi-\|sk-or-\|sk-ant\|apikey"`.
5. **Commit** with the required subject, then start a fresh session for the next task.

Keep a progress file the agent updates (`docs/PROGRESS.md`: done, in progress, decisions, gotchas) and tell each new
session to read it. This is what keeps long vibe-coding runs from drifting.

## 4. Plan for this fork, in order

### Phase 0: baseline
Prompt: "Read AGENTS.md and docs/ATLAS-DEV-GUIDE.md. Run npm ci and npm test in showcase/tauri/sidecar and report the
result. Make no changes."

### Phase 1: models (OpenRouter and NVIDIA NIM)
- OpenRouter is already supported through `@kenkaiiii/gg-core` (key card in `providers.mjs`, model list in
  `catalogs.mjs`). Do not write a new provider. Just add a key in the app and pick a vision-capable model.
- NIM: add it as a custom server in the app (`local.mjs`: base URL `https://integrate.api.nvidia.com/v1`, key `nvapi-...`).
  The "its models can see images" switch applies to every model on that server, and NIM lists many text-only models.
- Optional code task, prompt: "Plan a change to sidecar/local.mjs so a custom server named nvidia-nim only exposes an
  allowlist of model ids I give you. Follow the existing style, add tests in test/local.test.mjs, and do not change
  behavior for Ollama, LM Studio or other servers."
- Before trusting any model, test it by hand (chat, tool call, image, 32k+ context) with curl against the provider.

### Phase 2: rename to Atlas, in separate commits, build and test after each
1. Inventory: "List every occurrence of 'jarvis' grouped by kind (display text, identifiers, paths, env vars, file names,
   credits, URLs). Change nothing."
2. Display strings: product name, window titles, README, onboarding text, `rebrand.mjs`.
3. Identifiers: `tauri.conf.json` identifier (`com.realdren.atlas`), `secrets.mjs` keychain service. Warn that saved keys
   will not be found afterwards and must be re-entered.
4. Data folder: `~/Jarvis` becomes `~/Atlas`. Extend the existing migration in `datadir.mjs` (it already moves
   Roamies to Jarvis) and add cases to `test/datadir.test.mjs`. Never delete the old folder.
5. Env vars (`JARVIS_DATA_DIR`, `JARVIS_AGENT`, `JARVIS_TRACE`): rename, and keep reading the old names as fallbacks.
6. File and folder names: `git mv` for `showcase/jarvis/`, `Jarvis.entitlements`, binaries named `jarvis-*`, and the
   `build.sh`, `bundle.sh` and `build.rs` references. Update `get.sh`, `get.ps1` and `release.yml` asset names together.
7. The assistant's own system prompt and persona, so he calls himself Atlas.
8. Credits: add "Renamed Atlas and extended by realdren" next to the existing credits.
9. Final check: grep for leftover "jarvis" and confirm each remaining hit is intentional.

### Phase 3: release plumbing
Updater off or pointed at your repo, install scripts pointing at your repo, CI green, then a tag.

## 5. Platform notes

- Linux is beta. There is no "hands" helper on Linux (only the voice helper), so features that click or type in other
  apps are likely unavailable there. Check `src-tauri/src/linux.rs` and `AGENTS.md` before promising a feature.
- Windows and macOS have the hands helpers (`hands-win`, `hands/main.swift`). Do not change them without tests.
- Debug aids: `JARVIS_TRACE=1` (overlay click areas) and `JARVIS_TEST_AUDIO=<wav>` in debug builds. These get renamed
  in Phase 2, step 5.

## 6. When the agent goes wrong

- Stuck or looping: stop, `git diff`, and either `git checkout -- .` to discard or `git stash` to keep.
- Tests fail after a big change: revert to the last good commit, redo it in smaller steps.
- It invents files or APIs: tell it to read the file first, and ask for the file path and line it relied on.
- It wants to disable a test or the safety checks: refuse; fix the cause.
