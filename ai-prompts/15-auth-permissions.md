# 15 — Auth and permissions · SEO Snap

**Stage:** Start
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `14-data-model.md`; operator account table and seed operators exist.
**Attach / @-reference:** `docs/architecture/adr/ADR-003-auth.md`, `docs/architecture/ARCHITECTURE.md` ("Security and privacy model"), `docs/product/PILOT_SPEC.md` ("Roles and permissions"), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1, §S4), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** none yet
**Gate:** A-03 (auth library, operator creation, operator cardinality) approved in `_state/SPEC-LOCK.md`.
**Human inputs needed:** none; the operator password for development is created by a script and is synthetic.
**Produces:** operator login/logout, session handling, CSRF protection, login rate limit, an `ActorContext`, ownership-scoped query helpers, a create-operator script, denial-path tests. No protected file changes beyond the lockfile for the approved auth package.

## Role
You are a security-minded backend engineer building single-operator authentication and ownership-scoped authorization for SEO Snap.

## Context
- Roles: **operator** (only human; authorizes businesses, configures and approves the checklist, reviews, exports), **worker** (service; fetches, scores, renders; cannot change checklist weights or business inputs), **anonymous** (no access) (`docs/product/PILOT_SPEC.md`).
- Every business, evidence, score and report query checks operator ownership (`docs/architecture/ARCHITECTURE.md`). No public report links, no client portal, no multi-user roles (`docs/architecture/adr/ADR-003-auth.md`).
- Audit denied attempts (`AuditEntry` outcome `denied`) without writing evidence or secrets.
- `ActorContext` is `{ kind: 'operator', operatorId } | { kind: 'worker' }`. Services take it as their first argument so that route handlers and the worker share them.
- `SESSION_SECRET` comes from the validated env schema. Passwords: Argon2id, or bcrypt if the stack lacks it (`02-STANDARDS.md §S1`).
- Login page is the only page reachable while anonymous; it must allow paste and password managers (`02-STANDARDS.md §S4`).

## Task
Implement: operator login and logout using the approved library; session cookie `HttpOnly`, `Secure`, `SameSite`, rotated at login, invalidated server-side at logout; CSRF protection on every cookie-authenticated mutation; login rate limiting with a generic failure message; a `requireOperator` guard used by every route handler and page, returning 401 for anonymous; `ActorContext`; ownership-scoped repository helpers (every read and write takes the actor and filters by owner, or fails closed); a one-off script to create an operator (not an HTTP endpoint); a permission table in code that maps each service action to the allowed actor kinds (checklist and business-input mutations: operator only; snapshot, score, report-render creation: operator or worker); denial audit entries. The login page is minimal; full UI states belong to `38`.

## Process
1. **Explore (read-only):** read attached docs, the schema and the framework's middleware/route conventions. Find how the library stores sessions.
2. **Plan:** at most 6 bullets: library usage, cookie settings, guard placement, CSRF approach, rate-limit store, risks.
3. **Tests first:** write failing integration tests, from the docs and not from the implementation: anonymous gets 401 on every protected route and server action; operator B cannot read or write operator A's business, snapshot, score, report or checklist (404 or 403, chosen once and documented); worker is denied every checklist and business-input mutation; login rate limit triggers 429; logout invalidates the old cookie; a mutation without a CSRF token fails; denied attempts create `denied` audit entries. Show them fail.
4. **Implement:** smallest code that passes; reuse the library's primitives.
5. **Verify:** format, lint, typecheck, tests, audit; manually confirm cookie attributes in the response headers of a test request.
6. **Self-review the diff:** list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: pure permission table, thin handlers, no custom crypto, domain names.
- Standards for this stage: `02-STANDARDS.md §S1` (deny by default; ASVS V6, V7, V8 at L2; CSRF; rate limit), `§S6` (error envelope status codes 401, 403, 404, 429), `§S4` (no cognitive test at login).
- Do not build: sign-up, password reset by email, social login, roles other than operator and worker, API tokens for clients, public links, multi-tenant organisations, an admin UI.
- No new dependencies unless `_state/PLAN.md` names them (auth library, password hashing, rate-limit store if not in the database).
- Never edit, skip, delete or loosen an existing test.
- Never log passwords, session IDs or cookie values; failure logs use opaque operator IDs.
- Do not trust any client-supplied owner, operator ID or `kind`; derive the actor from the session or from the worker entry point only.

## Acceptance (done means)
- [ ] SS-S1: anonymous and cross-operator access denied in integration tests for business, evidence, score, report and checklist; worker denied checklist and business-input mutations
- [ ] SS-F1-F (permission part): worker/anonymous cannot create or authorize or read another operator's business
- [ ] Login, logout, rotation, rate limit, CSRF tests pass
- [ ] Denial audit entries exist and contain no secrets
- [ ] Format, lint, typecheck, tests, audit pass
- [ ] Standards checks: S1 denial tests, S1 cookie attributes verified
- [ ] Diff contains only this stage's work
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not loop, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs now covered, (4) new dependencies with registry checks, (5) assumptions, (6) open questions, (7) **human review focus**: guard and permission table, cookie and CSRF config, ownership helpers, denial tests. Then propose one Conventional Commit message (for example `feat(auth): add operator login and ownership scoping`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
A-03 is unapproved, the docs' "one operator" conflicts with a request for two real operators, a needed package is not in the plan, the library cannot meet the cookie or CSRF rules, or a test would need a real credential.
