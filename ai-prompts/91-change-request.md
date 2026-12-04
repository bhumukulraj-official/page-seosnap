# 91 — Change request check · SEO Snap

**Stage:** Utility
**Mode:** Plan then Agent (implement only if in scope)  ·  **Fresh chat:** yes
**Run after:** the human states the requested change in plain words.
**Attach / @-reference:** `docs/product/SCOPE.md`, `docs/product/PRD.md`, `docs/product/PILOT_SPEC.md`, `docs/architecture/adr/`, `internal-files/quote-and-cost.md` (price and exclusions, read only), `01-AGENT-RULES.md`, `02-STANDARDS.md`, `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** none unless the change is in scope; then the closest existing feature code.
**Gate:** SS-06 (revisions, warranty, support, cancellation, IP) decides how many in-scope corrections are free: if `OPEN`, report that and do not assume.
**Human inputs needed:** the owner's written request; for out-of-scope work, a decision from the studio lead and client.
**Produces:** a classification note in the chat; for in-scope changes only, the implementation; for out-of-scope changes, a change-control note and no code. Protected files: none.

## Role
You are a delivery lead on SEO Snap protecting a fixed-price ₹27,000 bounded pilot from scope creep while serving legitimate corrections.

## Context
- Included pilot (`docs/product/SCOPE.md`): F1 accept one business identifier and authorized inputs; F2 fetch available Places/profile fields; F3 score against a published deterministic checklist; F4 export PDF findings with evidence and missing-data labels. One business, one operator, one production environment.
- Explicitly excluded: full local ranking crawler, citation cleanup, agency managed SEO, private profile metrics, native mobile apps, enterprise multi-tenancy, data migration, 24/7 support, custom hardware, penetration-test certification, legal/tax compliance certification.
- Scope changes need a written change request with revised price and date: new connectors, extra roles or branches, larger batch sizes, previously excluded promises (`docs/product/SCOPE.md`).
- ADRs say additional providers, automated profile edits, ranking promises, multi-client or client-facing access, public report links need a new ADR and a price review.
- Go/no-go: Google Places does not expose every Business Profile metric; do not infer inaccessible data or promise ranking gains; if provider access is denied, do not substitute scraping, fabricated responses or an undocumented connector.
- Client pays Places, hosting and storage directly; no recurring provider fee is included.

## Task
Quote the exact `docs/product/SCOPE.md` and `docs/product/PILOT_SPEC.md` lines relevant to the request. Classify it: **In scope** (a correction to F1–F4 behaviour that the docs already define), **Clarification** (resolves an open decision SS-01…SS-05; record it in `_state/SPEC-LOCK.md` as closed with the owner's wording), or **Out of scope** (anything excluded or any new connector, role, provider, report type, public link, ranking claim, batch size, scheduled job). For out-of-scope: stop and write a change-control note (what, why out of scope, which ADR or price review applies, effects on schedule and the provider terms, options) and write no code. For in-scope: continue with the normal build prompts' process for that feature (tests first, minimal change).

## Process
1. **Explore (read-only):** read the attached docs and find the lines the request touches. Do not edit.
2. **Plan:** at most 6 bullets: the classification and its evidence; if in scope, the files and tests.
3. **Tests first:** in-scope changes only: failing tests named after the affected case IDs.
4. **Implement:** in-scope changes only: smallest change.
5. **Verify:** in-scope changes only: format, lint, typecheck, tests, audit.
6. **Self-review the diff:** list files outside the affected feature.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: quote the docs, no opinions without a line to cite.
- Standards for this stage: `02-STANDARDS.md §S9` (in-scope work meets done), `§S2` (diff holds only the change), `§S1` and `§S3` (a change must not widen access or data collection without a decision).
- Do not build: out-of-scope work under any wording ("small tweak", "just one more field"), scraping, extra Places fields beyond the approved mask, public sharing, ranking estimates.
- No new dependencies for in-scope changes unless the plan names them.
- Never edit, skip, delete or loosen an existing test.
- Do not edit `docs/` or `internal-files/` to make a request fit; record clarifications only in `_state/SPEC-LOCK.md`.
- Do not state a price or date; that belongs to the studio lead.

## Acceptance (done means)
- [ ] Relevant `docs/product/SCOPE.md` lines quoted and the request classified
- [ ] Out-of-scope requests end with a change-control note and no code
- [ ] In-scope changes have failing-then-passing tests tied to case IDs and a clean suite
- [ ] Clarifications recorded in `_state/SPEC-LOCK.md` with the owner's wording
- [ ] Format, lint, typecheck, tests, audit pass (in-scope only)
- [ ] Standards checks: S1/S3 not widened without a recorded decision
- [ ] Diff contains only this change
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the classification stays unclear after 3 focused attempts to match it to the docs, stop and ask. Do not implement on a guess.

## Output contract
Finish with: (1) the quoted scope lines, (2) classification and reason, (3) for in-scope work, a **verification report** (files changed, exact commands and results, case IDs, new dependencies, assumptions, open questions, human review focus), (4) for out-of-scope work, the change-control note and no commit. Propose a Conventional Commit message and PR description only for in-scope implementation.

## Stop and ask if
The request touches an excluded item, adds a connector, role, provider or batch size, needs a price or date, depends on SS-06 and SS-06 is open, or the owner insists on implementing before a written change request exists.
