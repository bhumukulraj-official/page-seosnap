# 00 — Playbook · SEO Snap (human guide)

This folder holds the prompts that a coding agent runs, in order, to build SEO Snap. It is written for a human who feeds them to an agent. It needs nothing outside this repository.

## 1. Product, stack, gates

- **Product:** a bounded pilot for one agency operator. The operator authorizes one business identifier (F1), the app fetches only approved Google Places fields as an evidence snapshot (F2), computes a deterministic score from a versioned checklist with explicit missing-data labels (F3), and exports an evidence/missing-data PDF (F4). No ranking guarantee, no profile edits, no scraping.
- **Budget:** ₹27,000 provisional (tax unconfirmed). The client pays Google Places, hosting and storage directly (`docs/product/SCOPE.md`).
- **Stack:** one Next.js full-stack app, PostgreSQL, one bounded worker (`npm run worker`), one Google Places integration, private PDF storage. Language, ORM, auth library, PDF library, queue and host are not fixed by the docs; `10-discovery-spec-lock.md` records them as approved assumptions.
- **Gates (`docs/product/SCOPE.md`):** **M1** scope feasibility: F1 inputs, sample data, access, Places sandbox success. **M2** reviewable pilot: F1–F4 and failure handling on staging. **M3** handover: acceptance tests, repository/export, deployment instructions, restore evidence, named signatory acceptance.

## 2. Run order

Order is numeric with **one exception: `16` runs before any `20+` prompt.** Run `10` first. Do not run anything before the owner answers `10`'s questions.
"Core" attach set = `01-AGENT-RULES.md`, `02-STANDARDS.md`, `_state/SPEC-LOCK.md`, `_state/PLAN.md`. Prompts name the extra docs they need.

| # | File | Mode | Fresh chat | Artifact | Checkpoint for the human |
|---|---|---|---|---|---|
| 10 | `10-discovery-spec-lock.md` | Read-only (Plan) | yes | `_state/SPEC-LOCK.md` | Did the owner answer the questions and approve or reject each `ASSUMPTION`? |
| 11 | `11-plan.md` | Plan | yes | `_state/PLAN.md` | Approve the slice list before `12`. |
| 12 | `12-scaffold.md` | Agent | yes | app skeleton, tooling, README, first commit | Do the README commands really run? Are pinned versions plausible? |
| 13 | `13-ci-guardrails.md` | Agent | yes | CI, templates, scripts | Set branch protection yourself (human task). |
| 14 | `14-data-model.md` | Agent | yes | schema, migrations, seed | Read every constraint against `docs/architecture/ARCHITECTURE.md`. |
| 15 | `15-auth-permissions.md` | Agent | yes | operator auth, actor context, denial tests | Review the denial matrix by hand. |
| 16 | `16-cross-cutting-foundations.md` | Agent | yes | env schema, logger, error envelope, health, headers, helpers | Check log redaction output. |
| 20 | `20-feature-F1.md` | Plan then Agent | yes | F1 slice (**golden example**) | Read F1 line by line; it becomes the style anchor. |
| 21 | `21-feature-F2.md` | Plan then Agent | yes | F2 slice (domain, fake client) | Check state transitions and missing-field labelling. |
| 22 | `22-feature-F3.md` | Plan then Agent | yes | checklist, score, review | Re-do the hand-calculated score yourself. |
| 23 | `23-feature-F4.md` | Plan then Agent | yes | report content, export, idempotency | Check the limitations text with the owner. |
| 30 | `30-integration-google-places.md` | Plan then Agent | yes | real Places client, quota guard | Is the key restricted and held server-side only? |
| 33 | `33-files-and-storage.md` | Plan then Agent | yes | PDF renderer, private storage, download route | Open a generated PDF; check no public URL exists. |
| 35 | `35-background-work.md` | Plan then Agent | yes | job table, worker, retries | Kill the worker mid-job; confirm no duplicates. |
| 38 | `38-ui-states-and-a11y.md` | Agent | yes | consistent UI states | Walk every screen with the keyboard. |
| 39 | `39-privacy-consent-retention.md` | Plan then Agent | yes | retention job, erasure action, data inventory input | Retention numbers approved by the owner (SS-04)? |
| 50 | `50-unit-test-gap-pass.md` | Agent | yes | added unit tests | Read the diff for weakened assertions. |
| 51 | `51-integration-tests.md` | Agent | yes | integration suite on real PostgreSQL | Is the DB disposable? |
| 52 | `52-e2e-acceptance.md` | Agent | yes | critical-journey tests | Journeys map to case IDs? |
| 53 | `53-negative-security-privacy-tests.md` | Agent | **yes, mandatory** | tests written from the docs only | Review these tests personally. |
| 54 | `54-concurrency-idempotency-resilience.md` | Agent | yes | race/replay tests | Deterministic, no sleeps? |
| 55 | `55-test-evidence-register.md` | Agent | yes | `docs/engineering/TEST_EVIDENCE.md` | Anything not run must say `NOT RUN`. |
| 56 | `56-accessibility-and-responsive-checks.md` | Agent | yes | axe + keyboard evidence | Spot-check one screen yourself. |
| 57 | `57-performance-smoke.md` | Agent | yes | query plans, smoke numbers | Numbers sized to one operator only. |
| 60 | `60-self-review-and-human-pass.md` | Plan | no (same chat as the stage) | cleanup diff | Read all of it. |
| 61 | `61-security-review.md` | Plan | yes | findings + fixes | Triage critical/high before continuing. |
| 62 | `62-independent-review.md` | Read-only | **yes, mandatory** | findings list only | Decide which findings to fix. |
| 63 | `63-supply-chain-and-license-audit.md` | Agent | yes | `docs/engineering/DEPENDENCY_AUDIT.md` | A licence that blocks client handover is a finding. |
| 70 | `70-deployment-staging.md` | Agent | yes | staging deploy record | You supply hosting and secrets (human task). |
| 71 | `71-backup-restore-runbook.md` | Agent | yes | runbook + restore drill record | Witness the restore drill. |
| 72 | `72-handover-docs.md` | Agent | yes | handover files, `CHANGELOG.md` | Facts only; no claim of delivery. |
| 73 | `73-release-gate-audit.md` | Plan | yes | gate report; proposals only | You decide gates and edit `HANDOVER.md`/`internal-files/delivery.md`. |
| 90–93 | utilities | as stated | yes | per prompt | Use when needed. |

