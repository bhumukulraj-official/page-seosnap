# 21 — Feature F2: fetch available Places fields (domain and service) · SEO Snap

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `20-feature-F1.md`; F1 merged and its golden example named in `_state/PROGRESS.md`.
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` (§2 F2, state rules, SS-02), `docs/architecture/INTEGRATION_CONTRACT.md`, `docs/architecture/adr/ADR-004-places-scoring.md`, `docs/engineering/TESTING_STRATEGY.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1, §S6, §S7), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 files named in `_state/PROGRESS.md` (validator, service, handler, tests). Imitate their structure and naming.
**Gate:** SS-02 closed, or assumptions A-07 (usage ledger), A-13 (operator-triggered only), A-14 (Places generation looked up later) approved. SS-01 must also be closed or assumed.
**Human inputs needed:** the approved field list (`PLACES_FIELD_MASK`) and synthetic fixtures for present, partly missing and not-found businesses.
**Produces:** `PlacesClient` interface and typed result, evidence service, snapshot persistence, state transition, route handler/page, tests with a fake client. No real HTTP (that is `30`). No protected file changes.

## Role
You are a senior engineer on SEO Snap implementing evidence capture so that provider failures stay visible and missing data is labelled, never guessed.

## Context
- Actor: worker, with the operator configuring and triggering (`docs/product/PILOT_SPEC.md` F2). Service functions take an `ActorContext` so that `35` can run them from the worker.
- Output: `EvidenceSnapshot` with available fields, source, timestamp and missing-field list. The snapshot is persisted before scoring (`ADR-004`).
- Field mask comes from server config only (`PLACES_FIELD_MASK`); response fields outside it are dropped; no scraping or unsupported fields.
- Failures (denied key, quota, not found, timeout, malformed response) leave `Business` in `input_ready`, show a retryable evidence state and create no score and no snapshot.
- Success: `input_ready → evidence_fetched`. Re-fetch of the same business and mask creates a new snapshot version, resets status to `evidence_fetched` (A-04) and requires re-score; prior scores and reports keep their versions.
- Empty state: a true empty snapshot view with a fetch action. Permission: worker cannot change checklist or weights; cross-operator evidence is denied.
- Unique: business + fetch version. A repeated request with the same idempotency basis must not create a second snapshot.
- Cases: SS-F2-P, SS-F2-F, SS-V1 (fetch transitions), SS-V3.

## Task
Implement: a `PlacesClient` interface returning a typed result (`ok` with raw approved fields, or one of `denied`, `quota`, `not_found`, `timeout`, `malformed`); a pure `buildEvidence(result, mask, clock)` that strips unapproved fields, computes `missingFields` (approved mask minus fields present) and stamps `source` and `fetchedAt`; `fetchEvidence(actor, businessId, idempotencyKey)` that checks ownership and state, calls the client once, persists the snapshot and moves status in one transaction, and records a failure outcome (audit entry and a visible last-attempt status) without a snapshot; the handler and page showing fields, missing list, source/timestamp, the empty state and the retryable error with a retry action. Provide a deterministic fake client for tests.

## Process
1. **Explore (read-only):** read attached docs and the F1 anchor files. Find where the config reads `PLACES_FIELD_MASK`.
2. **Plan:** at most 6 bullets. If SS-02 is unresolved or the field list is missing, ask and stop. Prefer the most conservative reading.
3. **Tests first:** failing tests named after case IDs. Unit: unapproved field is dropped; missing list equals mask minus present; empty-string and null fields count as missing; each failure type maps to a retryable state. Integration: success stores snapshot with source/timestamp/missing list and sets `evidence_fetched` (SS-F2-P); each failure creates no snapshot, no score, status stays `input_ready` (SS-F2-F); re-fetch makes version 2 and status back to `evidence_fetched`, old score untouched (SS-V3); same idempotency key twice yields one snapshot; worker cannot call checklist mutations; operator B denied. Show them fail.
4. **Implement:** smallest change that passes.
5. **Verify:** format, lint, typecheck, tests, audit.
6. **Self-review the diff:** list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: imitate F1, pure `buildEvidence`, typed result instead of thrown strings, domain words (`snapshot`, `fieldMask`, `missingFields`).
- Standards for this stage: `02-STANDARDS.md §S1` (mask from server config; evidence strings treated as hostile; ownership checks), `§S6` (idempotency basis, 409 for invalid transition, version guard), `§S7` (fake only at the client boundary, injected clock).
- Do not build: scraping, private profile metrics (Places does not expose them), profile reads outside the mask, review text, name search, scheduled re-fetch, silent retry loops, score or PDF logic, the real HTTP client.
- No new dependencies unless `_state/PLAN.md` names them.
- Never edit, skip, delete or loosen an existing test.
- Never log the field payload or the key; log opaque IDs and outcome codes.
- Do not change protected files.

## Acceptance (done means)
- [ ] SS-F2-P: approved mask yields available fields, source, timestamp and missing list
- [ ] SS-F2-F: denied, quota, not-found, timeout, malformed leave a retryable state, no snapshot, no score; no unsupported field stored
- [ ] SS-V1: `input_ready → evidence_fetched` and failure staying in `input_ready`; illegal fetch from other states handled per A-04
- [ ] SS-V3: re-fetch creates a new snapshot version and requires re-score; prior reports retain versions
- [ ] Tests at unit and integration level, named after case IDs
- [ ] Format, lint, typecheck, tests, audit pass
- [ ] Standards checks: S1 ownership and worker-denial tests, no payload in logs
- [ ] Diff contains only this stage's work
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not loop, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs now covered, (4) new dependencies (should be "none"), (5) assumptions, (6) open questions, (7) **human review focus**: mask handling, failure mapping, transaction boundaries. Then propose one Conventional Commit message (for example `feat(evidence): store approved Places fields and missing list`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
SS-02 is `OPEN` without an approved assumption, the field list is not supplied, a re-fetch from `reviewed` or `exported` is disputed, the owner wants scheduled fetches, or you need a field outside the approved mask.
