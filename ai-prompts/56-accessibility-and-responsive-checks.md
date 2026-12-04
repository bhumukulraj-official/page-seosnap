# 56 — Accessibility and responsive checks · SEO Snap

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `38-ui-states-and-a11y.md`, `52-e2e-acceptance.md`.
**Attach / @-reference:** `docs/product/PRD.md` (non-functional baseline), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S4, §S12), `_state/PLAN.md`, `_state/PROGRESS.md`
**Anchor:** the e2e setup from `52` (app, worker, fake server).
**Gate:** A-10 (target devices, language) approved.
**Human inputs needed:** a human spot-checks one screen with the keyboard and one with a screen reader; the agent cannot replace that.
**Produces:** automated accessibility tests for each key screen, a recorded manual keyboard checklist, small fixes limited to accessibility defects, and `docs/engineering/A11Y_EVIDENCE.md` (new file). Protected files: none.

## Role
You are an accessibility engineer on SEO Snap verifying WCAG 2.2 AA behaviour on every operator screen and recording evidence.

## Context
- Screens: login, business input, business list and detail, evidence view, checklist editor, score and review, report export and download, audit list. No public screen except login.
- `docs/product/PRD.md` requires empty/loading/error states, keyboard-accessible controls and mobile-readable evidence and report screens; `02-STANDARDS.md §S4` is stricter and wins.
- Items: keyboard-only completion of the happy path; visible, unobscured focus; contrast 4.5:1 and 3:1; programmatic labels; error identification with suggestions; announced status changes; targets at least 24×24 CSS px; reflow at 320 px and 200% zoom; reduced motion; paste in password field.
- Missing fields are text labelled "unavailable"; scores and failures carry text, not only colour.
- Performance floor on a mid-range phone: LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1 (measured in `57`).
- Cases: none by number; this supports the accessibility element of `02-STANDARDS.md §S4` and the M2 review.

## Task
For each screen and each of its states (loading, empty, error, denied, success): run the automated accessibility checker in the e2e setup and fail the test on any serious or critical violation; at 320 px viewport and at 200% zoom assert there is no horizontal scroll and no clipped content; perform the keyboard-only pass (Tab, Shift+Tab, Enter, Space, Escape) through the happy path and the failure-retry path and record each step; check that status messages reach a live region; check that focus lands on the error summary after a failed submit. Fix only genuine accessibility defects with minimal changes. Write the results to `docs/engineering/A11Y_EVIDENCE.md`: screen, state, tool and version, command, result, manual notes, remaining issues with severity.

## Process
1. **Explore (read-only):** read the e2e setup and screens. List the screen × state matrix.
2. **Plan:** at most 6 bullets: tests, viewport sizes, manual steps, risks.
3. **Tests first:** add the automated checks and run them; for each violation write a failing assertion before any fix.
4. **Implement:** minimal fixes; no redesign.
5. **Verify:** format, lint, typecheck, all suites, audit; re-run the checker.
6. **Self-review the diff:** fixes are accessibility-only; list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: semantic HTML first, ARIA only where needed, minimal diffs.
- Standards for this stage: `02-STANDARDS.md §S4` (all items), `§S12` (no layout shift, small bundles).
- Do not build: redesigns, new components beyond fixes, theming, localisation, a screen-reader certification claim.
- No new dependencies unless `_state/PLAN.md` names them (accessibility checker).
- Anti-cheating: no hard-coded expected values lifted from the implementation, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowing exceptions to get green, no deleted tests or reduced assertion counts. Do not disable a rule in the checker to pass; any exclusion needs a written reason and a human OK.
- Never edit, skip, delete or loosen an existing test.
- Do not claim conformance; record results and remaining issues only.

## Acceptance (done means)
- [ ] Automated check passes with zero serious/critical violations on every screen and state in the matrix
- [ ] 320 px and 200% zoom pass without two-dimensional scrolling
- [ ] Keyboard-only pass recorded for the happy path and the retry path
- [ ] Live-region and focus-after-error behaviour verified
- [ ] `docs/engineering/A11Y_EVIDENCE.md` lists commands, versions and results; open issues have severity
- [ ] Format, lint, typecheck, tests, audit pass
- [ ] Standards checks: S4 items each have evidence or an open issue
- [ ] Diff contains only tests, evidence and accessibility fixes
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not loop, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs affected (none by number), (4) new dependencies, (5) assumptions, (6) open accessibility issues, (7) **human review focus**: what the human must verify with a real keyboard and screen reader. Then propose one Conventional Commit message (for example `test(a11y): record accessibility checks and fixes`) and a PR description (summary, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
A fix would change behaviour or permissions, a checker rule seems wrong for this product, a screen cannot be reached without a real key, or target devices are unapproved.
