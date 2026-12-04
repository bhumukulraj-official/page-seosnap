# 20 — Feature F1: accept business identifier and authorized inputs · SEO Snap

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `10`–`16`; schema, auth, `ActorContext`, error envelope, `transition`, idempotency helper and audit writer exist.
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` (§2 F1, state rules, §3 SS-01), `docs/architecture/ARCHITECTURE.md`, `docs/engineering/TESTING_STRATEGY.md` (SS-F1-P/F), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1, §S3, §S4, §S6, §S7), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** none yet. **Your result becomes the golden example** that `21`–`23` and later prompts must imitate: keep it clean, idiomatic and typical of how this codebase should look.
**Gate:** SS-01 closed, or assumptions A-06 (Place ID only, duplicate returns existing `Business`) approved in `_state/SPEC-LOCK.md`.
**Human inputs needed:** the authorization statement wording and the list of optional client-supplied fields (default: none) from SS-01.
**Produces:** F1 domain validator, service, route handler/page, audit entries and tests. No protected file changes.

## Role
You are a senior full-stack engineer on SEO Snap implementing the first slice: an authorized business entering the pipeline.

## Context
- Actor: operator. Input: a Place ID (A-06) or the identifier form SS-01 approves, an authorization confirmation, optional client-supplied fields. Output: a `Business` with identifier, input source and authorization record, status `input_ready` (`docs/product/PILOT_SPEC.md` F1).
- Validation: identifier required and bounded; operator authorization required (`BUSINESS_AUTHORIZATION_REQUIRED=true`); no private-network or URL ingestion; duplicate handling per SS-01/A-06; optional fields bounded.
- Empty state: no business shows the input form and no score or report. Error state: invalid or ambiguous identifier creates no report and shows a retryable error. Permission failure: worker and anonymous cannot create or authorize; another operator's business is not readable.
- Audit: `AuditEntry` for business authorization and for each denied attempt (`docs/architecture/ARCHITECTURE.md`).
- F1 makes no Places call. Existence of the Place is checked by the fetch in `21`/`30`.
- If SS-01 allows name search, ambiguity needs a Places search call that `docs/architecture/INTEGRATION_CONTRACT.md` does not cover: stop and ask.
- Cases: SS-F1-P, SS-F1-F, SS-V1 (creation transition).

## Task
Implement: a pure `validateBusinessInput` (identifier format, bounds, no URL, no private-network host, authorization flag, optional fields); `authorizeBusiness(actor, input)` service creating the `Business` (status `input_ready`, input source, authorization record with operator ID, timestamp and statement version) and the audit entry in one transaction, and returning the existing business on a duplicate (A-06); a route handler and page with the input form, the empty state and the retryable error state; a business list scoped to the operator. Keep handlers thin: parse, call the service, map errors with the envelope.

## Process
1. **Explore (read-only):** read attached docs and the code from `14`–`16`. There is no feature code yet; note the conventions you will set.
2. **Plan:** at most 6 bullets (files, tests, risks). Ask if SS-01 is unresolved or the authorization wording is missing.
3. **Tests first:** write failing tests named after the cases. Unit: accepts a well-formed Place ID; rejects empty, over-long, URL, `localhost`, private-range and Google Maps link inputs; rejects when authorization is false; accepts only listed optional fields. Integration: saves a business with input source and authorization record, status `input_ready` (SS-F1-P); invalid input leaves no row (SS-F1-F); duplicate returns the existing business with no second row; worker and anonymous get denial and a `denied` audit entry; operator B gets not-found for operator A's business. Show them fail.
4. **Implement:** smallest change that passes.
5. **Verify:** format, lint, typecheck, relevant tests, audit.
6. **Self-review the diff:** remove what was not needed; list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: pure validator, thin handler, domain words (`business`, `placeId`, `authorization`), comments only for the why (for example `// SS-01: duplicate returns existing business`).
- Standards for this stage: `02-STANDARDS.md §S1` (allow-list validation; URLs rejected, never fetched; ownership on every query), `§S3` (authorization record is not "consent"; store only listed fields), `§S4` (labelled fields, error text with a suggestion, live-region status), `§S6` (error envelope, 409 for invalid transition).
- Do not build: scraping of a profile link, name search, Google Maps link parsing, bulk import, editing of a business after authorization unless SS-01 requires it, Places calls, scoring.
- No new dependencies unless `_state/PLAN.md` names them.
- Never edit, skip, delete or loosen an existing test.
- Treat any identifier as hostile text: bound it, never place it in logs beyond an opaque business ID, never echo it unescaped.
- Do not change protected files.

## Acceptance (done means)
- [ ] SS-F1-P: a valid authorized identifier is saved and the page shows the input source and authorization record
- [ ] SS-F1-F: invalid or ambiguous input creates no row; worker, anonymous and cross-operator access denied
- [ ] SS-V1: creation yields `input_ready` and no other status
- [ ] Tests at unit and integration level, named after the case IDs
- [ ] Format, lint, typecheck, tests, audit pass
- [ ] Standards checks: S1 denial tests and URL rejection; S4 labels and error text; no identifier payloads in logs
- [ ] Diff contains only this stage's work
- [ ] No secrets or real business data in logs or fixtures
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not loop, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs now covered, (4) new dependencies (should be "none"), (5) assumptions, (6) open questions, (7) **human review focus**: validator rules, ownership filter, audit entries. Name the files that form the golden example. Then propose one Conventional Commit message (for example `feat(business): authorize a business identifier`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
SS-01 is `OPEN` without an approved assumption, the owner wants name search or Maps-link input, authorization wording is missing, the docs and A-04 disagree on where status lives, or a Places call seems necessary.
