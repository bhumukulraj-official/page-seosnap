# 52 — End-to-end acceptance journeys · SEO Snap

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `51-integration-tests.md`; `38` done; the app and worker run locally against a disposable database and a fake Places server.
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md`, `docs/product/PRD.md` (main journey), `docs/product/PILOT_SPEC.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S7, §S4), `_state/PLAN.md`, `_state/PROGRESS.md`
**Anchor:** the F1 page structure and the fake-server helper from `51`.
**Gate:** SS-05 (representative fixtures, hand-calculated score, signatory) closed, or synthetic fixtures clearly labelled.
**Human inputs needed:** representative fixtures with expected scores from the client (SS-05); a browser test runner approved in the plan.
**Produces:** a small browser e2e suite, fixtures and the commands to run it. No production code, no protected file changes.

## Role
You are a QA automation engineer on SEO Snap writing only the critical journeys, each named after the acceptance cases it proves.

## Context
- Main journey: the operator authorizes a business, the worker fetches approved fields and records missing data, the app computes the score, the operator reviews evidence and exports the PDF; provider failure stays visible and no score is produced (`docs/product/PRD.md`).
- Lower levels already prove most cases (`00-PLAYBOOK.md` §3). E2E repeats nothing they prove; it proves that the screens, handlers and worker work together.
- Journeys: **J1** happy path F1→F4 with a representative fixture that includes a missing field, checking the score equals the hand-calculated value and the downloaded PDF names source, timestamp, missing data and limitations (SS-F1-P, SS-F2-P, SS-F3-P, SS-F4-P, SS-V2). **J2** provider denied then retried successfully: no score between, retry works (SS-F2-F). **J3** PDF failure then retry: evidence and score unchanged, one report (SS-F4-F). **J4** anonymous and operator B are redirected or denied at the business, evidence and report URLs (SS-S1). **J5** re-fetch shows a new snapshot and the score needs re-running (SS-V3).
- Time is controlled by the test harness; no waiting on real durations.
- The Places host is a local fake; no real key is used.

## Task
Write the five journeys with names that embed their case IDs (for example `J2 SS-F2-F: shows a retryable error and no score when the key is denied`). Start the app, the worker and the fake server from a test setup script, reset the database before each journey, log in as a synthetic operator, and assert on visible text and roles, not on class names. For J1, read the downloaded PDF text with the approved test-only extractor. Report the exact command that runs the suite in the verification report.

## Process
1. **Explore (read-only):** read the pages, the worker start command and the `51` helpers. Run the app locally.
2. **Plan:** at most 6 bullets: journeys, fixtures, setup, risks. Ask if fixtures lack expected scores.
3. **Tests first:** write each journey and run it; any failure that points at production code is reported, not patched.
4. **Implement:** only e2e tests, fixtures and setup scripts.
5. **Verify:** format, lint, typecheck, the e2e suite twice, the unit and integration suites, audit.
6. **Self-review the diff:** keep to *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: user-visible selectors (roles, labels), one journey per test, no shared mutable state.
- Standards for this stage: `02-STANDARDS.md §S7` (e2e only for critical journeys, deterministic, no sleep waits), `§S4` (use accessible roles; a failure to find a control by label is an accessibility finding).
- Do not build: more than the five journeys, visual-regression snapshots, load tests, tests against the real Places API or a staging server.
- No new dependencies unless `_state/PLAN.md` names them (browser e2e runner).
- Anti-cheating: no hard-coded expected values lifted from the implementation, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowing exceptions to get green, no deleted tests or reduced assertion counts. Assert behaviour, not implementation details.
- Never edit, skip, delete or loosen an existing test.
- Use synthetic data and synthetic credentials only.

## Acceptance (done means)
- [ ] J1–J5 pass twice in a row and each name embeds its case IDs
- [ ] J1 compares the on-screen score with the hand-calculated value and the PDF text with the required sections
- [ ] No journey duplicates a case a lower level already proves in depth
- [ ] No fixed sleeps; failing journeys print readable messages
- [ ] Format, lint, typecheck, all suites, audit pass
- [ ] Standards checks: S7 critical-journey scope only
- [ ] Diff contains only tests, fixtures, setup
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not loop, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs now covered at e2e level, (4) new dependencies, (5) assumptions, (6) defects found, (7) **human review focus**: journey assertions, fixture expected values, runner dependency. Then propose one Conventional Commit message (for example `test(e2e): add critical journeys`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
SS-05 fixtures and the expected score are missing, the e2e runner is not in the plan, the app needs a real key to run a journey, or a journey cannot be made deterministic without production changes.
