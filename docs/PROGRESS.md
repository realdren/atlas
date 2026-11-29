# Atlas progress

## Done

- Read `AGENTS.md`, `CONTRIBUTING.md`, and `docs/ATLAS-DEV-GUIDE.md` in full.
- Created and switched to `feat/phase-0`; configured `core.hooksPath` as `.githooks`.
- Phase 0 dependency install: `npm ci` succeeded on the second attempt (302 packages added, 303 audited).
- Phase 0 test run: `npm test` executed fully. All test files before `safety.test.mjs` passed, and the safety-file/command/MCP/skills/data-folder subtests inside `safety.test.mjs` passed. The suite stops at `safety.test.mjs` line 541 with `EPERM: operation not permitted, symlink` — a Windows symlink-permission issue (Developer Mode not enabled, no symlink privilege). Remaining test files after `safety.test.mjs` did not run.
- No source code, tests, safety rules, dependencies, Rust files, or web files were changed. Phase 0 made no code changes as required.

## In progress

- None. Phase 0 baseline is complete; the symlink test failure is environmental and pre-existing.

## Decisions

- Do not skip, disable, or weaken the failing symlink test; fix the test environment instead.
- No `build.sh dev` run was needed because no Rust or web files changed.
- Commit `docs/PROGRESS.md` on `feat/phase-0` to close out Phase 0, then proceed to Phase 1 (models).

## Gotchas

- Windows PowerShell 5.1 rejected `npm ci && npm test` at parse time. Use sequential commands instead.
- The first `npm ci` attempt failed with `ECONNRESET` and temporary `EPERM` cleanup warnings; the retry succeeded.
- `npm ci` reported 4 moderate-severity audit findings and 7 packages with install scripts not covered by `allowScripts`. No dependency or audit-fix changes were made.
- Earlier symlink cases reported `symlink cases skipped: EPERM`; the later read-only-folder test does not skip its symlink setup and therefore stops the suite on this machine.
- Cannot enable Windows Developer Mode (HKLM registry write denied) from this session.
