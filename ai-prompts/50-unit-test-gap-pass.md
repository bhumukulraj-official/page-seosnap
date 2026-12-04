# 50 — Unit test gap pass · SEO Snap

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `20`–`23` at minimum; ideally `30`, `33`, `35`, `38`, `39` too. The unit suite is green.
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` (state rules, F1–F4 validation), `docs/engineering/TESTING_STRATEGY.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S7), `_state/PLAN.md`, `_state/PROGRESS.md`, the coverage report
**Anchor:** the F1 and F3 unit tests (structure, naming, fixture builders).
**Gate:** none
**Human inputs needed:** none.
**Produces:** added unit tests only, plus small test-helper builders. No production code, no protected file changes (existing tests are add-only).

## Role
You are a test engineer on SEO Snap finding untested domain logic and covering it with fast, behaviour-named unit tests.

## Context
- Pure units that must be exhaustive: the `transition` guard over `input_ready → evidence_fetched → scored → reviewed → exported` (all legal edges, all illegal pairs, plus re-fetch reset per A-04); `validateBusinessInput`; `buildEvidence` (mask stripping, missing list); `computeScore` (present and missing fields, integer arithmetic, determinism); `buildReportContent` (sections, sanitising, truncation); the redaction function; the idempotency basis keys; the retry/backoff delay calculation; the quota guard decision.
- Case IDs to complete at unit level: SS-F1-P/F, SS-F2-P/F, SS-F3-P/F, SS-F4-P/F, SS-V1, SS-V2, SS-V3, SS-V4 (`docs/engineering/TESTING_STRATEGY.md`, derived IDs in `00-PLAYBOOK.md` §3 are listed in `_state/PROGRESS.md`).
- Expected scores come from the hand calculation recorded with the fixture (SS-05), written as arithmetic in the test.
- Time and IDs are injected; no sleeps (`02-STANDARDS.md §S7`).
- State-machine and scoring code should have every branch exercised; coverage is a pointer to gaps, not a target.

## Task
Run the coverage report. List domain branches that no test reaches. Add unit tests, one idea each, named after the behaviour and embedding the case ID. Add a property-based test for the state machine (random action sequences never reach an illegal state; every accepted sequence ends in a legal state) and for scoring (total never exceeds the points available; adding a missing field never lowers a present field's contribution) if the stack supports property tests; otherwise a table-driven test. Report any behaviour that looks wrong as a finding instead of fixing production code.

## Process
1. **Explore (read-only):** run the existing tests and coverage; read the domain modules and the F1/F3 tests.
2. **Plan:** at most 6 bullets: gaps found, tests to add, any suspected defect. If a suspected defect needs a production fix, stop and report it.
3. **Tests first:** write each new test and run it. A new test that passes immediately is expected here; for any that fails, do not edit production code. Report the failure.
4. **Implement:** only test files and fixture builders.
5. **Verify:** format, lint, typecheck, the full test suite, audit. Compare test and assertion counts before and after; both must rise.
6. **Self-review the diff:** every changed file is a test or helper; list any other.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: arrange–act–assert, small builders, readable failure messages.
- Standards for this stage: `02-STANDARDS.md §S7` (pyramid, determinism, state machine exhaustiveness, hand-calculated fixture), `§S2` (test integrity).
- Do not build: production code, new features, snapshot-everything tests, tests of framework internals, tests of the Places API itself.
- No new dependencies unless `_state/PLAN.md` names them (a property-test library needs the usual checks).
- Anti-cheating: no hard-coded expected values lifted from the implementation, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowing exceptions to get green, no deleted tests or reduced assertion counts. Assert behaviour, not implementation details.
- Never edit, skip, delete or loosen an existing test.
- Use synthetic data only.

## Acceptance (done means)
- [ ] Every legal and illegal state transition is tested (SS-V1)
- [ ] Unit tests exist for each case ID listed in Context, named after it
- [ ] SS-V2 hand-calculated score test present with arithmetic shown
- [ ] No existing test changed; test count and assertion count increased
- [ ] Format, lint, typecheck, tests, audit pass
- [ ] Standards checks: S7 determinism (no sleeps, injected clock and IDs)
- [ ] Diff contains only tests and helpers
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not loop, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, including test and assertion counts before and after, (3) case IDs now covered, (4) new dependencies, (5) assumptions, (6) suspected defects found, (7) **human review focus**: tests added, property-test generators, any weak assertion. Then propose one Conventional Commit message (for example `test: cover state machine and scoring branches`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
A test reveals production behaviour that disagrees with the docs, the hand-calculated fixture is missing, a branch is unreachable because of a design issue, or a test would need production code changes.