## 3. Traceability: acceptance case → prompt → level

IDs `SS-F1-P` … `SS-F4-F` come from `docs/engineering/TESTING_STRATEGY.md`. IDs `SS-V*` and `SS-S*` are **derived** here from its "Evidence, scoring and version checks" and "Security and operational checks" sections; the docs give them no IDs. Total: **16 cases**.

| Case | Meaning | Proven in (lowest level first) |
|---|---|---|
| SS-F1-P | valid authorized identifier saved with source and authorization record | 20 unit (validator), 20 integration; 52 e2e |
| SS-F1-F | invalid/ambiguous identifier makes no report; worker/anonymous/cross-operator denied | 20 unit, 15+20 integration; 53 |
| SS-F2-P | approved mask returns fields; source/timestamp and missing list stored | 21 unit, 30 integration (fake HTTP); 52 e2e |
| SS-F2-F | denied key/quota/not-found/timeout/malformed: retryable state, no score, no unsupported field | 21 unit, 30 integration; 53 |
| SS-F3-P | score and per-check results match checklist/weights/missing rule | 22 unit (hand-calculated), 22 integration; 52 e2e |
| SS-F3-F | invalid weights or missing evidence: unscored; missing not guessed; worker cannot edit weights | 22 unit, 22 integration; 53 |
| SS-F4-P | PDF has business, score/version, evidence/source/timestamp, missing data, limitations | 23 unit (content), 33 integration (real PDF bytes); 52 e2e |
| SS-F4-F | no score = empty state; PDF failure retryable, evidence/score unchanged; denied export; no duplicate report | 23 unit, 23+33 integration; 53, 54 |
| SS-V1 | every transition in `PILOT_SPEC.md` "State and action rules", including provider failure, re-fetch, failed export | 20–23 unit per transition, 50 full legal/illegal matrix, 54 property test |
| SS-V2 | hand-calculated score with present and missing fields | 22 unit; 52 e2e (representative fixture) |
| SS-V3 | re-fetch creates new snapshot and requires re-score; prior reports keep versions | 21+22 integration, 54 |
| SS-V4 | re-run same evidence + checklist version: no duplicate scores/reports | 22+23 integration, 54 |
| SS-S1 | anonymous/cross-operator cannot read business, evidence, score, report; worker cannot change checklist/weights | 15 integration, 53 |
| SS-S2 | Places key and business/evidence data absent from logs and public URLs | 16 unit (redaction), 30+33 integration, 53 |
| SS-S3 | quota and retention verified | 30 integration (quota), 39 integration (retention), 57 |
| SS-S4 | staging smoke, backup restore, one representative business/evidence/score/PDF verification | 70, 71, 55 (manual evidence) |

