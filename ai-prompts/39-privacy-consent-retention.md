# 39 — Privacy, authorization record and retention · SEO Snap

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `14`, `20`, `23`, `33`, `35`; schema, F1 authorization record, PDF storage and the job worker exist.
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md` (security and privacy model), `docs/architecture/adr/ADR-002-data.md` (retention consequence), `docs/operations/DEPLOYMENT.md` (backups, retention, incidents), `docs/handover/HANDOVER.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S3, §S1 logging, §S5), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 golden example; the job handler pattern from `35`.
**Gate:** SS-04 (retention for evidence and PDFs) closed, or A-09 approved (dry-run purge only until numbers are approved). SS-05 for the retention owner.
**Human inputs needed:** approved retention periods (`PDF_RETENTION_DAYS`, evidence retention, `BACKUP_RETENTION_DAYS`) and the named retention owner. Counsel review of what counts as personal data in the approved field mask is a human task.
**Produces:** retention purge job (dry-run by default), operator erasure action, audit redaction check, data-inventory input list, tests. No protected file changes beyond a new migration if one is needed.

## Role
You are a backend engineer on SEO Snap implementing the technical hooks for retention, erasure and authorization evidence, without making any legal claim.

## Context
- Personal or business-identifying data: operator account; `Business` identifier/Place ID and listed optional fields; evidence fields from `PLACES_FIELD_MASK` (may include a phone or address that can identify a sole proprietor); audit actors. No end-user consent flow exists; the per-business **authorization record** from F1 (who, when, statement version, input source) is the only consent-like record and must not be described as consent (`02-STANDARDS.md §S3`).
- Retention requirement: business, evidence, checklist, score and PDF retention need written agreement; `PDF_RETENTION_DAYS` and `BACKUP_RETENTION_DAYS` are proposed; baseline until SS-04/SS-05 close is daily encrypted backups with seven daily copies (`docs/operations/DEPLOYMENT.md`). Retention is owned by the client agency operator or technical contact.
- Audit entries record action, actor, resource, outcome; they must hold no key and no evidence (`docs/architecture/ARCHITECTURE.md`).
- Incident "business/evidence exposure": revoke sessions, PDF access and keys; preserve sanitised evidence (`docs/operations/DEPLOYMENT.md`). The runbook itself is `71`.
- Children's data: none. Sensitive categories: none; treat evidence and reports as confidential.
- Counsel flags: whether storing Places fields as evidence is allowed by the provider's terms; DPDP applicability and dates (`02-STANDARDS.md §S3`).
- Cases: SS-S3 (retention verified), SS-S2 (no data in logs), SS-F1-P (authorization record content).

## Task
Implement: (1) a retention purge job (a handler in the `35` worker) that finds snapshots, reports and PDF files older than the approved periods and, by default, only logs counts of what it would delete (dry run); a config switch enables deletion only when `_state/SPEC-LOCK.md` records approved numbers; deletion removes the PDF file and database rows together and writes an audit entry with counts only; (2) an operator-run erasure action for a business that deletes its snapshots, scores, reports and PDF files, then writes a redacted audit entry (no identifier, only the opaque ID and counts); (3) verification that the F1 authorization record stores operator ID, timestamp, statement version and input source and that no field is labelled "consent"; (4) a check that audit rows and logs from every earlier stage carry no payloads; (5) `docs/handover/DATA_INVENTORY_INPUT.md`, listing each stored field, its table, purpose, who sees it, retention setting and processor (hosting, PostgreSQL, PDF storage, Google Places), for `72` to turn into the data inventory.

## Process
1. **Explore (read-only):** read attached docs, the schema and `35`'s handlers. List every stored field.
2. **Plan:** at most 6 bullets. Ask if retention numbers are missing and stay in dry-run.
3. **Tests first:** failing integration tests on the real database with a deterministic clock: dry run deletes nothing and reports counts (SS-S3); enabled run deletes only items past the cutoff and keeps newer ones, files removed with rows; erasure removes all dependants and the file and leaves only a redacted audit row; operator B cannot erase operator A's business; a run is idempotent on replay (SS-V4); logs and audit rows from purge and erase contain no identifier, key or evidence (SS-S2). Show them fail.
4. **Implement:** smallest change that passes.
5. **Verify:** format, lint, typecheck, tests, audit.
6. **Self-review the diff:** list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: plain functions, explicit cutoffs computed from injected clock, comments for why.
- Standards for this stage: `02-STANDARDS.md §S3` (inventory, retention, erasure, safeguards, authorization record wording), `§S1` (no personal data in logs; ownership on erase), `§S5` (backup retention is documented, not silently shortened).
- Do not build: a consent banner, public notice pages, data-subject self-service portal, anonymisation pipelines, legal-hold features, automatic backup deletion, or any claim in code or UI that the product "is compliant".
- No new dependencies unless `_state/PLAN.md` names them.
- Never edit, skip, delete or loosen an existing test.
- Purge must run in dry-run until retention numbers are approved in `_state/SPEC-LOCK.md`; never enable deletion on staging or production data in this stage.
- Use synthetic data only in tests.

## Acceptance (done means)
- [ ] SS-S3 (retention): dry run reports counts and deletes nothing; enabled run deletes only expired rows and files
- [ ] Erasure removes snapshots, scores, reports and PDF files for one business and keeps only a redacted audit row; cross-operator erase denied
- [ ] SS-F1-P (authorization part): record has operator ID, timestamp, statement version, input source
- [ ] SS-S2: purge and erase logs and audit rows carry no payloads
- [ ] `docs/handover/DATA_INVENTORY_INPUT.md` lists every stored field with purpose, retention and processor
- [ ] Format, lint, typecheck, tests, audit pass
- [ ] Standards checks: S3 items above; S1 ownership on erase
- [ ] Diff contains only this stage's work
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not loop, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs now covered, (4) new dependencies (should be "none"), (5) assumptions, (6) open questions and the legal-review items you noticed, (7) **human review focus**: delete queries, cutoff logic, dry-run switch, redaction. Then propose one Conventional Commit message (for example `feat(privacy): add retention purge and erasure action`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
Retention numbers are not approved and someone asks to enable deletion, the approved field mask includes personal fields that the owner has not classified, the owner asks for a consent flow or notice, the erasure scope is disputed (for example keep reports but delete evidence), or a step would touch real data.
