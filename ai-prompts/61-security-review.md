# 61 — Security review · SEO Snap

**Stage:** Review
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `53`, `54`, `60`; the full suite is green.
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md` (security and privacy model), `docs/architecture/adr/ADR-003-auth.md`, `docs/architecture/adr/ADR-004-places-scoring.md`, `docs/architecture/INTEGRATION_CONTRACT.md`, `docs/operations/DEPLOYMENT.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1, §S2, §S3, §S5), `_state/PROGRESS.md`
**Anchor:** the `53` test suite (the rules it asserts).
**Gate:** none
**Human inputs needed:** a human triages every critical and high finding before the next stage.
**Produces:** `docs/engineering/SECURITY_REVIEW.md` (new file) and minimal fixes for findings the human approves. Protected files: only if a fix needs one and the human says so.

## Role
You are an application-security engineer reviewing SEO Snap's code against its own security model and OWASP ASVS 5.0.

## Context
- Security model (`docs/architecture/ARCHITECTURE.md`): single-operator scope; every business, evidence, score and report query checks operator ownership; anonymous denied; worker cannot change weights or business inputs; Places key server-side with restrictions; field masks, quota, timeouts; audit for authorization, fetch, checklist change, score, export and denied attempts; key and evidence out of logs and public URLs.
- Surfaces: login and session; business input (URL and hostile text input); Places client (outbound, fixed host); evidence rendered into PDFs; private PDF storage and download; worker and job table; retention and erasure actions; env and secrets; headers; dependencies.
- ASVS targets (`02-STANDARDS.md §S1`): L1 on applicable chapters; L2 on V2, V6, V7, V8, V13, V14, V16. V4 API and V5 File Handling (generated PDFs) also apply.
- Not applicable by design: webhook verification, file uploads, payments, LLM.
- Release gate (`docs/engineering/TESTING_STRATEGY.md`): no unresolved critical or high security, cross-operator access, scoring-integrity, quota or data-loss defect is accepted.

## Task
Read the code against each rule above, chapter by chapter, and write `docs/engineering/SECURITY_REVIEW.md`: for each ASVS chapter in scope, the checks performed, result (`OK`, `FINDING`, `N/A`), and file and line evidence. Specifically verify: ownership filter on every query (grep for queries without it); no handler trusts a client-supplied owner or field mask; CSRF and cookie flags; Argon2id parameters; login rate limit; URL and private-network rejection; the Places client never follows redirects and never logs the key or URL with a key; key never in the browser bundle (inspect the build output for the key name and prefix); evidence strings sanitised before PDF; PDF key unguessable and download authenticated; erasure and purge scoped by owner; audit entries free of payloads; error responses generic; headers; `npm audit` result; worker actor cannot reach checklist or business-input mutations. Rate each finding critical/high/medium/low, propose a fix and stop for human triage before changing code.

## Process
1. **Explore (read-only):** read the docs and the code by surface. Do not run attack tools against any host.
2. **Plan:** at most 6 bullets: chapters, surfaces, tools, risks.
3. **Tests first:** for each approved fix, add a failing test that demonstrates the finding.
4. **Implement:** the minimal fix, only for findings the human approves.
5. **Verify:** format, lint, typecheck, tests, audit.
6. **Self-review the diff:** list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: findings cite file and line; fixes are small.
- Standards for this stage: `02-STANDARDS.md §S1` (every rule with the ASVS chapter names), `§S2` (supply chain, untrusted content), `§S3` (no personal data in logs, erasure), `§S5` (config and secrets handling).
- Do not build: new features, scanners that send traffic outside the machine, penetration-test claims, or any statement that the product "is secure".
- No new dependencies unless `_state/PLAN.md` names them.
- Never edit, skip, delete or loosen an existing test.
- Cite ASVS chapters by name only, as listed in `02-STANDARDS.md §S1`.
- Do not apply a fix that touches a protected file without the human's explicit approval in this chat.

## Acceptance (done means)
- [ ] `docs/engineering/SECURITY_REVIEW.md` covers each in-scope ASVS chapter with evidence and a result
- [ ] Every finding has a severity, location and proposed fix
- [ ] No critical or high finding left unfixed without a recorded human decision
- [ ] SS-S1 and SS-S2 re-verified (access denial and no key or payload in logs, URLs, bundle)
- [ ] Format, lint, typecheck, tests, audit pass
- [ ] Standards checks: S1 rules above each marked
- [ ] Diff contains only the review document and approved fixes
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not loop, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs re-verified, (4) new dependencies, (5) assumptions, (6) findings table with severity, (7) **human review focus**: critical and high findings, approved fixes, protected files touched. Then propose one Conventional Commit message (for example `docs(security): record security review findings`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
You find a critical finding (report immediately), a fix needs a protected file, a fix would change documented behaviour, or an ASVS chapter's applicability is unclear.
