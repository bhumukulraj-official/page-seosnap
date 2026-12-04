# 54 — Concurrency, idempotency and resilience tests · SEO Snap

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `51-integration-tests.md`; `35` (worker) implemented.
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md` (state flow, invariants), `docs/architecture/INTEGRATION_CONTRACT.md` (idempotency, failure, retry), `docs/product/PILOT_SPEC.md` (state and action rules), `docs/operations/DEPLOYMENT.md` (incident runbook), `docs/engineering/TESTING_STRATEGY.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S5, §S6, §S7), `_state/PLAN.md`
**Anchor:** the worker tests from `35` and the integration harness from `51`.
**Gate:** none
**Human inputs needed:** none.
**Produces:** race, replay and failure tests with a deterministic clock and ID source. No production code, no protected file changes.

## Role
You are a reliability-focused test engineer on SEO Snap proving that repeated, concurrent and failing operations never duplicate or corrupt evidence, scores or reports.

## Context
- The docs name these rules: re-running the same evidence + checklist version does not duplicate scores or reports; re-fetching the same business and mask creates a new snapshot and requires re-score; prior reports keep their evidence and checklist versions; failed provider or PDF actions preserve retryable state and visible evidence; stale versions and invalid transitions are rejected (`docs/architecture/ARCHITECTURE.md`).
- Idempotency bases: business + Place ID + field mask + fetch version; evidence + checklist version; score + template version.
- Provider timeout, quota and key problems pause work, preserve queued work and replay idempotently (`docs/operations/DEPLOYMENT.md`).
- Worker crash is recovered by a visibility timeout (`35`).
- Cases: SS-V1, SS-V3, SS-V4, SS-F2-F, SS-F4-F.
- Determinism: injected clock, ID generator and randomness; no sleeps; concurrency created with explicit barriers or parallel promises, not timing guesses.

## Task
Write these tests on the real database: **Double submit:** two simultaneous fetches with the same idempotency key yield one snapshot; two with different keys yield versions 1 and 2 without a gap or collision. **Double score:** concurrent score requests for one evidence + checklist version yield one score. **Double export:** concurrent exports of one reviewed score yield one report and one file. **Stale write:** two operator tabs review or edit with an old version; the second gets 409 and no change. **Replay:** replaying a processed job after a crash adds nothing. **Provider timeout then recovery:** timeout leaves `input_ready` and a retryable state, a later success creates one snapshot and the retry used the same mask. **Checklist change race:** approving a new checklist version while a score runs does not mix versions. **PDF failure mid-flight:** renderer fails after storage write; retry yields one report and no orphan file, or the orphan is removed. **Pause:** budget reached stops claiming, resume continues, nothing duplicated. **State machine property test:** random interleavings of fetch, score, review, export, re-fetch never leave an illegal status or a report that points at a later evidence version than its score.

## Process
1. **Explore (read-only):** read the docs, the services and `35`'s tests. List each documented invariant.
2. **Plan:** at most 6 bullets: scenarios, how concurrency is forced, risks. Ask if an invariant is ambiguous (for example re-fetch from `exported`).
3. **Tests first:** write each test and run it. A failure is a defect: report it, do not patch production code.
4. **Implement:** tests, barriers, fixtures only.
5. **Verify:** format, lint, typecheck, the full suite five times in a loop (to expose flakiness), audit.
6. **Self-review the diff:** keep to *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: explicit barriers instead of sleeps, one scenario per test, readable failure messages.
- Standards for this stage: `02-STANDARDS.md §S7` (deterministic, flaky means bug), `§S6` (idempotency, version guard, 409), `§S5` (retry with backoff and cap, no false success).
- Do not build: production fixes, a chaos framework, network fault injection against real services, load generators.
- No new dependencies unless `_state/PLAN.md` names them.
- Anti-cheating: no hard-coded expected values lifted from the implementation, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowing exceptions to get green, no deleted tests or reduced assertion counts. Assert behaviour, not implementation details.
- Never edit, skip, delete or loosen an existing test.
- A flaky test is fixed or quarantined with an issue ID and owner, never silently skipped.

## Acceptance (done means)
- [ ] SS-V4: no duplicate snapshot, score, report or file under concurrent and replayed calls
- [ ] SS-V3: re-fetch versions are gapless and prior reports keep their versions
- [ ] SS-V1: random interleavings never reach an illegal state
- [ ] SS-F2-F and SS-F4-F: failure then retry yields exactly one result
- [ ] Suite passes five consecutive runs
- [ ] Format, lint, typecheck, tests, audit pass
- [ ] Standards checks: S7 determinism, S6 stale write returns 409
- [ ] Diff contains only tests and helpers
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not loop, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, including the five-run loop, (3) case IDs now covered, (4) new dependencies, (5) assumptions, (6) defects found, (7) **human review focus**: barrier logic, any quarantined test, invariants asserted. Then propose one Conventional Commit message (for example `test: add concurrency and replay tests`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
An invariant is not defined by the docs (re-fetch from `reviewed` or `exported`, orphan file policy), a test is flaky and the cause is unclear, or a defect needs a production change.
