# 57 — Performance smoke · SEO Snap

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `51-integration-tests.md`, `35`, `33`; ideally `56`.
**Attach / @-reference:** `docs/product/PRD.md` (baseline workload: one operator/report; no SLA), `docs/operations/DEPLOYMENT.md` (monitoring, quota), `docs/architecture/adr/ADR-002-data.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S12, §S5, §S6), `_state/PLAN.md`
**Anchor:** the e2e and integration harnesses from `52` and `51`.
**Gate:** SS-05 (API usage budget) for the quota check.
**Human inputs needed:** none; no real Places key.
**Produces:** query-plan checks, a small smoke-load script, web-vitals measurements and `docs/engineering/PERFORMANCE_EVIDENCE.md` (new file). Production changes are limited to adding a missing index in a new migration, only if a plan check proves it is needed. Protected files: a new migration only.

## Role
You are a performance engineer on SEO Snap confirming that a one-operator pilot behaves well, without building for scale the docs exclude.

## Context
- Baseline workload is one operator and one report at a time; availability and response-time SLAs are not sold (`docs/product/PRD.md`). `02-STANDARDS.md §S12` defaults: operator screens LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1 on a mid-range phone profile; p95 under 500 ms on staging for pilot-sized data.
- Pilot-sized data: one operator, tens of businesses, a few snapshot versions each, one or two checklist versions, one report per score.
- Hot lookups: businesses by owner, snapshots by business and version, score by snapshot and checklist version, reports by score, audit entries by resource, job claim query, retention purge cutoff query.
- Places calls are bounded by timeout, quota and budget (`30`); the smoke test never calls the real host.
- PDF render time and size are recorded for a representative report.
- Case: SS-S3 (quota verified) at smoke level.

## Task
1. Seed a pilot-sized synthetic dataset. 2. Run `EXPLAIN` on each hot lookup and record whether an index is used; check every foreign key is indexed. 3. Check for N+1 queries on the business list, business detail, evidence view and audit list by counting queries per request. 4. Run a small smoke load against the local app with the fake Places server (a few concurrent operator sessions, a loop of fetch → score → review → export) and record p50/p95 latency and error count; keep it small and bounded. 5. Render the representative PDF and record time and size. 6. Measure LCP, INP and CLS on the key screens with a throttled mobile profile. 7. Confirm that the quota guard stops calls at `PLACES_QUOTA_LIMIT` under load (SS-S3). 8. Record everything, with commands and numbers, in `docs/engineering/PERFORMANCE_EVIDENCE.md`, with any miss against the defaults listed as an open issue.

## Process
1. **Explore (read-only):** read the schema, the hot queries and the harnesses.
2. **Plan:** at most 6 bullets: dataset, measurements, tools, risks. Ask if a measurement needs a tool not in the plan.
3. **Tests first:** for any problem found (a sequential scan on a hot lookup, an N+1) write a failing test (query-count or plan assertion) before fixing.
4. **Implement:** the smallest fix (an index migration, an eager load); no refactors.
5. **Verify:** format, lint, typecheck, all suites, audit; re-measure after any fix.
6. **Self-review the diff:** list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: measure first, minimal fixes, record numbers with commands.
- Standards for this stage: `02-STANDARDS.md §S12` (targets, EXPLAIN, small smoke only), `§S6` (index every foreign key, pagination caps, no N+1), `§S5` (timeouts hold under load).
- Do not build: caching layers, read replicas, queues beyond `35`, CDN setups, load tests beyond the pilot size, performance claims for scale.
- No new dependencies unless `_state/PLAN.md` names them (a vitals tool).
- Anti-cheating: no hard-coded expected values lifted from the implementation, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowing exceptions to get green, no deleted tests or reduced assertion counts. Do not tune a test threshold to hide a miss.
- Never edit, skip, delete or loosen an existing test.
- Do not run load against staging or production, and never against the real Places host.

## Acceptance (done means)
- [ ] `EXPLAIN` evidence for every hot lookup; no unindexed foreign key
- [ ] No N+1 on list and detail screens (query counts recorded)
- [ ] Smoke load result recorded with p50/p95 and error count, sized to one operator
- [ ] PDF render time and size recorded
- [ ] LCP, INP, CLS recorded on a throttled mobile profile for key screens
- [ ] SS-S3: quota guard stops calls at the limit under load
- [ ] Format, lint, typecheck, tests, audit pass
- [ ] Standards checks: S12 targets met or listed as open issues
- [ ] Diff contains only evidence, tests and a justified index or eager-load fix
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not loop, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results with numbers, (3) case IDs now covered (SS-S3 smoke), (4) new dependencies, (5) assumptions, (6) misses against defaults, (7) **human review focus**: any migration added, the dataset size used, the vitals profile. Then propose one Conventional Commit message (for example `test(perf): record query plans and smoke results`) and a PR description (summary, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
A miss needs an architecture change (a new queue, cache or provider), a tool needs a dependency outside the plan, results contradict the pilot sizing in the docs, or load would have to touch a shared environment.
