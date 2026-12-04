# Progress ledger · SEO Snap

Build agents update this file at the end of every stage. Statuses: `NOT STARTED`, `IN PROGRESS`, `DONE`, `BLOCKED`. Case status: `NOT RUN`, `PASS`, `FAIL`. Never mark a case `PASS` without a recorded run in `docs/engineering/TEST_EVIDENCE.md`.

## Prompts

| Prompt | Stage | Status | Commit / PR | Notes |
|---|---|---|---|---|
| 10-discovery-spec-lock | Start | NOT STARTED | | |
| 11-plan | Start | NOT STARTED | | |
| 12-scaffold | Start | NOT STARTED | | |
| 13-ci-guardrails | Start | NOT STARTED | | |
| 14-data-model | Start | NOT STARTED | | |
| 15-auth-permissions | Start | NOT STARTED | | |
| 16-cross-cutting-foundations | Start | NOT STARTED | | |
| 20-feature-F1 | Build | NOT STARTED | | |
| 21-feature-F2 | Build | NOT STARTED | | |
| 22-feature-F3 | Build | NOT STARTED | | |
| 23-feature-F4 | Build | NOT STARTED | | |
| 30-integration-google-places | Build | NOT STARTED | | |
| 33-files-and-storage | Build | NOT STARTED | | |
| 35-background-work | Build | NOT STARTED | | |
| 38-ui-states-and-a11y | Build | NOT STARTED | | |
| 39-privacy-consent-retention | Build | NOT STARTED | | |
| 50-unit-test-gap-pass | Test | NOT STARTED | | |
| 51-integration-tests | Test | NOT STARTED | | |
| 52-e2e-acceptance | Test | NOT STARTED | | |
| 53-negative-security-privacy-tests | Test | NOT STARTED | | |
| 54-concurrency-idempotency-resilience | Test | NOT STARTED | | |
| 55-test-evidence-register | Test | NOT STARTED | | |
| 56-accessibility-and-responsive-checks | Test | NOT STARTED | | |
| 57-performance-smoke | Test | NOT STARTED | | |
| 60-self-review-and-human-pass | Review | NOT STARTED | | |
| 61-security-review | Review | NOT STARTED | | |
| 62-independent-review | Review | NOT STARTED | | |
| 63-supply-chain-and-license-audit | Review | NOT STARTED | | |
| 70-deployment-staging | Ship | NOT STARTED | | |
| 71-backup-restore-runbook | Ship | NOT STARTED | | |
| 72-handover-docs | Ship | NOT STARTED | | |
| 73-release-gate-audit | Ship | NOT STARTED | | |

Utilities `90`–`93` are run on demand and are not tracked here. Skipped: `32`, `34`, `36` (see `00-PLAYBOOK.md` §8).

## Acceptance cases

`SS-F1-P` … `SS-F4-F` are from `docs/engineering/TESTING_STRATEGY.md`. `SS-V*` and `SS-S*` are derived from its "Evidence, scoring and version checks" and "Security and operational checks" sections.

| Case | Owning prompt(s) | Level | Status |
|---|---|---|---|
| SS-F1-P | 20; 52 | unit, integration; e2e | NOT RUN |
| SS-F1-F | 20, 15; 53 | unit, integration | NOT RUN |
| SS-F2-P | 21, 30; 52 | unit, integration; e2e | NOT RUN |
| SS-F2-F | 21, 30; 53 | unit, integration | NOT RUN |
| SS-F3-P | 22; 52 | unit, integration; e2e | NOT RUN |
| SS-F3-F | 22; 53 | unit, integration | NOT RUN |
| SS-F4-P | 23, 33; 52 | unit (content), integration (real PDF); e2e | NOT RUN |
| SS-F4-F | 23, 33; 53, 54 | unit, integration | NOT RUN |
| SS-V1 | 20–23, 50, 54 | unit, property | NOT RUN |
| SS-V2 | 22; 52 | unit; e2e | NOT RUN |
| SS-V3 | 21, 22, 54 | integration | NOT RUN |
| SS-V4 | 22, 23, 54 | integration | NOT RUN |
| SS-S1 | 15, 53 | integration | NOT RUN |
| SS-S2 | 16, 30, 33, 53 | unit, integration | NOT RUN |
| SS-S3 | 30, 39, 57 | integration | NOT RUN |
| SS-S4 | 70, 71, 55 | manual evidence on staging | NOT RUN |

## Decisions and deviations

(none yet; add `date · decision · reason · approver · ADR link`)
