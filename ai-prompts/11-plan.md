# 11 — Plan · SEO Snap

**Stage:** Start
**Mode:** Plan  ·  **Fresh chat:** yes
**Run after:** `10-discovery-spec-lock.md`; `_state/SPEC-LOCK.md` exists and the owner has approved or rejected every assumption A-01…A-14.
**Attach / @-reference:** `docs/product/PILOT_SPEC.md`, `docs/architecture/ARCHITECTURE.md`, `docs/architecture/adr/`, `docs/architecture/INTEGRATION_CONTRACT.md`, `docs/engineering/TESTING_STRATEGY.md`, `docs/operations/DEPLOYMENT.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md`, `_state/SPEC-LOCK.md`
**Anchor:** none yet
**Gate:** SS-01…SS-05 each `CLOSED` or `ASSUMED` with owner approval in `_state/SPEC-LOCK.md`. If any assumption is rejected and not replaced, stop.
**Human inputs needed:** approval of the finished plan before `12` runs.
**Produces:** `_state/PLAN.md` only. No protected file changes.

## Role
You are a tech lead for SEO Snap planning thin vertical slices on a Next.js + PostgreSQL + Places stack.

## Context
- Four features: F1 business authorization, F2 Places evidence, F3 versioned score and review, F4 evidence PDF (`docs/product/PILOT_SPEC.md` §2).
- State flow `input_ready → evidence_fetched → scored → reviewed → exported`; uniques: business + evidence version, evidence + checklist version score, report ID/number (`docs/architecture/adr/ADR-002-data.md`).
- Fixed module order from `docs/architecture/ARCHITECTURE.md`: business authorization → Places fetch/evidence → checklist/weights → score → review → PDF → audit.
- Prompt order is numeric except that `16` precedes `20+`. `21` and `23` build domain logic against interfaces (`PlacesClient`, `PdfRenderer`, `ReportStorage`) with test doubles; `30`, `33` and `35` supply the real adapters and the worker.
- One worker; one Places integration; one checklist/weight version at a time; one environment per stage (`docs/product/SCOPE.md`).
- Budget is ₹27,000; the plan must not add layers that the docs do not need.

## Task
Write `_state/PLAN.md` containing:
1. **Module layout:** proposed directories for domain (pure functions), services, route handlers/pages, db, jobs, config, tests. Names use the domain vocabulary. Keep framework glue thin.
2. **Dependency list:** every package you intend to add, with purpose and the `02-STANDARDS.md §S2` checks to run later. Expect auth, schema validation, ORM, PDF generation, test runners (unit, e2e, accessibility), PDF text extraction for tests. Nothing else without a reason.
3. **Slices** in this order, each with: files, tests (case IDs), "done" checks and the prompt that implements it. Slices: tooling (12); CI (13); schema (14); auth and actor context (15); foundations (16); F1 (20); F2 domain (21); F3 checklist/score/review (22); F4 report content/export (23); Places adapter + quota (30); PDF renderer + storage (33); worker and job triggers (35); UI state pass (38); retention/erasure (39). Each slice is shippable on its own and keeps the suite green.
4. **Traceability:** for every case ID in `00-PLAYBOOK.md` §3, the slice and level.
5. **Open-decision gates per slice** and the stop-and-ask triggers.
6. **Risks:** at most 6, each with a mitigation (for example Places field availability, PDF text injection, double-click fetch).

## Process
1. **Explore (read-only):** read the attached docs and `_state/SPEC-LOCK.md`. Note any assumption the owner rejected.
2. **Plan:** reply with at most 6 bullets summarising the slice order, dependency list and risks. Ask anything ambiguous and stop.
3. **Write:** create `_state/PLAN.md`.
4. **Verify:** every F-feature, case ID and gated decision appears in a slice; each slice has "done" checks.
5. **Wait:** the human approves the plan in the chat before anything else runs.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: domain vocabulary, small functions, pure scoring and state code, no unrequested abstraction.
- Standards for this stage: `02-STANDARDS.md §S2` (dependencies are named here or nowhere), `§S7` (pyramid), `§S5` (separate worker process).
- Do not build: anything. No code, configs or edits. Do not plan scraping, extra providers, payments, LLM, realtime, public links or roles beyond operator and worker.
- No new dependency may appear in a later prompt unless it is in this plan.
- Do not plan to edit `docs/` or `internal-files/`; handover files are new files created in `72`.
- Do not size slices above about 15 changed files.

## Acceptance (done means)
- [ ] `_state/PLAN.md` exists with all six parts
- [ ] Every slice names its prompt file, case IDs, files and "done" checks
- [ ] Dependency list includes name, purpose and a note that registry checks are still to run
- [ ] No slice depends on an `OPEN` decision without a gate
- [ ] No other file changed
- [ ] `_state/PROGRESS.md` row for `11` updated

## Failure budget
If progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not widen scope or guess owner decisions.

## Output contract
Finish with a verification report: (1) the file written, (2) commands run (none expected), (3) case IDs mapped, (4) dependencies proposed, (5) assumptions, (6) open questions, (7) human review focus: dependency list, slice order, module layout. Propose a Conventional Commit message (`docs(state): add build plan`).

## Stop and ask if
An assumption in `_state/SPEC-LOCK.md` is still unapproved, SS-01…SS-05 are `OPEN`, the owner wants a connector or role outside `docs/product/SCOPE.md`, or the plan would exceed one operator, one business per report or one Places integration.
