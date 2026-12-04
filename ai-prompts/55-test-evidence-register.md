# 55 — Test evidence register · SEO Snap

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `50`–`54` (and `56`, `57` if already run); all suites green locally.
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md` ("Release gate / evidence register"), `docs/handover/HANDOVER.md` (acceptance evidence), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S7, §S9), `_state/PROGRESS.md`
**Anchor:** the case table in `_state/PROGRESS.md`.
**Gate:** SS-05 (fixture IDs, signatory) for the reviewer column; fixtures without owner approval are labelled `SYNTHETIC`.
**Human inputs needed:** a named human reviewer for the reviewer column; fixture IDs agreed with the client.
**Produces:** `docs/engineering/TEST_EVIDENCE.md` (new file) and updates to `_state/PROGRESS.md`. `docs/engineering/TESTING_STRATEGY.md` is not edited. Protected files: none.

## Role
You are a QA lead on SEO Snap recording what was actually run, and what was not, in the register the docs require.

## Context
- The docs require every case to carry fixture, environment, provider mode, result, timestamp, reviewer and sanitised evidence; all current results are **NOT RUN** (`docs/engineering/TESTING_STRATEGY.md`).
- Register columns (`docs/engineering/TESTING_STRATEGY.md` "Evidence register"): **Test execution** (test ID, fixture ID, environment, provider mode, result, timestamp, reviewer); **Evidence/score evidence** (Place and field mask, source/timestamp, missing fields, expected vs actual score); **PDF evidence** (report ID/version, template, evidence/limitations, retry result); **Handover** (accepted limitations, retention owner, client signatory).
- Cases: SS-F1-P/F, SS-F2-P/F, SS-F3-P/F, SS-F4-P/F, plus derived SS-V1–SS-V4 and SS-S1–SS-S4 (`00-PLAYBOOK.md` §3).
- Provider mode values for this product: `fake` (automated tests), `test-key` (owner-approved test project), `live` (only after client approval).
- SS-S4 (staging smoke, restore, representative verification) is manual evidence from `70` and `71`; until those run it stays `NOT RUN`.
- Evidence must be sanitised: no key, no real business data beyond what the client approved, no session values.

## Task
Run the full automated suites with the repo's real commands, in the disposable local environment. Create `docs/engineering/TEST_EVIDENCE.md` with: a run header (commit SHA, date, environment `local`, provider mode `fake`, tool versions); one row per case ID and per test group giving fixture ID, result (`PASS`, `FAIL`, `NOT RUN`), timestamp, reviewer (`[FILL: human]` until a named person signs) and the test file or name; the evidence-score table (fixture, field mask, source/timestamp, missing fields, expected vs actual score from the hand calculation); the PDF evidence table (report number, template version, sections found, retry result); a handover table with accepted limitations and retention owner left as `[FILL: client]`. Update `_state/PROGRESS.md` statuses from the real run.

## Process
1. **Explore (read-only):** read the register requirements and `_state/PROGRESS.md`. Identify what can be run locally.
2. **Plan:** at most 6 bullets: runs to perform, mapping of tests to case IDs, items that stay `NOT RUN`.
3. **Run:** execute unit, integration, e2e, security, concurrency, accessibility and performance suites that exist. Capture exact commands and outcomes.
4. **Implement:** write the register from the real outputs only.
5. **Verify:** every row with `PASS` points at a test name that exists and passed in this run; every unrun case says `NOT RUN`.
6. **Self-review the diff:** only the register and `_state/PROGRESS.md` changed.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: facts only, no narrative, no adjectives.
- Standards for this stage: `02-STANDARDS.md §S7` (evidence register; unrun means `NOT RUN`), `§S9` (done means a green run plus a reviewed diff).
- Do not build: new tests, production changes, fabricated timestamps, reviewer names, or invented fixture IDs.
- No new dependencies.
- Never edit, skip, delete or loosen an existing test.
- Never mark a case `PASS` without a recorded run in this session, never mark manual cases (SS-S4) `PASS` without a human-supplied record, and never paste keys or real business data.
- Do not edit `docs/engineering/TESTING_STRATEGY.md`; the register is a new file.

## Acceptance (done means)
- [ ] `docs/engineering/TEST_EVIDENCE.md` exists with the four required tables and a run header
- [ ] All 16 cases have a row; unrun or manual cases say `NOT RUN`
- [ ] Every `PASS` row maps to a real passing test from this run
- [ ] Evidence is sanitised; reviewer cells are `[FILL: human]` unless a human gave a name
- [ ] Format, lint, typecheck, tests, audit pass
- [ ] Standards checks: S7 evidence fields complete
- [ ] Diff contains only the register and progress updates
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not loop, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs with `PASS`, `FAIL` and `NOT RUN` counts, (4) new dependencies (none), (5) assumptions, (6) open questions, (7) **human review focus**: every `PASS` row against the raw run output. Then propose one Conventional Commit message (`docs(test): record evidence register run`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
A suite fails (record `FAIL`, do not hide it), a required fixture ID is not agreed, you are asked to mark a manual case as passed, or evidence would contain real client data.
