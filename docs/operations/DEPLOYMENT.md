# Deployment, integrations and operations — SEO Snap

Status: **proposed runbook, not a record of an existing deployment**. No source repository, host, Google Places key, database, PDF storage or production URL exists yet. Runtime: one Next.js full-stack application with one Google Places integration, a bounded worker and PostgreSQL. Exact commands and variable names below are proposed and must be pinned to the implementation at M1.

## Client-owned prerequisites

- One Node.js-supported host/managed Next.js environment with HTTPS, one PostgreSQL database and private PDF-report storage.
- One client-authorized Google Places API key/project with quota, field mask, billing and sandbox/live access (SS-02). Client agency operator supplies business identifier/Place ID input/authorization/duplicate handling (SS-01), checklist version/weights/missing-data labels/scoring treatment (SS-03), PDF template/evidence/source fields/limitations/retention (SS-04), representative businesses/fixtures, acceptance signatory and API usage budget.
- The client pays Google Places, hosting and storage fees directly. No scraping, profile-edit, review-manipulation or ranking account is required.

## Provider-specific readiness

Close SS-01 to SS-04 before activation. Verify `../architecture/INTEGRATION_CONTRACT.md` against Places test/authorized data: field mask, quota/billing, evidence snapshot and duplicate business handling. Hand-check the deterministic score and missing-data labels. A Places denial/quota/missing field must produce an honest unavailable/missing label, not a fabricated score or evidence.

## Environment separation

Use separate synthetic development, staging and production operators, databases, Places keys/projects and PDF prefixes. Proposed configuration names (final names are implementation-defined and must appear in a redacted `.env.example`):

- `APP_ORIGIN`, `DATABASE_URL`, `SESSION_SECRET` — application origin, PostgreSQL and operator session.
- `PLACES_API_KEY`, `PLACES_API_BASE_URL`, `PLACES_FIELD_MASK`, `PLACES_QUOTA_LIMIT`, `PLACES_BILLING_PROJECT` — approved Places access.
- `BUSINESS_IDENTIFIER_RULE`, `PLACE_DUPLICATE_RULE`, `BUSINESS_AUTHORIZATION_REQUIRED=true` — intake/authorization.
- `CHECKLIST_VERSION`, `CHECKLIST_WEIGHTS`, `MISSING_DATA_LABELS`, `SCORING_TREATMENT` — deterministic scoring.
- `PDF_TEMPLATE_VERSION`, `PDF_EVIDENCE_FIELDS`, `PDF_LIMITATIONS_TEXT`, `PDF_STORAGE_DIR` or `PDF_BUCKET`, `PDF_RETENTION_DAYS` — private report/retention.
- `API_USAGE_BUDGET`, `BACKUP_RETENTION_DAYS`, `LOG_LEVEL` — cost control, recovery baseline and sanitized logging.

Never commit Places keys, business/customer data, PDF reports, credentials or session secrets. Use synthetic/authorized businesses until production retention/access is approved.

## Proposed commands and deployment sequence

1. Pin Node.js, PDF dependencies and dependencies in the lockfile. Install with `npm ci`, run checks with `npm test` and build with `npm run build`.
2. Provision PostgreSQL and private PDF storage. Back up before migration, then apply the controlled migration (proposed `npx prisma migrate deploy`). Restrict network, database and storage access.
3. Deploy staging with `npm run start` behind HTTPS and start the proposed worker with `npm run worker`. Run F1–F4 smoke and failure cases: unauthorized/duplicate business, Places denial/quota/missing fields, scoring mismatch and failed PDF.
4. Verify authorized Places fields/evidence snapshot, hand-checked score/weights/missing labels, PDF evidence/source/limitations and retention. Confirm no scraping/profile edit/review manipulation/ranking claim and API usage stays within budget.
5. Deploy production only after client approval. Record version, migration, checklist/PDF versions and smoke result. Keep the previous release for rollback; schema rollback may require a forward fix or restore.

## Backups, retention and recovery ownership

The client agency operator/technical contact owns database/PDF backups, Places key/billing recovery and business/evidence retention. Proposed baseline until SS-04/SS-05 close: daily encrypted PostgreSQL and private-PDF backups with seven daily copies, stored separately from production credentials. Restore at least one isolated sample before M3 and after material schema changes. Business/evidence/checklist/score/PDF retention and deletion require written agreement. Recovery point/time and acceptable data loss are not sold as an SLA.

## Monitoring and cost control

Observe Places auth/quota/field errors, evidence/score failures, PDF failures, storage growth, API usage/spend, database health and backup age. Alert through one client-approved channel without business/evidence payloads or secrets. Pause fetches/reports at the approved API usage budget or repeated permanent failure.

## Minimal incident runbook

- **Places outage/quota/key issue:** pause fetch/report, preserve queued work, rotate/re-authorize and replay idempotently; verify no duplicate evidence/report and no fabricated score.
- **Incorrect checklist/score/PDF:** stop report publication, preserve checklist/evidence/PDF versions, obtain operator correction and identify affected businesses.
- **Business/evidence exposure:** revoke affected sessions/PDF access/Places keys, stop public sharing, preserve sanitized evidence and notify the agency operator under the approved response process.
- **Bad deploy/migration:** stop worker/writes, compare version/migration, roll back only if schema-compatible; otherwise forward-fix or restore with approval.

Support contact, production URL, actual commands, health path, observability destination and recovery test results are required at handover and currently **not supplied**.
