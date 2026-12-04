# 10 — Discovery and spec lock · SEO Snap

**Stage:** Start
**Mode:** Read-only review (Plan)  ·  **Fresh chat:** yes
**Run after:** nothing. This is the first prompt. Artifacts that must exist: the repo docs under `docs/` and `internal-files/`.
**Attach / @-reference:** `docs/product/PILOT_SPEC.md`, `docs/product/PRD.md`, `docs/product/SCOPE.md`, `docs/architecture/ARCHITECTURE.md`, `docs/architecture/adr/`, `docs/architecture/INTEGRATION_CONTRACT.md`, `docs/engineering/TESTING_STRATEGY.md`, `docs/operations/DEPLOYMENT.md`, `docs/handover/HANDOVER.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md`
**Anchor:** none yet
**Gate:** none (this prompt creates the gate ledger for SS-01…SS-06)
**Human inputs needed:** the owner (client agency operator) must be reachable to answer the questions below; the studio lead for SS-06.
**Produces:** `_state/SPEC-LOCK.md` only. No code, no other file. No protected file changes.

## Role
You are a staff engineer and business analyst on SEO Snap, a Next.js + PostgreSQL + Google Places pilot, locking the spec before any code exists.

## Context
- Nothing is built. Every doc is "proposed" (`docs/architecture/ARCHITECTURE.md` status line).
- Open decisions: SS-01 identifier/duplicates (blocks F1), SS-02 Places key/quota/mask/billing (F2), SS-03 checklist/weights/missing-data (F3), SS-04 PDF template/limitations/retention (F4), SS-05 fixtures/signatory/API budget (acceptance), SS-06 commercial terms (`docs/product/PILOT_SPEC.md` §3).
- Roles: operator (only human), worker (cannot change weights or business inputs), anonymous (no access).
- State flow: `input_ready → evidence_fetched → scored → reviewed → exported`.
- Risk flags to confirm: PAYMENTS no, LLM no, FILE_UPLOAD no, EXTERNAL_FETCH no (fixed Places host; URLs rejected unless SS-01 says otherwise), INBOUND_WEBHOOK no, PERSONAL_DATA yes (operator account, possible business contact fields), SENSITIVE_DATA no, MINORS no, MULTI_TENANT no, SCHEDULER yes (worker, retention job), REALTIME no, PDF_OR_DOCX_EXPORT yes, PUBLIC_UI no (login only), EXTERNAL_API_EXPOSED no.
- Budget ₹27,000; the client pays Places, hosting and storage directly (`docs/product/SCOPE.md`).

## Task
Write `_state/SPEC-LOCK.md` with these sections:
1. **Decision ledger:** SS-01…SS-06, each with status `OPEN` / `CLOSED` / `ASSUMED`, owner, first prompt it blocks (use the table in `00-PLAYBOOK.md` §4).
2. **Assumptions**, each marked `ASSUMPTION — needs owner approval` with an ID, a conservative default and the prompts that rely on it:
   - A-01 TypeScript strict mode (the docs do not name the language).
   - A-02 Prisma ORM (`docs/operations/DEPLOYMENT.md` proposes `npx prisma migrate deploy`).
   - A-03 One maintained auth library; credentials login for a single seeded operator created by a one-off script; no sign-up. `Business` carries an owning operator ID so that "cross-operator" denial is testable with two synthetic operators.
   - A-04 The state machine lives on `Business.status` as the latest pipeline stage; a `Report` row is created at export; a re-fetch from `scored`/`reviewed`/`exported` sets status back to `evidence_fetched` and keeps old scores and reports.
   - A-05 Worker is a Postgres-backed job table processed by `npm run worker`; no external queue.
   - A-06 Identifier is a Place ID only; business names, Google Maps links and any URL are rejected; duplicate Place ID per operator returns the existing `Business`.
   - A-07 A usage ledger table records every outbound Places call (outcome, time) to enforce `PLACES_QUOTA_LIMIT` per day and `API_USAGE_BUDGET`; this table is not in `ADR-002`, so it needs approval and an ADR.
   - A-08 Missing-data default: a missing field is excluded from the score and listed as `unavailable`; total is points earned out of points available, with coverage shown. Weights and totals are integers.
   - A-09 Retention purge runs dry-run only until the owner approves numbers.
   - A-10 UTC storage, `Asia/Kolkata` display, English UI, current evergreen browsers plus mid-range Android.
   - A-11 PDF library chosen at plan time (server-side, no headless browser if avoidable), verified under `02-STANDARDS.md §S2`.
   - A-12 Checklist versions: draft → approved; approved versions are immutable; only an approved version can score.
   - A-13 Fetch is operator-triggered only; no scheduled re-fetch.
   - A-14 Places API generation and field names are looked up in Google's current documentation at `30` time and confirmed with the owner.
