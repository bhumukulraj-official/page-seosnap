# Product requirements — SEO Snap

Status: proposed for client confirmation. Budget envelope: ₹27,000. BRD, per-feature behavior and open decisions: `PILOT_SPEC.md`.

## Business need and payer

Agencies manually inspect Google Business Profiles and assemble local-SEO evidence into reports. The buyer is one agency operator; the buyer pays the studio **₹27,000** and pays Google Places, hosting and API usage directly. Today the operator searches for a business, copies available profile fields into a checklist and writes a PDF manually. The job is to accept a business identifier/authorized inputs, fetch available Places fields, compute a deterministic score and export an evidence/missing-data PDF. The buyer can show a repeatable profile checklist and exactly which fields were unavailable.

## Users and intended result

- **Agency operator:** the only human role. Enters/authorizes the business identifier, configures the checklist, runs the report, reviews evidence and exports PDF.
- **Worker/service:** calls Places within quota, stores available fields and computes score/missing-data labels/PDF; cannot change weights or invent values.
- **Anonymous/public:** no access. See `PILOT_SPEC.md` for the permission matrix.

## Pilot functional requirements

1. **F1:** Accept a business identifier/Place ID and authorization record.
2. **F2:** Fetch only approved, available Google Places fields with key/quota/field-mask controls and evidence/missing-field snapshots.
3. **F3:** Compute a deterministic score using a versioned checklist/weights and explicit missing-data labels.
4. **F4:** Export an evidence/missing-data PDF with source/timestamp, score/version and limitations.

## Main user journey

The operator enters/authorizes a business and configures the checklist. The worker fetches approved Places fields and records missing data. The app computes the score, the operator reviews evidence and exports the PDF. Provider failure remains visible and no score is produced. No ranking guarantee or profile edit occurs.

Domain lifecycle proposal: `input_ready → evidence_fetched → scored → reviewed → exported`.

## Acceptance and success evidence

- Demonstrate F1–F4 using the pass/fail cases in `../engineering/TESTING_STRATEGY.md`; retain sanitized evidence in the handover checklist.
- Prove Places key/quota/field restrictions, provider failure, missing-data labels, hand-calculated scores and idempotent evidence/report versions.
- Prove worker/anonymous cannot change weights/access another operator's reports and no scraping or unsupported field occurs.
- No ranking guarantee, review manipulation, automated profile edits or unsupported Places fields. Agree numeric targets using representative authorized businesses before acceptance.

## Dependencies and launch constraints

- The client supplies Places key/quota/fields, checklist version/weights, missing-data labels, PDF template and evidence retention (`PILOT_SPEC.md` §3).
- One agency operator, one business per report, one Places integration, one checklist/weight version and one production environment.
- No ranking guarantee, review manipulation, automated profile edits or unsupported Places fields.

## Non-functional baseline

Use HTTPS, server-side restricted API keys, least-privileged operator access, quota/timeouts, input limits and audit trails for important writes. UI must expose empty/loading/error states, keyboard-accessible controls and mobile-readable evidence/report screens. Baseline workload is one operator/report, not a local-SEO platform. Availability, response-time and recovery SLAs are not sold at this price.

## Decisions required before build

See `PILOT_SPEC.md` §3. SS-01 through SS-05 are unresolved build/acceptance blockers; SS-06 is a commercial gate.
