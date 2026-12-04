# 33 — PDF rendering and private storage · SEO Snap

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `23-feature-F4.md` (`ReportContent`, `PdfRenderer` and `ReportStorage` interfaces and doubles exist).
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` (F4, SS-04), `docs/operations/DEPLOYMENT.md` (private storage, retention), `docs/architecture/adr/ADR-004-places-scoring.md`, `docs/engineering/TESTING_STRATEGY.md` (SS-F4-P/F), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1 file handling, §S3, §S5), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F4 export service and its doubles; the F1 golden example for style.
**Gate:** SS-04 (template, evidence fields, limitations, retention) closed or assumed; A-11 (PDF library) approved; storage choice (`PDF_STORAGE_DIR` or `PDF_BUCKET`) decided in `_state/SPEC-LOCK.md`.
**Human inputs needed:** the approved PDF template and the storage decision (local private directory or object storage). For object storage, the client's bucket and credentials come from the human; automated tests use a local directory.
**Produces:** real `PdfRenderer`, real `ReportStorage`, authenticated download route, integration tests that read the generated PDF text. No protected file changes beyond the lockfile for approved packages.

## Role
You are a senior engineer on SEO Snap producing real PDFs from approved report content and keeping them private.

## Context
- There are no uploads in this product. Only generated PDFs are stored (`docs/operations/DEPLOYMENT.md`: private PDF-report storage; separate prefixes per environment).
- `Report(id,scoreId,reportNumber,templateVersion,status,fileKey,createdBy,createdAt)`; `fileKey` is opaque. Reports are never shared by public link (`docs/architecture/adr/ADR-003-auth.md`).
- The PDF must contain business/identifier, score/version, evidence/source/timestamp, missing data and limitations (SS-F4-P). Evidence text comes from Places and is hostile.
- PDF failure is visible and retryable and does not alter evidence or score. Re-export does not duplicate the report.
- Env: `PDF_TEMPLATE_VERSION`, `PDF_EVIDENCE_FIELDS`, `PDF_LIMITATIONS_TEXT`, `PDF_STORAGE_DIR` or `PDF_BUCKET`, `PDF_RETENTION_DAYS`.
- Retention deletion itself is implemented in `39`; this prompt only stores what `39` needs (creation time and key).
- Cases: SS-F4-P (real bytes), SS-F4-F, SS-S2, SS-S1 (download denial).

## Task
Implement: the renderer producing a PDF from `ReportContent` using the approved library (server-side, bounded time and size; fonts that cover the characters expected in business names, with a safe fallback glyph rather than a crash); the storage adapter that writes under an environment-specific prefix using a random opaque `fileKey` and maps keys to paths without any user-controlled segment (reject traversal), with atomic write and a read function; an authenticated download route that loads the `Report` through the ownership-scoped query, streams the file (or issues a short-lived signed URL if object storage is chosen) with `Content-Type: application/pdf`, `Content-Disposition: attachment`, `Cache-Control: no-store`; wiring into `exportReport`; the readiness check for storage if `16` left a stub.

## Process
1. **Explore (read-only):** read attached docs and the F4 doubles. Verify the PDF library under `02-STANDARDS.md §S2` before using it.
2. **Plan:** at most 6 bullets: library, storage layout, route behaviour, risks. Ask if the storage choice is open.
3. **Tests first:** failing integration tests with a real renderer and a temporary directory: generated PDF text (extracted with an approved test-only extractor) contains every required section, source/timestamp, missing labels and limitations text (SS-F4-P); a business name with control and bidi characters appears sanitised; a renderer error and a storage write error leave status `reviewed`, evidence and score unchanged and a retry succeeds (SS-F4-F); re-export returns the same `fileKey` and no second file; `../` or absolute segments in a key are rejected; download as operator A succeeds, as anonymous gives 401 and as operator B gives 404 or 403, with `denied` audit entries (SS-S1); response headers are as above; the logged lines and the file name contain no key or payload (SS-S2); an oversized input is truncated, not rendered unbounded. Show them fail.
4. **Implement:** smallest change that passes.
5. **Verify:** format, lint, typecheck, tests, audit; open one generated sample PDF from synthetic data and describe it in the report.
6. **Self-review the diff:** list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: one renderer module, one storage module, thin route, domain words (`fileKey`, `reportContent`).
- Standards for this stage: `02-STANDARDS.md §S1` (private storage, opaque key, no public URL, authenticated ownership-checked download, sanitised strings, size caps, never execute stored files), `§S5` (timeouts, separate prefix per environment), `§S3` (reports are confidential business evidence).
- Do not build: user uploads, image or logo upload, public or time-unlimited links, thumbnails, emailing PDFs, a headless browser unless the plan justifies it, DOCX export, antivirus scanning (no uploads exist).
- No new dependencies unless `_state/PLAN.md` names them (PDF library, test-only PDF text extractor, object-storage SDK only if chosen).
- Never edit, skip, delete or loosen an existing test.
- Generated PDFs and any sample output are never committed; keep them out of git (`.gitignore` and `.cursorignore` cover them from `12`).
- Do not change protected files.

## Acceptance (done means)
- [ ] SS-F4-P: the real PDF contains business/identifier, score/version, evidence/source/timestamp, missing data and limitations
- [ ] SS-F4-F: failures retryable, evidence and score unchanged; re-export does not duplicate
- [ ] SS-S1: anonymous and cross-operator download denied
- [ ] SS-S2: no public URL, key or payload in logs, file names or headers
- [ ] Traversal and oversize tests pass
- [ ] Format, lint, typecheck, tests, audit pass
- [ ] Standards checks: S1 file handling, private storage and header tests
- [ ] Diff contains only this stage's work
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not loop, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs now covered, (4) new dependencies with registry checks and licences, (5) assumptions, (6) open questions, (7) **human review focus**: key-to-path mapping, download route and headers, sanitising, library licence. Then propose one Conventional Commit message (for example `feat(report): render PDFs into private storage`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
The PDF library licence is incompatible with client handover, the storage choice or bucket is not decided, a public or long-lived link seems required, SS-04 template fields are missing, or a headless browser appears necessary.
