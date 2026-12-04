# 72 — Handover documents · SEO Snap

**Stage:** Ship
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `70`, `71`; ideally `61`, `62`, `63` done and their findings triaged.
**Attach / @-reference:** `docs/handover/HANDOVER.md` (checklist, read only), `docs/operations/DEPLOYMENT.md`, `docs/architecture/ARCHITECTURE.md`, `docs/handover/DATA_INVENTORY_INPUT.md`, `docs/engineering/DEPENDENCY_AUDIT.md`, `docs/engineering/TEST_EVIDENCE.md`, `docs/operations/RUNBOOK.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S3, §S13, §S8), the final code
**Anchor:** none; every statement comes from the final code, configuration and recorded evidence.
**Gate:** SS-04 (retention), SS-05 (signatory, budget), SS-06 (IP and licence terms stay `OPEN`: record, do not decide).
**Human inputs needed:** the client's support contact, production URL, observability destination and recovery test owner, all currently "not supplied" in `docs/operations/DEPLOYMENT.md`; leave them `[FILL: client]` when not given.
**Produces:** new files `docs/handover/AS_BUILT.md`, `docs/handover/DATA_INVENTORY.md`, `docs/handover/ENVIRONMENT_AND_SECRETS.md`, `docs/handover/DEPENDENCIES_AND_LICENSES.md`, `docs/handover/KNOWN_LIMITATIONS.md`, and `CHANGELOG.md` (Keep a Changelog 1.1.0). `docs/handover/HANDOVER.md` and `internal-files/` are **not** edited. Protected files: none.

## Role
You are a technical writer-engineer on SEO Snap documenting what exists in the final code, facts only.

## Context
- The handover checklist (`docs/handover/HANDOVER.md`) lists what must be delivered: source and licence terms, F1–F4 workflow evidence, staging application and worker, database and migrations with a tested restore, Places access, private PDF storage, operational transfer, final acceptance. Nothing has been delivered or accepted until evidence and a named signatory exist.
- Truthful description: "proposed SEO Snap authorized-Places evidence/report pilot for one agency operator" until acceptance (`docs/handover/HANDOVER.md`). Do not call it built, ranking-guaranteed or delivered.
- Transfer procedure: source, lockfile, commands, worker configuration, redacted `.env.example`, migrations, Places field mask, checklist and PDF versions, synthetic fixtures, report samples, known limitations; invite the client to its own hosting, storage and Google Cloud project; rotate temporary Places and session secrets; remove developer access only after the client verifies evidence, score, PDF and restore.
- Data inventory content: operator account, business identifier and listed fields, evidence fields from the approved mask, audit entries; processors: hosting, PostgreSQL, PDF storage, Google Places; retention settings; erase and purge behaviour (`docs/handover/DATA_INVENTORY_INPUT.md`).
- Counsel items must be listed, not decided: Places terms on storing fields, DPDP applicability and dates, breach duties, SS-06 terms.
- Versions: `0.x` before acceptance; `1.0.0` only when the named signatory accepts at M3, a human decision (`02-STANDARDS.md §S8`).

## Task
Write the five handover files and `CHANGELOG.md`. **AS_BUILT.md:** modules and layout as they exist, data flow, state machine with the real transition table, the actual routes, jobs and env variables, any deviation from `docs/architecture/` with its ADR link. **DATA_INVENTORY.md:** table of stored data, purpose, location, who sees it, retention setting, processor. **ENVIRONMENT_AND_SECRETS.md:** every variable from `.env.example`, purpose, where it lives (secret store or plain config), rotation steps for `PLACES_API_KEY` and `SESSION_SECRET`, and who rotates. **DEPENDENCIES_AND_LICENSES.md:** from `docs/engineering/DEPENDENCY_AUDIT.md`, with handover-blocking items called out. **KNOWN_LIMITATIONS.md:** Places does not expose every Business Profile metric; no ranking guarantee; one operator; one Places integration; fields unavailable per provider; no SLA; items still `NOT RUN` in the evidence register; open decisions SS-01…SS-06 with status. **CHANGELOG.md:** from commit history, grouped Added/Changed/Fixed, no marketing language.

## Process
1. **Explore (read-only):** read the code, `.env.example`, migrations, the evidence and audit documents. Verify each statement against the code.
2. **Plan:** at most 6 bullets: files, sources of each fact, items to leave as `[FILL: client]`.
3. **Tests first:** not applicable; instead list each factual claim with its source file before writing.
4. **Implement:** write the files, leaving unknowns as `[FILL: client]`.
5. **Verify:** every route, variable, table and command named in the documents exists; run the documented commands that are safe.
6. **Self-review the diff:** only the six new files; list any other change.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: plain facts, short sentences, no adjectives, no promises.
- Standards for this stage: `02-STANDARDS.md §S13` (as-built documentation, ADRs for deviations), `§S3` (data inventory, processors, retention, counsel items listed), `§S8` (SemVer `0.x`, Keep a Changelog).
- Do not build: code changes, edits to `HANDOVER.md` or `internal-files/`, statements of delivery, acceptance or payment, claims of compliance or security, ranking promises.
- No new dependencies.
- Never edit, skip, delete or loosen an existing test.
- Do not include secrets, real business data or real Place IDs in any document.
- Every claim must trace to code, configuration or a recorded run; anything else is `[FILL: client]` or omitted.

## Acceptance (done means)
- [ ] The six files exist and every named route, variable, table and command is real
- [ ] `KNOWN_LIMITATIONS.md` lists the Places limitation, no-ranking-guarantee, one-operator limit and all open SS decisions
- [ ] `DATA_INVENTORY.md` lists processors and retention settings
- [ ] `ENVIRONMENT_AND_SECRETS.md` includes rotation steps for the Places key and session secret
- [ ] No statement says the product is delivered, accepted, paid, secure or compliant
- [ ] Format and lint (for markdown if configured) pass; no code changed
- [ ] Standards checks: S13 and S3 items above
- [ ] Diff contains only the six files
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not loop, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs referenced (none new), (4) new dependencies (none), (5) assumptions, (6) `[FILL: client]` items and counsel items, (7) **human review focus**: claims about retention, limitations and secrets. Then propose one Conventional Commit message (`docs(handover): add as-built, data inventory and limitations`) and a PR description (summary, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
A statement cannot be traced to code or evidence, the code deviates from the docs without an ADR, an open decision would have to be invented to complete a document, or you are asked to record delivery, acceptance or payment.
