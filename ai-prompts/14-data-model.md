# 14 — Data model · SEO Snap

**Stage:** Start
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `12-scaffold.md`, `13-ci-guardrails.md`; a disposable PostgreSQL is available and `DATABASE_URL` points to it.
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md` ("Conceptual data model"), `docs/architecture/adr/ADR-002-data.md`, `docs/product/PILOT_SPEC.md` §2, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S6, §S3), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** none yet
**Gate:** SS-01 (duplicate rule), SS-03 (checklist shape, missing-data rule), SS-04 (retention fields) closed or approved as assumptions A-04, A-06, A-07, A-08, A-09, A-12 in `_state/SPEC-LOCK.md`.
**Human inputs needed:** none beyond approved assumptions.
**Produces:** schema, first migration(s), seed script with synthetic data, DB-constraint tests. Protected files created here: migration files (protected once applied anywhere shared).

## Role
You are a backend engineer modelling SEO Snap's evidence, checklist, score and report data in PostgreSQL with constraints that the database itself enforces.

## Context
- Entities (`docs/architecture/ARCHITECTURE.md`): `Business`, `EvidenceSnapshot`, `Checklist`, `ChecklistItem`, `Score`, `Report`, `AuditEntry`; plus an operator account table required by `15`, and the usage ledger from A-07 and the job table from A-05 only if approved.
- Uniques: business + evidence fetch version; evidence snapshot + checklist version for `Score`; report ID and report number (`docs/architecture/adr/ADR-002-data.md`).
- `Business.status` values: `input_ready`, `evidence_fetched`, `scored`, `reviewed`, `exported` (A-04).
- Evidence retains `fields`, `missingFields`, `source`, `fetchedAt`, `version`; scores retain checklist version, per-check results and missing labels; reports retain template version and `fileKey`.
- Every entity carries a stable opaque ID, owning-operator scope and created/updated timestamps. Timestamps are `timestamptz` UTC. Weights and totals are integers (A-08).
- Approved checklist versions are immutable (A-12). Prior reports must still resolve their evidence and checklist versions after a re-fetch.
- `AuditEntry(actor,action,resource,timestamp,outcome)` is append-only and holds no key or evidence payload.

## Task
Write the schema and migration for the entities above with: primary keys, foreign keys (all indexed), the three unique constraints, check constraints on status values, weights (non-negative integers) and version numbers (positive), `ON DELETE` rules that let the erasure action in `39` remove a business and its dependants while keeping redacted audit rows, an append-only `AuditEntry` (no update/delete path in code), and indexes for the hot lookups (businesses by owner, snapshots by business and version, scores by snapshot and checklist version, reports by score). Provide a seed script with synthetic operators (two, so cross-operator tests are possible), one business, one checklist, one snapshot with a missing field. Migrations are reversible or have a documented forward-fix.

## Process
1. **Explore (read-only):** read the attached docs and the scaffold's ORM config. Find how migrations and the test database are run.
2. **Plan:** at most 6 bullets: tables, constraints, indexes, anything the docs leave open (ask and stop).
3. **Tests first:** write failing DB-level tests that insert duplicate evidence versions, duplicate evidence + checklist scores, a negative weight, an invalid status, a score for another operator's snapshot and an audit update, and expect rejection. Show them fail for the right reason.
4. **Implement:** schema and migration; seed script.
5. **Verify:** migrate up and down on the disposable database, run the tests, format, lint, typecheck, audit.
6. **Self-review the diff:** list any file outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: domain names, plain schema, no unused columns, no soft-delete flags nobody asked for.
- Standards for this stage: `02-STANDARDS.md §S6` (constraints in the database, indexes on foreign keys, `timestamptz`, opaque IDs), `§S3` (store only approved Places fields and the minimum operator data), `§S1` (parameterised access only).
- Do not build: tables for scraped data, import of existing client data (data migration is excluded), ranking history, review text, profile edits, payments, multi-tenant organisations, roles beyond operator and worker, or any column for unsupported Places fields.
- No new dependencies unless `_state/PLAN.md` names them.
- Never edit, skip, delete or loosen an existing test.
- Seed and fixture data must be synthetic; no real Place ID, business name or phone number.
- Do not apply migrations to staging or production here.
- Raw evidence stays in `EvidenceSnapshot.fields` only; do not duplicate it into logs or audit rows.

## Acceptance (done means)
- [ ] Migration applies and reverses (or forward-fix documented) on the disposable database
- [ ] DB tests reject duplicate business + evidence version and duplicate evidence + checklist version scores, SS-V4 (data layer)
- [ ] DB tests reject negative weights and invalid statuses (SS-F3-F data layer)
- [ ] Every foreign key is indexed; hot lookups use an index (state the `EXPLAIN` evidence)
- [ ] `AuditEntry` cannot be updated through application code
- [ ] Seed script runs twice without error and contains only synthetic data
- [ ] Format, lint, typecheck, tests, audit pass
- [ ] Diff contains only this stage's work
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not loop, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs now covered (data-layer parts of SS-V4, SS-F3-F), (4) new dependencies, (5) assumptions, (6) open questions, (7) **human review focus**: migration SQL, constraints, `ON DELETE` rules, seed data. Then propose one Conventional Commit message (for example `feat(db): add evidence, score and report schema`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
SS-01, SS-03 or SS-04 is still `OPEN` without an approved assumption, the ledger or job table is not approved, a doc column cannot be reconciled (`Business.id` versus `businessId`, `Checklist.businessId`), or a migration would touch a shared database.
