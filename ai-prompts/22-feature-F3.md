# 22 — Feature F3: checklist, deterministic score and review · SEO Snap

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `21-feature-F2.md`; evidence snapshots and the `evidence_fetched` state exist.
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` (§2 F3, state rules, SS-03), `docs/architecture/ARCHITECTURE.md`, `docs/architecture/adr/ADR-002-data.md`, `docs/architecture/adr/ADR-004-places-scoring.md`, `docs/engineering/TESTING_STRATEGY.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1, §S6, §S7), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 golden example (named in `_state/PROGRESS.md`) for structure; the F2 evidence service for how a service consumes a snapshot.
**Gate:** SS-03 closed, or assumptions A-08 (missing-data treatment, integer weights, total and coverage) and A-12 (draft → approved immutable versions) approved.
**Human inputs needed:** the checklist items, weights, rounding rule, missing-data labels and treatment (SS-03), and a hand-calculated expected score for at least one fixture with present and missing fields (SS-05).
**Produces:** checklist and checklist-item management, pure scoring function, score service, review action, handlers/pages, tests. No protected file changes.

## Role
You are a senior engineer on SEO Snap implementing a deterministic, versioned score where missing data is labelled and never silently guessed.

## Context
- Input: an evidence snapshot, a checklist version with weights and the missing-data rule. Output: `Score` with total, per-check results, weight/version and missing-data labels (`docs/product/PILOT_SPEC.md` F3).
- Only available evidence is scored. A missing field follows the SS-03 rule and is not a negative fact unless the approved rule says so.
- Weight or checklist edits create a new version and require re-score. Approved versions are immutable (A-12). Only an approved version can score.
- `Checklist(version,status,approvedBy)` and `ChecklistItem(field,weight,missingRule)`: operator read/write/approve; worker read only. A checklist item may reference only a field in the approved mask.
- Invalid weights/checklist or missing evidence leaves the report unscored and retryable. Empty state: no checklist or evidence shows no score and a configuration action.
- Unique: evidence snapshot + checklist version. Re-running the same pair returns the existing score (idempotent).
- Transitions in this stage: `evidence_fetched → scored` on score and `scored → reviewed` on operator review. The docs give the review action to no F-item (F3 only says "operator reviews"), so it is built here.
- Integer weights and totals; no floats (A-08). Display rounding is per SS-03.
- Cases: SS-F3-P, SS-F3-F, SS-V1, SS-V2, SS-V3, SS-V4, SS-S1 (worker cannot edit weights).

## Task
Implement: checklist create/edit-as-new-version/approve (operator only); pure `computeScore(snapshot, checklistVersion)` returning total, per-check results and missing labels using the approved treatment; `scoreEvidence(actor, snapshotId, checklistVersion)` that validates, computes, persists in a transaction, moves status and writes the audit entry, returning the existing score on a repeat; `reviewScore(actor, scoreId)` that moves `scored → reviewed` with a version guard; handlers and pages for the checklist editor, the score view with per-check results and missing labels, the review action and the empty and error states. A score never contains ranking claims.

## Process
1. **Explore (read-only):** read attached docs, the F1 and F2 code and the schema. Check what `Checklist` scoping means in `_state/SPEC-LOCK.md`.
2. **Plan:** at most 6 bullets. If SS-03 or the hand-calculated fixture is missing, ask and stop.
3. **Tests first:** failing tests named after case IDs. Unit: hand-calculated fixture with present and missing fields equals the expected total and per-check results (SS-F3-P, SS-V2); a missing field is excluded and labelled, not scored negative; changing one weight changes the total predictably; negative, non-integer or all-zero weights are rejected; item referencing an unapproved field is rejected; same input twice gives identical output. Integration: score persists with version and labels and status `scored`; a second run returns the same row (SS-V4); editing weights creates version 2, old score unchanged, new score needed; unapproved version cannot score; worker cannot edit weights or approve; cross-operator score denied; `reviewed` only from `scored` (SS-V1); re-fetch then score again (SS-V3). Show them fail.
4. **Implement:** smallest change that passes.
5. **Verify:** format, lint, typecheck, tests, audit.
6. **Self-review the diff:** list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: imitate F1/F2, scoring as a pure function with no database or clock access, domain words (`checklistItem`, `missingRule`, `perCheck`).
- Standards for this stage: `02-STANDARDS.md §S1` (operator-only checklist mutations, worker denial, ownership), `§S6` (unique evidence + checklist version, 409 for stale version, integers not floats), `§S7` (hand-calculated fixture, no expected value copied from the implementation).
- Do not build: ranking estimates, citation checks or cleanup, managed-SEO recommendations beyond checklist items, competitor comparison, AI-written advice, weights from the environment at runtime, branch or multi-checklist support, score history charts.
- No new dependencies unless `_state/PLAN.md` names them.
- Never edit, skip, delete or loosen an existing test.
- Expected values in tests come from the hand calculation in SS-05, written out in the test as arithmetic.
- Do not change protected files.

## Acceptance (done means)
- [ ] SS-F3-P and SS-V2: score and per-check results equal the hand-calculated values
- [ ] SS-F3-F: invalid weights or missing evidence leave the report unscored; missing fields are labelled, not guessed; worker cannot edit weights; cross-operator score denied
- [ ] SS-V4: same evidence + checklist version never duplicates a score
- [ ] SS-V3: new snapshot requires a new score; prior reports keep versions
- [ ] SS-V1: `evidence_fetched → scored → reviewed` legal, other jumps rejected
- [ ] Tests at unit and integration level, named after case IDs
- [ ] Format, lint, typecheck, tests, audit pass
- [ ] Standards checks: S1 worker-denial tests; S6 no floats
- [ ] Diff contains only this stage's work
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not loop, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs now covered, (4) new dependencies (should be "none"), (5) assumptions, (6) open questions, (7) **human review focus**: `computeScore`, rounding, missing-data rule, approval immutability. Then propose one Conventional Commit message (for example `feat(score): compute versioned checklist score`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
SS-03 is `OPEN` without an approved assumption, no hand-calculated fixture exists, weights could be non-integer, the owner wants a missing field counted as negative (needs written approval in `_state/SPEC-LOCK.md`), or `CHECKLIST_WEIGHTS` in the environment conflicts with database versions.
