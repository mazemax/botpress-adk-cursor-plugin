# PRD and Implementation Plan — Botpress ADK Community for Cursor

**Repository:** `mazemax/botpress-adk-cursor-plugin`
**Host:** Cursor (IDE; CLI not claimed)
**Document date:** 2026-11-09
**Distribution version under test:** `1.0.0-rc.1`
**Upstream pin:** `botpress/skills` `v2.0.7` at `79abe10503bf6dc70486737c94159322e108e496`
**Status summary (updated 2026-12-05):** Stages 0–2 merged; Stage 3 in progress (PR #3 open, **not merged — locked decision 2026-12-05: merge only when each repo passes its own Stage 3 gate**); routing overlay fix applied at `8991643` and staged as an 80-file payload (SHA-256 `05f45a1c…`), pending clean-profile live verification.

---

## 1. Product Requirements Document

### 1.1 Objective

Deliver a production-grade, community-maintained Cursor plugin that packages the official Botpress ADK skills so Botpress developers get fast time-to-first-success, predictable skill activation, and honest, evidence-backed compatibility claims. The plugin must build `mazemax`'s credibility as a maintainer — not merely achieve a marketplace listing.

### 1.2 Target users

| User | Job to make easy |
|---|---|
| New Botpress ADK developer | Create and validate a first bot without learning plugin internals |
| Existing ADK developer | Debug, write evals, add integrations, build a frontend, or document a bot via natural-language activation and explicit `/adk-*` commands |
| Team maintainer | Assess trust, compatibility, updates, and support before adopting |
| Contributor | Report a misroute or packaging defect with reproduction evidence |

### 1.3 Functional requirements

- **FR-1.** Ship the six official skills verbatim: `adk`, `adk-debugger`, `adk-dev-console`, `adk-docs`, `adk-evals`, `adk-frontend` (62 skill-tree files) under `cursor/skills/`.
- **FR-2.** Generate all 12 official commands into Cursor's auto-discovered `commands/` directory with CI-enforced drift checks: `adk-build`, `adk-debug`, `adk-dev-console`, `adk-document`, `adk-eval`, `adk-explain`, `adk-frontend`, `adk-init`, `adk-integration`, `adk-ship`, `adk-test`, `adk-validate`.
- **FR-3.** Provide a `.cursor-plugin/plugin.json` manifest that passes Cursor's structural requirements.
- **FR-4.** Document a clean local-plugin install flow for release testing and the public Cursor Marketplace flow for users.
- **FR-5.** Publish a task-to-command quickstart, golden path, side-effect inventory, troubleshooting, and update/rollback/uninstall guidance.
- **FR-6.** Record provenance in `UPSTREAM.json` (repository, tag, commit SHA, inventory, license checksum, sync date).

### 1.4 Non-functional requirements

- **NFR-1. Provenance integrity.** Every synced upstream file must byte-match the pinned commit (`npm run sync:verify`).
- **NFR-2. Honest evidence.** No compatibility, behavior, or activation claim without a recorded live-host `.result.json` with host/version, OS, model, date, and package SHA. Structural checks are never presented as behavior results.
- **NFR-3. Routing correctness.** Explicit core `adk` prompts must activate core `adk`; Dev Console questions must activate `adk-dev-console`; non-Botpress prompts must activate nothing. A correct answer accompanied by the wrong skill activity is a **failure**.
- **NFR-4. Deterministic quality gates on every PR:** typecheck, command drift, repository validation, reference integrity, context-baseline measurement, behavior inventory validation, unit tests, upstream sync verification, audit.
- **NFR-5. Safety.** No test may deploy to production, mutate a real workspace, require a real PAT, or use customer data. `adk-ship`/deployment cases are preflight-only.

### 1.5 Explicit non-goals (locked decisions — do not revisit)

- No new doctor product, no Eval CI product/runner/Action, no MCP server, no agents, no hooks, no variables, no rewritten ADK knowledge base, no telemetry.
- No rules/agents files to force routing (violates official-content-only architecture).
- No disabling automatic core `adk` invocation (would break natural-language positives).
- No weakening the near-neighbor negative case, no substituting `/adk-dev-console` for skill routing fixes.
- `botpress/skills` is consumed read-only; no upstream Botpress PRs.

### 1.6 Success metrics (Stage 3 exit)

- 100% of expected components discoverable in a clean Cursor profile.
- 100% of explicit command smoke tests pass.
- All direct must-trigger and safety-critical negative cases pass.
- Near-neighbor and non-Botpress negative cases pass with **no forbidden skill activity**.
- Release thresholds per `wave-1-implementation-plan.md` §9 met, then tag an immutable release and submit to Cursor Marketplace.

---

## 2. Current progress (verified state as of 2026-11-09)

### 2.1 Completed

| Stage | Evidence |
|---|---|
| Stage 0 — Baseline | Upstream pinned at `79abe1050…` (v2.0.7); 6 skills / 62 files / 12 commands resolved; side-effect review published |
| Stage 1 — Foundation (PR #1 merged) | Manifest, attribution (`NOTICE.md`, MIT license with Botpress copyright), `UPSTREAM.json`, validation/support/security/release workflows, deterministic test suite |
| Stage 2 — Host-native DX (PR #2 merged at `4772f0a`) | 12 generated commands with drift checks; local-plugin install flow docs; command purpose/prerequisite/side-effect docs |

### 2.2 Stage 3 in progress (PR #3 open; branch head `19b0127` on `wave1/stage-3`; corrected runtime commit `8991643` "fix: delegate Cursor console navigation routing")

Deterministic pipeline passed after the routing change: 7 test files / 23 tests, 62 generated skill files, 12 commands, 78 upstream files verified, `npm audit` clean. Only distribution-owned routing descriptions differ from upstream; managed skill bodies and references are byte-identical.

**Routing fix applied (2026-12-04):** the core `adk` Cursor routing description now delegates ADK web UI navigation and page-selection questions to `adk-dev-console`. The corrected copied-directory payload contains 80 files, exactly six host skills, manifest `skills: ./cursor/skills`, SHA-256 `05f45a1ca0bb3e237f42ab5aeaf9354d3b94a147857d779d6770792a9018b97b`. The pre-update installation was backed up.

**Historical live result (Cursor `3.27.12`, Windows, model Auto, profile NOT clean) at `81213e0`:**
3/4 cases passed; `adk-negative-near-neighbor` **failed** (correct "Chat" answer but `Used adk`). Committed as `tests/results/2026-10-25-cursor-ide-windows-81213e0.result.json`.

**Open (as of 2026-12-05):** the corrected payload is staged but has **no clean-profile live verification** — the focused near-neighbor rerun plus full 54 activation / 22 workflow suites, golden path, and lifecycle runs at `8991643` are the immediate next work. No Cursor CLI claim is made.

### 2.3 Documentation state (2026-12-05)

- Evidence files committed: `tests/results/2026-10-25-cursor-ide-windows-81213e0.result.json` and `tests/results/2026-12-04-stage-3-followup.md` (`e9b29a4`, `19b0127`).
- Still to refresh after the clean-profile rerun: `docs/compatibility.md`, `docs/evaluation.md`, `docs/workflows.md`, `docs/quickstart.md`, activation/workflow READMEs, `ROADMAP.md` Stage 3 status. Partial evidence goes in results/narrative docs only — matrix rows are promoted only with full lifecycle evidence.

---

## 3. Remaining work — implementation plan

### Phase A — Evidence hygiene on `wave1/stage-3` (complete 2026-12-04)

Completed: historical result JSON committed; evidence and partial-behavior docs committed (`e9b29a4`, `19b0127`); `npm run check` + `sync:verify` green; PR #3 comment posted. Remaining doc refreshes listed in §2.3.

### Phase B — Clean-profile verification of the routing fix at `8991643` (current work)

1. Restore/verify the staged corrected payload (SHA-256 `05f45a1c…`, backup of the pre-update install exists in `live-validation/`), reload Cursor IDE on a **clean profile** with only this plugin.
2. Focused rerun: `adk-negative-near-neighbor`, `adk-dev-console-positive-explicit`, core `adk` positives, non-Botpress negative. Record exact backend model if the host exposes it.
3. If the near-neighbor case **passes** on the clean profile: proceed to Phase C and treat the 2026-10-25 failure as environment-contaminated history.
4. If it **still fails**: file a structured upstream issue against `botpress/skills` documenting the `adk`/`adk-dev-console` discovery-description overlap (open a tracking issue in this repo too); record the limitation in `docs/evaluation.md` with a published "known fail" baseline — acceptable for rc, gated for `v1.0.0` (locked decision 2026-12-05, same treatment as Copilot).

### Phase C — Lifecycle and compatibility evidence

8. Update flow: install from marketplace ref, trigger "Update available," verify new payload, **rollback**, and uninstall — recording each as a `.result.json`-class evidence entry.
9. Re-run all behavior cases (54 activation: 30 positive, 18 negative, 6 overlap; 22 workflow incl. 12 command, 3 comparison, 7 safety) against the clean profile; produce the with/without-plugin comparison baseline.
10. Promote `tests/compatibility/matrix.json` rows only when full evidence exists per row.

### Phase D — Release and submission (Stage 5)

11. Tag an immutable release (e.g. `v1.0.0`) from a fully green head; regenerate artifacts and checksums via `release.yml`.
12. Submit `https://github.com/mazemax/botpress-adk-cursor-plugin` to Cursor Marketplace; budget for manual initial review and per-update review; resolve reviewer findings without scope expansion.

### Phase E — Operate (Stage 6) and Stage 4 external beta

13. Recruit at least one external Botpress developer; measure quickstart completion, time to first success, routing mistakes, update/uninstall outcomes. Keep `1.0.0-rc.x` status if external validation is unavailable.
14. Stand up triage: issue templates exist; define response SLA; monitor upstream syncs (`sync-upstream.yml` opens PRs only).

### Ordering and dependencies

Phase A → B (blocker investigation gates full Stage 3 exit) → C (requires B outcomes) → D (requires C and owner authorization) → E (continuous).

---

## 4. Risks and open questions

| Risk / question | Impact | Mitigation |
|---|---|---|
| Near-neighbor routing may be host-side model behavior, not fixable via packaging | Stage 3 exit blocked | Document honestly; publish baseline; track upstream issue |
| Exact backend model unavailable under Auto routing | Compatibility evidence incomplete | Record exposed fields only; never infer |
| Non-clean validation profile | Evidence quality reduced | Re-run on clean profile before matrix promotion |
| ADK CLI unavailable on this machine | CLI workflow cases blocked | Mark blocked, not passed; validate on a machine with ADK CLI |
| PR #3 merge authorization | Required to close Stage 3 | Await explicit owner instruction |

## 5. Assumptions

- The near-neighbor case remains a hard gate; a documented "known fail with tracking issue" is acceptable for an rc, not for `v1.0.0`.
- Marketplace submission happens only after a tagged, fully evidenced release.
- This document is maintainer planning material, not a product claim; it carries no behavior-evidence weight.
