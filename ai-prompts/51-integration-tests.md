# 51 — Integration tests · SEO Snap

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `50-unit-test-gap-pass.md`; features, `30`, `33`, `35` and `39` implemented.
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md`, `docs/architecture/INTEGRATION_CONTRACT.md`, `docs/product/PILOT_SPEC.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S6, §S7), `_state/PLAN.md`, `_state/PROGRESS.md`
**Anchor:** the integration tests written in `15`, `21`, `22` (harness, fixtures, naming).
**Gate:** SS-05 fixtures available for the representative cases; otherwise use synthetic fixtures and label them.
**Human inputs needed:** a disposable PostgreSQL (container or schema) for tests; no real Places key.
**Produces:** integration tests, fixtures and a fake Places HTTP server helper. No production code, no protected file changes.

## Role
You are a test engineer on SEO Snap exercising real services and route handlers together against a real PostgreSQL and a fake Places server.

## Context
- Doubles only at the boundary: a local fake HTTP server speaking synthetic payloads modelled on the documented Places shapes; injected clock, IDs and randomness; failure injection in the PDF renderer and storage (`02-STANDARDS.md §S7`).
- Database constraints must hold under real inserts: unique business + evidence version, unique evidence + checklist version, unique report ID/number, status and weight checks (`docs/architecture/adr/ADR-002-data.md`).
- Case IDs to prove at integration level: SS-F1-P/F, SS-F2-P/F, SS-F3-P/F, SS-F4-P (real PDF bytes) and SS-F4-F, SS-V1, SS-V3, SS-V4, SS-S1, SS-S2, SS-S3 (quota and retention).
- Provider failures: denied key, quota, not found, timeout, malformed response: retryable state, no score (`docs/engineering/TESTING_STRATEGY.md`).
- Two synthetic operators exist so ownership can be tested.
- Contract tests assert that the Places client sends only the configured field mask and key header and parses the documented response shape; they use synthetic payloads only.

## Task
Audit the existing integration tests against the case list. Fill the gaps with end-to-end service tests per case: full pipeline `input_ready → evidence_fetched → scored → reviewed → exported` through handlers with the fake Places server; each provider failure through the real client; re-fetch then re-score then new report while old reports keep their versions; same evidence + checklist version twice; export twice; operator B against every operator-A resource; worker against checklist mutations; purge dry run versus enabled with a fixed clock; quota block. Each test starts from a clean transaction or schema and does not depend on order.

## Process
1. **Explore (read-only):** read the harness, fake server and existing integration tests. Run them.
2. **Plan:** at most 6 bullets: missing cases, fixtures, risks. Ask if SS-05 fixtures are missing.
3. **Tests first:** write each missing test; run it. Any test that fails exposes a defect: do not change production code; report it.
4. **Implement:** tests, fixtures and the fake server helper only.
5. **Verify:** format, lint, typecheck, the full suite twice in random order, audit.
6. **Self-review the diff:** every changed file is a test, fixture or helper.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: real collaborators, small fixture builders, tests that read like the case table.
- Standards for this stage: `02-STANDARDS.md §S7` (real database, fakes only at boundaries, deterministic), `§S6` (constraints exercised), `§S1` (ownership and error envelope observed from outside).
- Do not build: production code, snapshot tests of whole responses, tests that call the real Places host, e2e browser tests (`52`).
- No new dependencies unless `_state/PLAN.md` names them.
- Anti-cheating: no hard-coded expected values lifted from the implementation, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowing exceptions to get green, no deleted tests or reduced assertion counts. Assert behaviour, not implementation details.
- Never edit, skip, delete or loosen an existing test.
- The test database must be disposable; refuse to run if `DATABASE_URL` does not look like the test instance.
- Fixtures are synthetic; no real Place IDs, business names or keys.

## Acceptance (done means)
- [ ] Every case ID in Context has a named integration test
- [ ] Tests pass twice in random order without sleeps
- [ ] The harness refuses a non-test database
- [ ] No existing test changed; counts increased
- [ ] Format, lint, typecheck, tests, audit pass
- [ ] Standards checks: S7 real DB and boundary-only fakes; S6 constraints hit by real inserts
- [ ] Diff contains only tests, fixtures and helpers
- [ ] No secrets or real business data in logs or fixtures
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not loop, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, with counts before and after, (3) case IDs now covered, (4) new dependencies, (5) assumptions, (6) defects found, (7) **human review focus**: fake server fidelity to the documented shapes, test-database guard, ownership tests. Then propose one Conventional Commit message (for example `test: add pipeline integration tests`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
A test exposes a doc/code mismatch, the test database cannot be isolated, SS-05 fixtures are missing and synthetic ones would misrepresent the case, or a fix to production code seems needed.