3. **Risk flags and data classification** as confirmed or corrected.
4. **Doc gaps and conflicts** — list the 11 starting points in `00-PLAYBOOK.md` §9 and anything else you find, each with the proposed handling.
5. **Owner questions** (max 7, below).
6. **Fixtures needed:** one authorized business with all approved fields present, one with some missing, one not-found Place ID, plus a hand-calculated score for each (SS-05).

Ask the owner exactly these questions and wait:
1. SS-01: Place ID only, or also name search? Are Google Maps links accepted? Duplicate rule? Wording of the authorization statement?
2. SS-02: Places API generation, project, approved field list, quota unit and number, API usage budget, and is storing Places fields as evidence permitted?
3. SS-03: checklist items, weights, rounding, missing-data labels and treatment?
4. SS-04: PDF template, evidence fields, limitations text, retention for evidence, PDFs and backups?
5. SS-05: fixtures, acceptance signatory, API budget?
6. How many operator accounts, how are they created, and is cross-operator access a real case or only a safety check?
7. Preferences: TypeScript, Prisma, host, PDF library, locale and time zone, target devices?

## Process
1. **Explore (read-only):** read every attached doc completely. List the repo tree. Do not edit anything.
2. **Plan:** reply with at most 6 bullets: which gaps you found, which defaults you propose, which questions are blocking.
3. **Write:** only after the plan, create `_state/SPEC-LOCK.md`. Leave unanswered items as `OPEN` or `ASSUMED`; never mark a decision `CLOSED` yourself.
4. **Verify:** re-read the file; every decision and assumption has an owner and a dependent prompt.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: facts with doc paths, no invented requirements, short sentences.
- Standards for this stage: `02-STANDARDS.md §S3` (confirm data classification), `§S1` (confirm role matrix).
- Do not build: anything. No code, scaffolds, configs or edits to `docs/` or `internal-files/`.
- Treat the docs as binding; report contradictions, do not fix them.
- No new dependencies.
- Do not write any provider key, real business name or real Place ID into `_state/SPEC-LOCK.md`.

## Acceptance (done means)
- [ ] `_state/SPEC-LOCK.md` exists with all six sections and every decision SS-01…SS-06 listed
- [ ] Each assumption A-01…A-14 is marked `ASSUMPTION — needs owner approval`
- [ ] The 7 questions are asked and the answers (or `OPEN`) are recorded
- [ ] No other file changed
- [ ] `_state/PROGRESS.md` row for `10` updated

## Failure budget
If progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not invent answers for the owner.

## Output contract
Finish with a verification report: (1) the single file written, (2) commands run (none expected beyond reading), (3) decisions still `OPEN`, (4) assumptions awaiting approval, (5) doc contradictions, (6) the questions asked, (7) human review focus: assumptions A-03, A-04, A-07, A-08. Propose a Conventional Commit message (`docs(state): lock spec decisions`) and a short PR description.

## Stop and ask if
The owner is unreachable (leave decisions `OPEN`, do not proceed to `11`), a doc contradicts the standards in a way that needs a scope change, or you are asked to start building.
