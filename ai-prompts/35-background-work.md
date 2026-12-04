# 35 — Background work: worker and jobs · SEO Snap

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `21`, `22`, `23`, `30`, `33`; the evidence and export services accept an `ActorContext` and are idempotent.
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md`, `docs/architecture/adr/ADR-001-stack.md`, `docs/architecture/adr/ADR-004-places-scoring.md`, `docs/architecture/INTEGRATION_CONTRACT.md` (retry), `docs/operations/DEPLOYMENT.md` (worker, incidents), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1 abuse limits, §S5, §S7), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F2 evidence service and F4 export service (they become job handlers); the F1 golden example for style.
**Gate:** A-05 (Postgres-backed job table, `npm run worker`) approved in `_state/SPEC-LOCK.md`; the inline-versus-worker rendering choice for PDFs recorded there (docs conflict: `ADR-004` allows synchronous or bounded job, `ARCHITECTURE.md` says the worker renders).
**Human inputs needed:** none.
**Produces:** job table migration (new migration, not an edit of applied ones), enqueue and claim functions, worker entry point (`npm run worker`), retry/backoff/dead-letter handling, graceful shutdown, tests. The only F2/F4 change allowed is switching their trigger from a direct call to an enqueue, if the plan chose the worker path. Protected files: a new migration only.

## Role
You are a backend engineer on SEO Snap building the single bounded worker so that Places fetches and PDF renders are retryable, never duplicated and never lose visible state.

## Context
- ADR-001: one bounded worker for Places calls and PDF rendering; no external queue (A-05 uses a database job table claimed with row locks).
- Job kinds: `fetch-evidence` (payload: business ID and idempotency key), `render-report` (score ID and idempotency key), and the retention purge from `39`. Payloads hold IDs only; never evidence, keys or business text.
- Retry: bounded backoff for transient quota and timeouts; permanent failures stop for operator review (`docs/architecture/INTEGRATION_CONTRACT.md`). Permanent failure and exhausted retries move a job to a dead-letter state that the UI shows as a retryable failure.
- Worker may fetch, score and render; it cannot change checklist weights or business inputs (`ActorContext` kind `worker`).
- Incident runbook: pause fetch/report on Places outage, quota or key issue, preserve queued work and replay idempotently with no duplicate evidence, report or fabricated score (`docs/operations/DEPLOYMENT.md`).
- Pause fetches at `API_USAGE_BUDGET` or repeated permanent failure (guard from `30`).
- Cases: SS-F2-F, SS-F4-F (retry), SS-V3, SS-V4 (replay), SS-V1.

## Task
Implement: a job table and repository (enqueue is idempotent by the basis key; claim with a lock so two workers never take one job; visibility timeout for crashed workers); the `npm run worker` entry with a polling loop (interval from config, bounded concurrency of one for the pilot), handlers calling the existing services with `{ kind: 'worker' }`; retry with exponential backoff, jitter and an attempt cap; dead-letter state with a reason code and no payload; graceful shutdown that finishes or releases the current job; switch the operator's fetch and export actions to enqueue (if the plan chose the worker for rendering) while keeping the same visible statuses (`queued`, `running`, `failed`, `retryable`); a manual retry action that re-enqueues with the same basis key; a pause switch tied to the budget guard.

## Process
1. **Explore (read-only):** read attached docs, the services and the schema. Note how the UI shows evidence and export states today.
2. **Plan:** at most 6 bullets: table shape, claim query, retry numbers, shutdown, UI states. Ask if the rendering placement is not recorded.
3. **Tests first:** failing integration tests on the real database with a deterministic clock and a controllable fake client: two workers racing for one job yields exactly one execution; enqueue twice with the same basis creates one job; transient failure retries with growing delay up to the cap, then dead-letters; permanent failure does not retry; a crash mid-job is picked up after the visibility timeout without a duplicate snapshot or report (SS-V3, SS-V4); budget pause stops claiming; shutdown releases the job; logs and job rows hold no payload. Show them fail.
4. **Implement:** smallest change that passes; keep handlers one-liners over the services.
5. **Verify:** format, lint, typecheck, tests, audit; start `npm run worker` locally against the disposable database and note the result.
6. **Self-review the diff:** list files outside *Produces*, especially any F2/F4 change.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: plain repository functions, no queue framework, comments for why.
- Standards for this stage: `02-STANDARDS.md §S5` (stateless process, graceful shutdown, backoff with jitter and cap, no false success), `§S1` (worker actor cannot reach checklist or business-input mutations; payloads carry IDs only), `§S7` (injected clock, no sleep-based waits).
- Do not build: an external queue, cron platform, scheduled fetches (A-13), multiple worker pools, a job dashboard, webhooks, or any new Places call.
- No new dependencies unless `_state/PLAN.md` names them.
- Never edit, skip, delete or loosen an existing test.
- Do not edit applied migrations; add a new one.
- Dead-letter records and logs hold reason codes only, never evidence or key material.

## Acceptance (done means)
- [ ] SS-V4: replays and double enqueues create no duplicate snapshot, score or report
- [ ] SS-F2-F and SS-F4-F: transient failures retry within caps; permanent failures stop and show a retryable state
- [ ] SS-V3: crash recovery and re-fetch create at most one new snapshot version
- [ ] Concurrent claim test proves one execution per job
- [ ] Graceful shutdown test passes
- [ ] Format, lint, typecheck, tests, audit pass
- [ ] Standards checks: S5 backoff cap and shutdown; S1 worker denial still green
- [ ] Diff contains only this stage's work
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not loop, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs now covered, (4) new dependencies (should be "none"), (5) assumptions, (6) open questions, (7) **human review focus**: claim query and locking, retry numbers, the F2/F4 trigger change. Then propose one Conventional Commit message (for example `feat(worker): add database-backed job worker`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
A-05 is unapproved, the inline-versus-worker rendering choice is unrecorded, an external queue or scheduler seems necessary, a handler would need a service change beyond the trigger swap, or the owner wants scheduled re-fetches.
