# Architecture — SEO Snap

Status: proposed minimal design for the ₹27,000 bounded pilot. No source code, migrations or runtime behavior is claimed to exist. Decision records are in `adr/`.

## Deployment shape and modules

**One Next.js full-stack application with one Google Places integration and a bounded worker.** Modules: operator identity/business authorization → Places field fetch/evidence snapshot → versioned checklist/weights → deterministic score/missing-data labels → review → PDF report → audit. Every mutation passes server-side validation and operator-scope authorization. No scraping, profile-edit, review-manipulation or ranking module exists.

Data flow: authorized business identifier → approved Places field mask → evidence snapshot/missing fields → checklist/weight version → score → review → PDF. Places calls and PDF rendering are bounded/retryable; scoring is deterministic and idempotent by evidence + checklist version. Provider failure leaves visible state and no score.

## Conceptual data model and access

- `Business(id,businessId,identifier,placeId,inputSource,authorization,status)` — Operator read/write/authorize; Worker read.
- `EvidenceSnapshot(id,businessIdRef,placeId,fieldMask,fields,missingFields,source,fetchedAt,version)` — Operator read; Worker create. Unique business + fetch version.
- `Checklist(id,businessId,version,status,approvedBy)` and `ChecklistItem(id,checklistId,field,weight,missingRule)` — Operator read/write/approve; Worker read.
- `Score(id,evidenceSnapshotId,checklistVersion,total,results,missingLabels,createdAt)` — Operator read/review; Worker create. Unique evidence + checklist version.
- `Report(id,scoreId,reportNumber,templateVersion,status,fileKey,createdBy,createdAt)` — Operator read/create; Worker render. Unique report ID/number.
- `AuditEntry(actor,action,resource,timestamp,outcome)` — Operator read; service append. Redact API key/business evidence.

All entities carry stable IDs, business scope and created/updated timestamps. Evidence/score/report retain source and checklist versions. Exact constraints/retention are implemented after SS-01 to SS-05 close.

## State flow and invariants

`input_ready → evidence_fetched → scored → reviewed → exported`

- Valid identifier/authorization creates `input_ready`; invalid/ambiguous input creates no report.
- Successful Places fetch: `input_ready → evidence_fetched`; provider failure leaves `input_ready` with retryable evidence state.
- Successful score: `evidence_fetched → scored`; checklist/weight edits create a new version and require re-score.
- Operator review: `scored → reviewed`; successful export: `reviewed → exported`; failed export leaves `reviewed` and a retryable export.
- Re-fetching the same business/field mask creates a new evidence snapshot and requires re-score; prior reports retain their evidence/checklist versions.
- Re-running the same evidence + checklist version is idempotent and does not duplicate scores/reports.

Reject invalid transitions and stale versions. A failed provider/PDF action preserves retryable state and visible evidence.

## Security and privacy model

- Single-operator scope. Every business, evidence, score and report query checks operator ownership; anonymous access is denied.
- Use one maintained operator auth mechanism with secure sessions. Worker may fetch/score/render but cannot change checklist weights or business inputs.
- Store the Places key server-side with API/referrer/IP restrictions where supported and enforce field masks/quota/timeouts. Validate responses and parameterize database access.
- Record audit for business authorization, evidence fetch, checklist changes, scoring, export and denied attempts. Keep API keys and evidence out of logs/public URLs.
- Use test keys/authorized businesses until production approval. Agree evidence retention/backup and API billing before live lookups.

## Product-specific safety / design decisions

- Only approved available Places fields are requested/stored; missing fields are labelled, not guessed.
- Score is deterministic and checklist/weight-versioned; no ranking guarantee is made.
- No scraping, automated profile edits, review manipulation or unsupported fields.
- PDF reports show evidence source/timestamp, missing data and limitations.

These decisions are recorded with Status, Context, Decision and Consequences in `adr/`.
