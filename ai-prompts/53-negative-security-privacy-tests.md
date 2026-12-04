# 53 — Negative, security and privacy tests · SEO Snap

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** **yes, mandatory** (the agent must not have seen the implementation)
**Run after:** `51-integration-tests.md`; application runs locally.
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md` (security and privacy model), `docs/architecture/adr/ADR-003-auth.md`, `docs/product/PILOT_SPEC.md` (permission failures per feature), `docs/engineering/TESTING_STRATEGY.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1, §S2, §S3, §S7)
**Anchor:** the test harness and fixture builders from `51` (use them; do not read the services behind them).
**Gate:** SS-01 for what the identifier allows; A-03 (operator model) approved.
**Human inputs needed:** a human reviews every test written here (security-critical).
**Produces:** negative and security tests only, in a separate folder or tag. No production code, no protected file changes.

## Role
You are an application-security tester on SEO Snap writing attack and misuse tests from the written rules, as an independent check on the implementation.

## Context
- Write from the docs, not from the code: read only the attached docs, the route list (file names and URL paths), the schema field names and the harness helpers. Do not read service or handler bodies.
- Roles: operator (own data only), worker (fetch, score, render; no checklist or business-input changes), anonymous (nothing) (`docs/product/PILOT_SPEC.md`).
- Rules to attack: every business, evidence, score, report and checklist query checks operator ownership; anonymous denied; worker cannot change weights or business inputs; Places key and business/evidence data absent from logs and public URLs; no scraping, no URL ingestion, no unsupported field (`docs/architecture/ARCHITECTURE.md`, `docs/engineering/TESTING_STRATEGY.md`).
- Risk flags active here: `PERSONAL_DATA` yes, `EXTERNAL_FETCH` no but URL ingestion forbidden (SSRF-style input), `INBOUND_WEBHOOK` no (skip webhook forgery; write one test that no webhook route exists), `FILE_UPLOAD` no (PDF download only).
- Cases: SS-F1-F, SS-F2-F, SS-F3-F, SS-F4-F (permission parts), SS-S1, SS-S2, SS-V1 (illegal transitions via the API).

## Task
Write tests, grouped by theme, each naming its rule: **Access matrix:** for every route and server action, call as anonymous, operator B and worker; expect 401 or 403/404 as documented, never data. **Hidden fields:** responses for operator A never contain another operator's IDs, the Places key, session secret or raw provider payload; error bodies carry only the envelope. **Input abuse:** identifier as a URL, `localhost`, `169.254.169.254`, private IPs, `file://`, over-long text, control and bidi characters, SQL metacharacters, and a mask override in the request body: all rejected with no outbound request recorded by the fake server and no row created. **State abuse:** call fetch, score, review and export out of order and with stale versions: 409, no state change. **Session/CSRF:** forged mutation without a token, reused cookie after logout, login brute force rate limit. **Logs:** run the pipeline and a failure path with a log sink and assert no key, payload or business text appears (SS-S2). **Public exposure:** no unauthenticated URL serves a PDF or evidence; PDF URLs are not guessable. **Headers:** security headers present. **Webhook:** no webhook route exists. **Worker:** a worker actor calling checklist or business-input service functions is denied.

## Process
1. **Explore (read-only):** read the docs, route list and harness only. Write down the expected result for each attack before running anything.
2. **Plan:** at most 6 bullets: themes, expected results, risks. Ask if a doc rule is ambiguous.
3. **Tests first:** write the tests and run them. A failing test is a finding; do not edit production code and do not adjust the expectation to match the code. Record each finding.
4. **Implement:** only tests and helpers.
5. **Verify:** format, lint, typecheck, the full suite, audit.
6. **Self-review the diff:** keep to *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: one rule per test, names that state the forbidden action and expected denial.
- Standards for this stage: `02-STANDARDS.md §S1` (every ASVS chapter listed there at its level: V2, V6, V7, V8, V13, V14, V16 at L2), `§S2` (security tests written from docs, independent, human-reviewed), `§S3` (no personal data in logs), `§S7` (deterministic).
- Do not build: production fixes, exploit tooling, scans of any real host, tests against staging or production, brute-force against real accounts.
- No new dependencies unless `_state/PLAN.md` names them.
- Anti-cheating: no hard-coded expected values lifted from the implementation, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowing exceptions to get green, no deleted tests or reduced assertion counts. Assert behaviour, not implementation details.
- Never edit, skip, delete or loosen an existing test.
- Use synthetic operators and data only.

## Acceptance (done means)
- [ ] An access-matrix test exists for every route and action (SS-S1, permission parts of SS-F1-F to SS-F4-F)
- [ ] Input-abuse, state-abuse, session/CSRF, log, public-exposure and header tests exist
- [ ] SS-S2: logs and URLs free of key and payloads in the failure and success paths
- [ ] Each finding (failing test) is listed with severity and expected rule; no expectation was changed to fit the code
- [ ] Format, lint, typecheck, suite, audit pass (findings aside)
- [ ] Standards checks: S1 listed chapters each have at least one test; S2 independence respected
- [ ] Diff contains only tests and helpers
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not loop, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs now covered, (4) new dependencies, (5) assumptions, (6) findings table (test, rule, severity, observed), (7) **human review focus**: every test in this stage, because they are security-critical. Then propose one Conventional Commit message (for example `test(security): add access and abuse tests`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
A doc rule is ambiguous about who may see what, a test would require the real Places host or real credentials, the only way to write a test is to read the implementation, or a finding looks critical (report it immediately).
