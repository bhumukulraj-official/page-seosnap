# Pilot specification — SEO Snap

Status: **Proposed for client confirmation**. Price: **₹27,000**. Buyer: local-business marketing agency. This file supplies the BRD, FRD-level behavior and open-decision register. `PRD.md` remains the feature source; `SCOPE.md` remains the commercial boundary.

## 1. Business requirements (BRD)

### Business need, payer and current workflow

Agencies manually inspect Google Business Profiles and assemble local-SEO evidence into reports. The buyer is one agency operator; the buyer pays the studio **₹27,000** and pays Google Places, hosting and API usage directly. Today the operator searches for a business, copies available profile fields into a checklist and writes a PDF manually. The job is to accept a business identifier/authorized inputs, fetch available Places fields, compute a deterministic score and export an evidence/missing-data PDF. The buyer can show a repeatable profile checklist and exactly which fields were unavailable. Success means F1–F4 pass, the score matches the approved checklist/weights, missing data is labelled rather than guessed and no ranking guarantee is made.

Current cost baseline to confirm before M1: reports per month, agency preparation minutes, Places API usage/spend and current reporting-tool cost. No numeric ranking, lead or time-saving claim is made.

### Constraints and assumptions

One agency operator, one business per report, one Places integration, one checklist/weight version and one production environment. No ranking guarantee, review manipulation, automated profile edits or unsupported Places fields. The client supplies Places key/quota/fields, checklist version/weights, missing-data labels, PDF template and evidence retention.

## 2. FRD-level behavior

### Roles and permissions

- **Agency operator:** the only human role. Enters/authorizes the business identifier, configures the checklist, runs the report, reviews evidence and exports PDF.
- **Worker/service:** calls Places within quota, stores available fields and computes score/missing-data labels/PDF; cannot change checklist weights or invent missing values.
- **Anonymous/public:** no access to business inputs, Places evidence, scores or reports.

### F1 — Accept business identifier and authorized inputs

- **Actor:** Operator.
- **Input:** business name/Place ID or approved search identifier, authorization confirmation and optional client-supplied fields.
- **Output:** `Business` with identifier, input source and authorization record.
- **Validation:** required identifier, bounded fields, operator authorization and no private-network/URL ingestion; duplicate identifier handling under SS-01.
- **Empty state:** no business shows an input form and no score/report.
- **Error state:** invalid/ambiguous identifier leaves no report and shows a retryable error.
- **Permission failure:** worker/anonymous cannot create/authorize or read another operator's business.

### F2 — Fetch available Places fields

- **Actor:** Worker; operator configures key/fields.
- **Input:** approved Place ID/identifier, Places API key reference, field mask and quota.
- **Output:** `EvidenceSnapshot` with available fields, source/timestamp and missing-field list.
- **Validation:** only approved Places fields, key/quota limits and response schema; no scraping or unsupported fields.
- **Empty state:** no evidence shows a true empty snapshot and a fetch action.
- **Error state:** denied key, quota/timeout or not-found leaves a visible retryable evidence state and no score.
- **Permission failure:** worker cannot change checklist/weights; anonymous/cross-operator evidence is denied.

### F3 — Compute deterministic score

- **Actor:** Worker; operator reviews.
- **Input:** evidence snapshot, checklist version, weights and missing-data rule.
- **Output:** `Score` with total, per-check result, weight/version and missing-data labels.
- **Validation:** only available evidence is scored; missing fields follow SS-03 and are not treated as negative facts unless the approved rule says so.
- **Empty state:** no checklist/evidence shows no score and a configuration action.
- **Error state:** invalid weights/checklist or missing evidence leaves the report unscored and retryable.
- **Permission failure:** worker cannot edit weights; anonymous/cross-operator scores are denied.

### F4 — Export evidence/missing-data PDF

- **Actor:** Operator.
- **Input:** reviewed score, evidence snapshot, missing-data labels, PDF template and export action.
- **Output:** `Report` PDF with business/identifier, score/version, evidence/source/timestamp, missing data and limitations.
- **Validation:** only the operator's business is exported; template fields are bounded; export is idempotent by report ID/version.
- **Empty state:** no scored report produces a true empty export state.
- **Error state:** PDF failure is visible/retryable and does not alter evidence/score.
- **Permission failure:** anonymous/cross-operator export is denied.

### State and action rules

`input_ready → evidence_fetched → scored → reviewed → exported`

- Valid identifier/authorization: creates `input_ready`; invalid/ambiguous input creates no report.
- Successful Places fetch: `input_ready → evidence_fetched`; provider failure leaves `input_ready` with retryable evidence state.
- Successful score: `evidence_fetched → scored`; checklist/weight edits create a new version and require re-score.
- Operator review: `scored → reviewed`; successful export: `reviewed → exported`; failed export leaves `reviewed` and a retryable export.
- Re-fetching the same business/field mask creates a new evidence snapshot and requires re-score; prior reports retain their evidence/checklist versions.
- Re-running the same evidence + checklist version is idempotent and does not duplicate scores/reports.

## 3. Open decisions

| ID | Decision | Owner | Status | Due gate / build impact |
|---|---|---|---|---|
| SS-01 | Business identifier/Place ID input, authorization and duplicate handling | Client agency operator | **Open — blocker** | M1; blocks F1 |
| SS-02 | Places API key, quota, field mask, billing and sandbox/live access | Client agency operator + provider | **Open — blocker** | M1; blocks F2 |
| SS-03 | Checklist version, weights, missing-data labels and scoring treatment | Client agency operator | **Open — blocker** | M1; blocks F3 |
| SS-04 | PDF template, evidence/source fields, limitations and retention | Client agency operator | **Open — blocker** | M2; blocks F4 |
| SS-05 | Representative businesses/fixtures, acceptance signatory and API usage budget | Client owner | **Open — blocker** | M2/M3; blocks acceptance |
| SS-06 | Tax treatment, revisions, warranty/support/cancellation/IP | Studio lead + Client owner | **Open — commercial gate** | Blocks quote/contract |

Unresolved identifier, Places, checklist, PDF and acceptance-owner items must be closed before a development prompt is treated as build-ready.
