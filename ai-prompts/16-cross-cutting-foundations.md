# 16 — Cross-cutting foundations · SEO Snap

**Stage:** Start
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `15-auth-permissions.md`. **This prompt runs before any `20+` feature prompt.** Artifacts that must exist: env schema, database schema, `ActorContext`, `requireOperator`.
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md`, `docs/operations/DEPLOYMENT.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1, §S5, §S6), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** none yet (the code produced here is imitated by F1)
**Gate:** A-10 (time zone, locale) approved.
**Human inputs needed:** none.
**Produces:** shared modules: structured logger with redaction, request ID, error envelope, health endpoints, security headers, validation helpers, idempotency and version-guard helpers, deterministic clock and ID sources, audit-entry writer, tests. No protected file changes except the lockfile if an approved package is added.

## Role
You are a senior engineer building the shared plumbing for SEO Snap once, so that F1–F4 never reinvent it.

## Context
- Logs are structured JSON on stdout with level, timestamp and request ID; no API key, no evidence payloads, no business fields beyond opaque IDs (`docs/operations/DEPLOYMENT.md`, `02-STANDARDS.md §S1`).
- Error envelope everywhere: `code`, `message`, optional `details`; statuses 400/422, 401, 403, 404, 409 (stale version or invalid transition), 429 (`02-STANDARDS.md §S6`).
- State flow `input_ready → evidence_fetched → scored → reviewed → exported`; invalid transitions and stale versions are rejected with 409 (`docs/architecture/ARCHITECTURE.md`).
- Idempotency bases: business + Place ID + field mask + fetch version (snapshot); evidence + checklist version (score); score + template version (report).
- Liveness and readiness endpoints; readiness checks database and storage, not Places.
- Security headers: HSTS, CSP, `X-Content-Type-Options`, `Referrer-Policy`, frame restrictions; CORS only for `APP_ORIGIN`.
- `AuditEntry` writer is the single path for audit rows (`15` and the feature slices use it).

## Task
Build, with tests: (1) logger with a redaction list (`PLACES_API_KEY`, `SESSION_SECRET`, cookies, authorization headers, evidence payload keys) and a request-ID middleware that sets and logs the ID; (2) error classes and an envelope mapper used by all handlers; (3) `/health/live` and `/health/ready` (paths are choices; record them in `README.md`'s run section if you add them); (4) security header and CORS configuration; (5) schema-validation helpers that return field-level errors; (6) a `transition(from, to)` guard as a pure function listing the only legal transitions, and a version-guard helper that raises the 409 error on a stale version; (7) an idempotency helper that, given a basis key, returns the existing row or creates one inside a transaction; (8) injectable clock and ID generator with fixed test doubles; (9) the audit writer with redaction.

## Process
1. **Explore (read-only):** read attached docs, schema and handlers from `15`. Find the nearest conventions.
2. **Plan:** at most 6 bullets; ask if a package is not in the plan.
3. **Tests first:** failing unit tests: redaction removes the key and evidence from a log line (SS-S2); envelope shape and status mapping; every legal transition accepted and every other pair rejected (SS-V1 helper level); stale version gives 409; idempotent create returns the same row twice; security headers present on a test response; `/health/ready` fails when the database is down. Show them fail.
4. **Implement:** smallest code that passes, plain functions.
5. **Verify:** format, lint, typecheck, tests, audit.
6. **Self-review the diff:** list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: plain functions, no class hierarchies, no config option nobody asked for, comments only for why.
- Standards for this stage: `02-STANDARDS.md §S1` (V16 logging, headers, errors fail closed), `§S5` (stdout JSON, probes, graceful shutdown hooks), `§S6` (envelope, idempotency, 409).
- Do not build: tracing/metrics platforms, feature flags, an event bus, retry middleware for Places (that is `30`), or any F1–F4 logic.
- No new dependencies unless `_state/PLAN.md` names them (logger, validation library).
- Never edit, skip, delete or loosen an existing test.
- Log redaction must work on nested objects and on error causes; test that a thrown error carrying the key does not leak it.
- Health endpoints return no version, secret or configuration detail.

## Acceptance (done means)
- [ ] SS-S2 (unit part): redaction tests prove no API key or evidence payload appears in logs or error responses
- [ ] SS-V1 (helper): all legal transitions accepted, all illegal ones rejected by `transition`
- [ ] Error envelope used by every existing handler
- [ ] `/health/live` and `/health/ready` pass and fail correctly in tests
- [ ] Idempotent helper and version guard tested
- [ ] Format, lint, typecheck, tests, audit pass
- [ ] Standards checks: S1 headers present, S5 JSON logs with request ID
- [ ] Diff contains only this stage's work
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not loop, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs now covered, (4) new dependencies, (5) assumptions, (6) open questions, (7) **human review focus**: redaction list, header and CSP values, transition table. Then propose one Conventional Commit message (for example `feat: add logging, error envelope and state guards`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
A redaction rule would hide a field the docs need in an audit entry, CSP breaks the framework's runtime and a relaxation is tempting (ask before relaxing), a needed package is not in the plan, or the legal transitions in the docs and `_state/SPEC-LOCK.md` (A-04) disagree.
