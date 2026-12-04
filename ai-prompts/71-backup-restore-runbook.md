# 71 — Backup, restore drill and incident runbook · SEO Snap

**Stage:** Ship
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `70-deployment-staging.md`; staging has real data produced by the smoke run (synthetic or owner-authorized only).
**Attach / @-reference:** `docs/operations/DEPLOYMENT.md` ("Backups, retention and recovery ownership", "Monitoring and cost control", "Minimal incident runbook"), `docs/handover/HANDOVER.md`, `docs/engineering/TESTING_STRATEGY.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S3 breach readiness, §S5), `_state/SPEC-LOCK.md`, `docs/engineering/TEST_EVIDENCE.md`
**Anchor:** `docs/operations/STAGING_DEPLOY_RECORD.md`.
**Gate:** SS-04 (retention), SS-05 (recovery owner). Retention numbers still unapproved means the runbook states the proposed baseline as proposed.
**Human inputs needed (human-only):** the client's backup owner, a place for backups separate from production credentials, encryption key handling, one alert channel approved by the client, and a human present to witness the restore drill.
**Produces:** `docs/operations/RUNBOOK.md` and `docs/operations/RESTORE_DRILL_RECORD.md` (new files), backup and restore scripts, tests for the scripts. Protected files: none.

## Role
You are an SRE on SEO Snap writing and drilling the backup, restore and incident procedures for a small one-operator system.

## Context
- Proposed baseline until SS-04/SS-05 close: daily encrypted PostgreSQL and private-PDF backups, seven daily copies, stored separately from production credentials; the client agency operator or technical contact owns backups, Places key and billing recovery, and retention (`docs/operations/DEPLOYMENT.md`).
- Restore at least one isolated sample before M3 and after material schema changes. Recovery point/time and acceptable data loss are not sold as an SLA.
- Monitoring: Places auth/quota/field errors, evidence/score failures, PDF failures, storage growth, API usage and spend, database health, backup age; alerts carry no business or evidence payloads or secrets; pause fetch/report at the approved budget or repeated permanent failure.
- Incident runbook (`docs/operations/DEPLOYMENT.md`): Places outage/quota/key issue; incorrect checklist/score/PDF; business/evidence exposure; bad deploy/migration. Each step is already stated there; this prompt makes them executable.
- Breach readiness (`02-STANDARDS.md §S3`): the exposure runbook lets the client inform affected persons and the Data Protection Board without delay, with the detailed report within 72 hours; audit entries and logs must answer what, when, how many and which data. Confirm applicability and dates with the client's counsel.
- Admin tasks are one-off scripts, not hidden endpoints (`02-STANDARDS.md §S5`).
- Case: SS-S4 (backup restore, representative verification).

## Task
Write: backup script (database dump and PDF store copy, encrypted, with a manifest of timestamp and checksums, retention rotation matching the approved or proposed count); restore script that restores into an **isolated** database and storage prefix; a verification step after restore that checks row counts, the uniqueness constraints, one business → evidence → score → report chain, that the PDF file opens and its text matches the stored score, and that no restored session is usable; `docs/operations/RUNBOOK.md` with the four incidents as step lists (detect, contain, preserve, fix, replay idempotently, verify no duplicate evidence or report and no fabricated score), the exposure incident with the notification clock and a template of facts to collect (what, when, how many, which data), key rotation steps for the Places key and session secret, the deploy rollback, and who owns each step; run the restore drill on staging with a human witness and record it in `docs/operations/RESTORE_DRILL_RECORD.md` (commands, times, sizes, checks, result, witness, open issues).

## Process
1. **Explore (read-only):** read the docs, the schema, the storage adapter and the staging record.
2. **Plan:** at most 6 bullets: scripts, isolation approach, drill steps, risks. Ask where backups may be stored.
3. **Tests first:** test the scripts against a disposable database: backup then restore reproduces the dataset; a corrupted backup fails the checksum; the restore refuses to target a non-isolated database.
4. **Implement:** scripts, runbook, drill record.
5. **Verify:** format, lint, typecheck, tests, audit; run the drill on staging only, with the human present.
6. **Self-review the diff:** list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: short scripts with clear failure messages, runbook as numbered steps.
- Standards for this stage: `02-STANDARDS.md §S5` (restore drilled and recorded, backups encrypted, admin tasks as scripts), `§S3` (breach readiness, retention documented, no personal data in alert text), `§S1` (backup credentials never in the repo).
- Do not build: an automated disaster-recovery system, cross-region replication, an SLA, a monitoring platform, or any claim that recovery times are guaranteed.
- No new dependencies unless `_state/PLAN.md` names them.
- Never edit, skip, delete or loosen an existing test.
- Never restore over staging or production data; always restore into an isolated target. Never print backup keys.
- The runbook gives steps for humans and states which are human-only (key rotation, notifying persons, contacting the Board, contacting Google).

## Acceptance (done means)
- [ ] Backup and restore scripts tested on a disposable database, including a corrupted-backup case and an unsafe-target refusal
- [ ] SS-S4 (restore): drill performed on staging into an isolated target and recorded with witness and results
- [ ] Post-restore verification passes (counts, constraints, chain, PDF text, no live sessions)
- [ ] `docs/operations/RUNBOOK.md` covers the four incidents and key rotation, each with an owner
- [ ] Exposure runbook includes the notification timeline and the facts to collect
- [ ] Format, lint, typecheck, tests, audit pass
- [ ] Standards checks: S5 drill recorded; S3 breach runbook present
- [ ] Diff contains only this stage's work; no secrets
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not loop, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs now covered (SS-S4 restore part), (4) new dependencies (none), (5) assumptions, (6) open questions and items for the client's counsel (notification duties), (7) **human review focus**: scripts' target checks, runbook owners, drill record. Then propose one Conventional Commit message (for example `docs(ops): add backup, restore drill and incident runbook`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
The backup owner or storage location is not decided, the drill would touch production, encryption key handling is undefined, retention numbers are unapproved and someone wants them hard-coded, or a witness is not available.