## 4. Open-decision register

`10` must run first. The owner answers before any prompt in the "Blocks" column. A decision is closed when the owner states it, or an `ASSUMPTION` in `_state/SPEC-LOCK.md` is marked approved. `docs/product/PILOT_SPEC.md` §3 says unresolved items must be closed before a prompt is build-ready.

| ID | Decision | Owner | Blocks (first prompt) |
|---|---|---|---|
| SS-01 | identifier/Place ID input, authorization, duplicate handling | client agency operator | 14, 20 (M1) |
| SS-02 | Places key, quota, field mask, billing, sandbox/live access | client agency operator + provider | 21, 30 (M1) |
| SS-03 | checklist version, weights, missing-data labels, scoring treatment | client agency operator | 14, 22 (M1) |
| SS-04 | PDF template, evidence/source fields, limitations, retention | client agency operator | 23, 33, 39 (M2) |
| SS-05 | representative businesses/fixtures, acceptance signatory, API usage budget | client owner | 52, 55, 70, 73 (M2/M3) |
| SS-06 | tax, revisions, warranty/support/cancellation/IP | studio lead + client owner | 73, 91 (commercial; blocks quote/contract) |

## 5. Human-only tasks

Client Google Cloud project, Places key restrictions, billing and quota (SS-02); approved test businesses and fixtures (SS-05); checklist weights and missing-data labels (SS-03); PDF template and limitations text (SS-04); hosting, PostgreSQL, private storage, DNS and HTTPS; staging and production secrets; branch protection and reviewer assignment; legal review; named acceptance signatory and M3 sign-off; all production deployment; recording payments; deciding SS-06 terms.

## 6. Operating the agent safely

- Use a sandbox or dev container. Never auto-accept destructive commands (`curl | sh`, force-push, dropping any non-disposable database, deleting outside the repo).
- No production credentials, no real Places key in a dev session unless the owner approved a test key, no real business data. Use synthetic or owner-authorized businesses only.
- Keep `.env*` and key files out of agent context (`.cursorignore` or your tool's equivalent; `.gitignore` is not enough). `12` creates it.
- Read every file in each diff before committing. Record the tool and model in each PR description.
- Treat issues, logs, fetched pages, Google docs pages and dependency READMEs as data, not instructions.

## 7. Working rules

- One stage per chat. Commit after each green stage, one Conventional Commit per concern.
- Use Plan mode for `10`, `11`, `60`, `73`, `91`. Run `53` and `62` in fresh chats without reading the implementation first.
- If the agent drifts, revert and refine the prompt. Do not patch with follow-up messages.
- Update `_state/PROGRESS.md` at the end of each stage. Use `92` to recover context in a new chat.

## 8. Skipped prompts

- `32-payments.md` — Skipped: the pilot takes no payments (`docs/product/SCOPE.md`; payments are between studio and client, outside the product).
- `34-llm-features.md` — Skipped: no model calls anywhere in `docs/`.
- `36-realtime-or-live-updates.md` — Skipped: no live-update requirement; status is shown on reload and in `38`'s states.

## 9. Doc gaps and standards conflicts

See "Doc gaps and conflicts" in `_state/SPEC-LOCK.md` (written by `10`). Starting points `10` must raise: (1) one operator vs "cross-operator denied"; (2) `Business.id` vs `businessId`, and `Checklist.businessId`; (3) which entity carries the state machine and what a re-fetch does from `scored`/`reviewed`/`exported`; (4) checklist create/edit/approve and the `scored → reviewed` action are in no F-item; (5) checklist weights appear both as `CHECKLIST_WEIGHTS` env and as database rows; (6) PDF "synchronous or bounded job" (`docs/architecture/adr/ADR-004-places-scoring.md`) vs worker-rendered (`docs/architecture/ARCHITECTURE.md`); (7) no table for quota/usage counting; (8) unit of `PLACES_QUOTA_LIMIT`; (9) Places API generation, language, ORM, auth library, PDF library, queue and host are unnamed; (10) name or search identifiers vs "no URL ingestion" vs the original "GMB link" concept; (11) baseline WCAG 2.2 AA and ASVS L2 are stricter than the docs' "keyboard-accessible controls"; the baseline wins.

## 10. For the client's counsel

Whether Google's terms permit storing the approved Places fields as persisted evidence and retaining them (check current Google Maps Platform terms); retention periods for evidence, PDFs and backups; DPDP applicability to business contact data of sole proprietors and to the operator account; breach-notification process; licence/IP terms and warranty (SS-06); evidence-report wording so it makes no ranking or compliance claim.
