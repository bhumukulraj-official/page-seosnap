# Handover — SEO Snap

**Handover checklist. No delivery, payment, source transfer or client acceptance has occurred.** Budget: ₹27,000 provisional, not proof of paid work.

## Deliverable register

| Item | Current status | Evidence required |
|---|---|---|
| Approved request/quote/agreement | Not supplied | Signed scope, price/tax, revisions, support and schedule |
| Source repository and license/IP terms | Not built / not agreed | Real repository/archive, version/commit, dependency notices |
| F1–F4 workflow | Not implemented | Sanitized demonstration and pass/fail evidence for business authorization, Places evidence, deterministic score and PDF report |
| Live/staging application and worker | Not deployed | HTTPS URL, operator access and smoke result |
| Database/schema and migrations | Proposed only | Migration files, export and tested isolated restore |
| Google Places access | Not configured | Client-authorized key/project, field mask/quota/billing and rotated credentials |
| Private PDF report storage | Not configured | PDF sample, evidence/source/limitations, access policy and retention |
| Operational transfer | Not performed | Commands, worker/queue, monitoring, backup owner and incident runbook |
| Final client acceptance | Not recorded | Named agency operator/owner signatory and approval date |

## Product-specific artifacts to verify

- Authorized business identifier/Place ID with duplicate handling and authorization evidence.
- Available Places fields with approved key/quota/field mask/billing and evidence snapshot; missing fields are labelled, not invented.
- Versioned checklist/weights and hand-checked deterministic score with missing-data treatment.
- PDF report with evidence/source fields, limitations and retention; failed PDF is retryable.
- Permission evidence: no scraping, profile edit, review manipulation or ranking claim; operator/cross-business access is controlled.

## Open integration/compliance gates

- SS-01: business identifier/Place ID input, authorization and duplicate handling — Client agency operator — **Open — blocker**.
- SS-02: Places API key, quota, field mask, billing and sandbox/live access — Client agency operator + provider — **Open — blocker**.
- SS-03: checklist version, weights, missing-data labels and scoring treatment — Client agency operator — **Open — blocker**.
- SS-04: PDF template, evidence/source fields, limitations and retention — Client agency operator — **Open — blocker**.
- SS-05: representative businesses/fixtures, acceptance signatory and API usage budget — Client owner — **Open — blocker**.
- SS-06: tax, revisions, warranty/support/cancellation and IP terms — Studio lead + Client owner — **Open — commercial gate**.

## Source and access transfer procedure

Transfer the actual source, lockfile, proposed commands, worker configuration, redacted `.env.example`, migrations, Places field mask, checklist/PDF versions, synthetic fixtures, report samples and known limitations. Invite the client to its own hosting, storage and Google Cloud project rather than emailing passwords. Rotate temporary Places/session secrets and remove developer access only after the client verifies evidence, score, PDF and restore. Confirm business/evidence/checklist/score/PDF export, retention and deletion obligations.

## Acceptance evidence and publication

Retain sanitized F1–F4 pass/fail records, Places mode, business/evidence/checklist/report IDs, hand-check results, environment and reviewer/timestamp in `../engineering/TESTING_STRATEGY.md`. Current truthful description: **proposed SEO Snap authorized-Places evidence/report pilot for one agency operator**. Do not call it built, ranking-guaranteed or delivered until real evidence and client acceptance exist. A public case study needs explicit consent, scrubbed business/evidence data, licensed assets and real links; publish a curated draft, not this private handover bundle.

## Required decisions before contract

Name the acceptance owner; confirm business authorization/Places access/checklist/scoring/PDF/retention, API budget, supported environment, exclusions and tax; agree warranty/support/revision count, final IP/license terms and payment release criteria. Document unresolved limitations before acceptance instead of treating unchecked tasks as delivered.
