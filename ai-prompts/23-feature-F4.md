# 23 — Feature F4: export evidence/missing-data PDF (content and export flow) · SEO Snap

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `22-feature-F3.md`; reviewed scores exist.
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` (§2 F4, state rules, SS-04), `docs/architecture/ARCHITECTURE.md`, `docs/architecture/adr/ADR-004-places-scoring.md`, `docs/engineering/TESTING_STRATEGY.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1, §S6, §S7), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 golden example for structure; the F2 service for the interface-plus-fake pattern.
**Gate:** SS-04 closed, or assumptions for the PDF template, evidence fields, limitations text and retention approved in `_state/SPEC-LOCK.md`; A-11 (PDF library) approved.
**Human inputs needed:** the approved limitations text, template version and evidence fields (`PDF_EVIDENCE_FIELDS`, `PDF_LIMITATIONS_TEXT`, `PDF_TEMPLATE_VERSION`).
**Produces:** `ReportContent` builder, `PdfRenderer` and `ReportStorage` interfaces with test doubles, export service, handler/page, tests. The real renderer and storage come in `33`. No protected file changes.

## Role
You are a senior engineer on SEO Snap implementing the export flow so that a failed PDF never alters evidence or score and a re-export never duplicates a report.

## Context
- Actor: operator. Input: reviewed score, evidence snapshot, missing-data labels, template and export action. Output: `Report` PDF with business/identifier, score/version, evidence/source/timestamp, missing data and limitations (`docs/product/PILOT_SPEC.md` F4).
- Only the operator's business is exported. Template fields are bounded. Export is idempotent by report ID/version: unique per score + template version, with a unique report number (`docs/architecture/adr/ADR-002-data.md`).
- Transition `reviewed → exported` on success. Failed export leaves `reviewed` with a retryable export and leaves evidence and score unchanged.
- Empty state: no scored report gives a true empty export state. Permission: anonymous and cross-operator export denied.
- The limitations text states at least that Places does not expose every Business Profile metric and that no ranking gain is promised (`docs/product/SCOPE.md` go/no-go); final wording is SS-04.
- Evidence strings come from Places and are hostile input for the PDF: bound and sanitise them in the content builder.
- Whether rendering runs inline or in the worker is decided in `35`; the service must be callable from either with an `ActorContext`.
- Cases: SS-F4-P (content part), SS-F4-F, SS-V1, SS-V4.

## Task
Implement: a pure `buildReportContent(score, snapshot, business, template)` returning every required section (business and identifier, score total and checklist version, per-check results, evidence fields with source and timestamp, missing-data labels, limitations, template version) with sanitised, length-limited strings; `PdfRenderer` and `ReportStorage` interfaces plus in-memory doubles that can be told to fail; `exportReport(actor, scoreId, idempotencyKey)` that checks ownership and state `reviewed`, returns the existing `Report` for the same score + template version, otherwise renders, stores, writes the `Report` row (opaque `fileKey`, report number) and moves status to `exported` in one consistent step, and on render or storage failure records a retryable outcome without touching evidence, score or status; a handler and page with the empty state, an export action and a retry state. Record an audit entry for export and for denied export.

## Process
1. **Explore (read-only):** read attached docs and the F1–F3 code.
2. **Plan:** at most 6 bullets. If SS-04 or the limitations text is missing, ask and stop.
3. **Tests first:** failing tests named after case IDs. Unit: content contains every section for a fixture with present and missing fields (SS-F4-P); control characters and bidi overrides in a business name are stripped; over-long strings are truncated with a marker; limitations text is always present. Integration with doubles: export from `reviewed` creates one report and `exported`; second export returns the same report, no second row (SS-F4-F, SS-V4); renderer failure leaves status `reviewed`, evidence and score unchanged and a retry succeeds; storage failure same; export from `scored` or `evidence_fetched` is rejected with 409 (SS-V1); no-score business shows the empty state; anonymous and operator B denied with a `denied` audit entry. Show them fail.
4. **Implement:** smallest change that passes.
5. **Verify:** format, lint, typecheck, tests, audit.
6. **Self-review the diff:** list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: imitate F1/F2, pure content builder, interfaces only where a real boundary exists (renderer, storage), domain words (`reportContent`, `fileKey`, `templateVersion`).
- Standards for this stage: `02-STANDARDS.md §S1` (ownership, sanitised output, opaque file key, no public URL), `§S6` (idempotency by score + template version, unique report number, 409), `§S7` (failure injection through test doubles, injected clock and IDs).
- Do not build: public report links, emailing reports, report editing, custom branding editor, charts of rankings, a ranking promise anywhere in the text, the real PDF library, storage drivers (`33`).
- No new dependencies unless `_state/PLAN.md` names them.
- Never edit, skip, delete or loosen an existing test.
- Report content must not include the Places key, internal IDs beyond the report number and business identifier, or raw payload JSON.
- Do not change protected files.

## Acceptance (done means)
- [ ] SS-F4-P (content): every required section present with source and timestamp, missing data and limitations
- [ ] SS-F4-F: empty state without a score; failure retryable and leaves evidence/score unchanged; anonymous and cross-operator denied; re-export does not duplicate
- [ ] SS-V1: `reviewed → exported` legal; export from earlier states rejected
- [ ] SS-V4: same score + template version never duplicates a report
- [ ] Tests at unit and integration level, named after case IDs
- [ ] Format, lint, typecheck, tests, audit pass
- [ ] Standards checks: S1 sanitising and denial tests; S6 idempotency
- [ ] Diff contains only this stage's work
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not loop, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs now covered (SS-F4-P still needs `33` for real PDF bytes), (4) new dependencies (should be "none"), (5) assumptions, (6) open questions, (7) **human review focus**: sanitising rules, idempotency key, failure handling. Then propose one Conventional Commit message (for example `feat(report): build report content and export flow`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
SS-04 or the limitations text is missing, the owner wants a shareable link or emailed report, `reviewed` status is disputed as an export precondition, or the content would need a field outside the approved mask.
