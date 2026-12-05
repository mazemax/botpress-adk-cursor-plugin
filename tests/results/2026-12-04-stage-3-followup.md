# Cursor Stage 3 follow-up validation — 2026-12-04

## Scope and provenance

- Previous runtime with recorded routing failure: `81213e091767b2d92beeb0cc26fcf897853bf37c`.
- Corrected runtime commit: `8991643d419197965600c12a0d54297abb03f866`.
- Host payload target: Cursor IDE on Windows x64; the local Cursor CLI reported `3.33.17`, but CLI behavior is not claimed.
- The corrected copied-directory payload contains 80 files and exactly six host skills, with manifest `skills: ./cursor/skills`.
- Installed payload SHA-256: `05f45a1ca0bb3e237f42ab5aeaf9354d3b94a147857d779d6770792a9018b97b`.
- The pre-update installation was backed up before replacement.

This is staged-payload evidence, not a completed real-host Stage 3 result. No `tested` compatibility row or Cursor CLI parity is claimed.

## Deterministic and provenance gates

- `npm run check` passed after the routing change: 7 test files and 23 tests.
- `npm run sync:verify` passed for all 78 upstream-tracked files.
- `npm audit` reported zero vulnerabilities.
- Generated Cursor skill drift checks passed for all 62 generated files.
- The official managed skill bodies and references remain unchanged; only distribution-owned routing descriptions differ.

## Routing change

The earlier untracked result `2026-10-25-cursor-ide-windows-81213e0.result.json` recorded:

- `adk-negative-near-neighbor` failed because the Dev Console question activated core `adk`.
- Only four of 54 activation cases ran.
- The profile was not clean and all command, workflow, comparison, safety, and lifecycle gates remained open.

The follow-up changes the core `adk` Cursor routing description to delegate ADK web UI navigation and page-selection questions to `adk-dev-console`. It also updates the generated payload and context baseline. Deterministic tests prove the overlay and payload content, not live model routing.

## Open gates

- The corrected payload was staged locally, but a clean Cursor IDE reload and focused routing result are not yet recorded in this PR.
- The complete 54-case activation and 22-case workflow inventories remain unexecuted at the corrected commit.
- No clean golden path, update, rollback, duplicate-install, or uninstall behavior result exists.
- Windows/macOS/Linux compatibility, exact-model coverage, external beta, and marketplace review remain unverified.

Stage 3 remains incomplete and the PR must not be described as behaviorally merge-ready under the repository's stated exit criteria.
