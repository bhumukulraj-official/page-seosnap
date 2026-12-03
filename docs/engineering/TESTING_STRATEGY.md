# Testing and acceptance — SEO Snap

Status: **cases defined; execution not yet recorded**. Use approved Places test access, synthetic/authorized businesses and checklist fixtures. Every case needs fixture, environment, provider mode, result, timestamp, reviewer and sanitized evidence.

## Feature acceptance cases

| ID | Feature | Pass case | Fail case |
|---|---|---|---|
| SS-F1-P / SS-F1-F | Business input | **Pass:** the operator saves a valid authorized identifier and sees the input source/authorization record. | **Fail:** invalid/ambiguous identifier leaves no report; worker/anonymous cannot create/authorize or read another operator's business. |
| SS-F2-P / SS-F2-F | Places evidence | **Pass:** the approved field mask returns available fields and stores source/timestamp plus a missing-field list. | **Fail:** denied key, quota, not-found, timeout or malformed response leaves retryable evidence state and no score; no scraping/unsupported field occurs; worker cannot change weights; cross-operator evidence is denied. |
| SS-F3-P / SS-F3-F | Deterministic score | **Pass:** the score and per-check results match the approved checklist/weights and missing-data rule. | **Fail:** invalid weights/checklist or missing evidence leaves the report unscored; missing fields are not guessed or presented as negative facts unless approved; worker cannot edit weights; cross-operator scores are denied. |
| SS-F4-P / SS-F4-F | Evidence PDF | **Pass:** the PDF contains business/identifier, score/version, evidence/source/timestamp, missing data and limitations. | **Fail:** no scored report is a true empty state; PDF failure is retryable and leaves evidence/score unchanged; anonymous/cross-operator export is denied; re-export does not duplicate the report. |

## Evidence, scoring and version checks

- Verify every transition in `PILOT_SPEC.md` §"State and action rules", including provider failure, re-fetch and failed export.
- Hand-calculate at least one score with present and missing fields; verify weights, labels and total.
- Re-fetch the same business/field mask and confirm a new evidence snapshot requires re-score; prior reports retain their versions.
- Re-run the same evidence + checklist version and confirm no duplicate scores/reports.

## Security and operational checks

- Anonymous/cross-operator users cannot read business inputs, evidence, scores or reports; worker cannot change checklist/weights.
- Places key and business/evidence data are absent from logs/public URLs; quota and retention are verified.
- Staging smoke, backup restore and one representative business/evidence/score/PDF verification are recorded before M3.

## Release gate / evidence register

No unresolved critical/high security, cross-operator access, scoring-integrity, quota or data-loss defect is accepted. The agency operator approves F1–F4, Places fields/quota/checklist/PDF rules and exclusions. All current results are **NOT RUN**.

| Evidence item | Required record |
|---|---|
| Test execution | Test ID, fixture ID, environment, provider mode, result, timestamp and reviewer |
| Evidence/score evidence | Place/field mask, source/timestamp, missing fields and expected vs actual score |
| PDF evidence | Report ID/version, template, evidence/limitations and retry result |
| Handover | Accepted limitations, retention owner and client signatory |
