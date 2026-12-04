# 38 — UI states and accessibility · SEO Snap

**Stage:** Build
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `20`–`23`, `30`, `33`, `35`; all functional screens exist.
**Attach / @-reference:** `docs/product/PRD.md` (non-functional baseline), `docs/product/PILOT_SPEC.md` (empty, error and permission states per feature), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S4, §S1 errors, §S12), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 page and form (golden example) for markup and component style.
**Gate:** A-10 (English UI, time zone, target devices) approved.
**Human inputs needed:** none.
**Produces:** consistent loading/empty/error/permission components applied to every screen, accessibility fixes, responsive layout fixes, component tests. No protected file changes.

## Role
You are a front-end engineer on SEO Snap making the operator screens complete, keyboard-usable and readable on a phone.

## Context
- Screens: login, business input, business list and detail with pipeline status, evidence view, checklist editor, score view with review action, report export and download, audit list. No public screen except login.
- Per-feature states in `docs/product/PILOT_SPEC.md`: F1 empty form and retryable invalid-identifier error; F2 true empty snapshot with a fetch action and visible retryable provider failure; F3 no score and a configuration action, unscored retry; F4 true empty export state and retryable PDF failure; permission failure for anonymous and cross-operator.
- Pipeline status must be shown in text: `input_ready`, `evidence_fetched`, `scored`, `reviewed`, `exported` plus job states from `35` (`queued`, `running`, `failed`, `retryable`).
- PRD non-functional baseline: empty, loading and error states, keyboard-accessible controls, mobile-readable evidence and report screens.
- Missing fields appear as labelled "unavailable" text, never a blank or a zero. Failure and missing states never rely on colour alone.
- Times are shown in the approved display zone (default `Asia/Kolkata`).
- Cases: none are proven here by number; this prompt makes the empty/error/permission states of SS-F1-F, SS-F2-F, SS-F3-F, SS-F4-F visible and testable. Evidence is recorded in `56`.

## Task
Audit each screen against its states and fix gaps: shared components for loading, empty, error (with retry), and denied; labels and error text on every field; live-region announcements for fetch started/finished/failed, score created, export finished or failed; visible focus; logical focus order, and focus moved to the error summary after a failed submit; table or card layouts that reflow at 320 px and 200% zoom (evidence and score tables become stacked lists on narrow screens); touch targets at least 24×24 CSS px; `prefers-reduced-motion` respected; landmarks and one `h1` per page; paste allowed in the password field; no layout shift when statuses change; small bundles (no heavy client libraries for presentation).

## Process
1. **Explore (read-only):** read the attached docs and every page and component from `20`–`35`. List missing states and a11y gaps per screen.
2. **Plan:** at most 6 bullets with the gap list grouped by shared component. Ask nothing unless a state is undefined in the docs.
3. **Tests first:** write failing component or page tests: each screen renders its empty, loading, error and denied state with text and a role; form errors are associated with their inputs; status changes are in a live region; keyboard tab order reaches every control and the focus ring is not hidden; missing fields render the "unavailable" label. Show them fail.
4. **Implement:** smallest change that passes; reuse the F1 markup patterns.
5. **Verify:** format, lint, typecheck, tests, audit; run the automated accessibility checker on each screen if the plan names one (the full run is `56`).
6. **Self-review the diff:** keep to presentation; list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: semantic HTML first, ARIA only where HTML cannot express it, no one-use component abstractions.
- Standards for this stage: `02-STANDARDS.md §S4` (WCAG 2.2 AA items for every screen above; no cognitive test at login; reflow at 320 px), `§S1` (generic error text, no stack traces or provider payloads in the UI), `§S12` (small bundles, no layout shift).
- Do not build: a native mobile app, a client portal, shareable pages, dark-mode theming, charts, animations, an onboarding tour, localisation beyond the approved English.
- No new dependencies unless `_state/PLAN.md` names them (an accessibility test tool).
- Never edit, skip, delete or loosen an existing test.
- Do not change server rules, permissions or state logic; if a UI state needs a service change, stop and ask.
- Errors shown to the operator never include the Places key, raw responses or other operators' data.

## Acceptance (done means)
- [ ] Every screen has loading, empty, error and denied states where `docs/product/PILOT_SPEC.md` defines them
- [ ] Missing data is labelled "unavailable" in text on evidence, score and report preview screens
- [ ] Status and failure information is conveyed by text as well as colour
- [ ] Keyboard-only walk of the happy path works; focus visible and ordered
- [ ] Layouts reflow at 320 px and 200% zoom (verified, state how)
- [ ] Format, lint, typecheck, tests, audit pass
- [ ] Standards checks: S4 items above; no provider payload in UI text
- [ ] Diff contains only this stage's work
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not loop, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs whose states are now visible, (4) new dependencies, (5) assumptions, (6) open questions, (7) **human review focus**: shared state components, focus management, live regions. Then propose one Conventional Commit message (for example `feat(ui): complete empty, error and denied states`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
A screen would need a new business rule, the target devices or language are unapproved, a design choice conflicts with the scope fence (public pages, portal), or a fix requires changing authorization behaviour.
