# 30 — Integration: Google Places client, quota and failure mapping · SEO Snap

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `21-feature-F2.md` (the `PlacesClient` interface, typed result and fake exist) and `16`.
**Attach / @-reference:** `docs/architecture/INTEGRATION_CONTRACT.md` (authoritative), `docs/architecture/adr/ADR-004-places-scoring.md`, `docs/product/PILOT_SPEC.md` (F2), `docs/operations/DEPLOYMENT.md` (env, monitoring), `docs/engineering/TESTING_STRATEGY.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1, §S5, §S7), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F2 evidence service and its fake client; the F1 golden example for style.
**Gate:** SS-02 closed (key, quota, field mask, billing, sandbox/live access), or approved assumptions A-07 (usage ledger) and A-14 (Places API generation looked up now and confirmed with the owner). SS-05 for the API usage budget.
**Human inputs needed:** a client-authorized test Places key and project, approved test businesses and the approved field list, the quota unit and number and the API usage budget. **Never use a production key.** Automated tests use no key at all.
**Produces:** real `PlacesClient` implementation, response schema, error mapping, retry and backoff, usage ledger and quota guard, monitoring log events, tests against a local fake HTTP server. No protected file changes beyond the lockfile for an approved package.

## Role
You are a senior integrations engineer implementing SEO Snap's single outbound provider so that every failure is honest and cost stays inside the approved budget.

## Context
- Contract (`docs/architecture/INTEGRATION_CONTRACT.md`): outbound Place details request and inbound approved fields; no profile writes, reviews or scraping; no webhook; server-side key restricted to the approved Places API, referrer/IP restrictions where supported, minimum field mask; rotate at handover.
- Sandbox: test key/project and approved test businesses first; live only after client approval and quota/billing confirmation. Never present provider failure as success.
- Failure/timeout: denied key, quota exceeded, not found, timeout or malformed response leaves visible retryable evidence state and no score. Retry: bounded backoff for transient quota/timeouts; permanent failures stop for operator review; manual retry uses the same business and field mask.
- Idempotency: business + Place ID + field mask + fetch version identifies a snapshot.
- Cost: the client pays directly; the app enforces `PLACES_QUOTA_LIMIT` and pauses fetching at `API_USAGE_BUDGET` or repeated permanent failure (`docs/operations/DEPLOYMENT.md`). The usage ledger is A-07.
- Host and path come from `PLACES_API_BASE_URL`; nothing from user input forms a URL (`02-STANDARDS.md §S1` outbound rule).
- Cases: SS-F2-P, SS-F2-F (integration level), SS-S2, SS-S3 (quota).

## Task
Implement `PlacesClient` against the current Places API generation confirmed in `_state/SPEC-LOCK.md` (look the current documented request and response shapes up at the provider's official documentation; use them for API facts only): send the key in a header, never in a logged URL; send the field mask from config; request timeout; no redirects; response size cap; validate the response with a schema and keep only approved fields; map HTTP and body errors to the typed results (`denied`, `quota`, `not_found`, `timeout`, `malformed`); bounded retry with exponential backoff and jitter for `quota` (transient) and `timeout`, no retry for `denied`, `not_found`, `malformed`; write a usage ledger row per outbound call (outcome, time, no payload); a quota guard that refuses the call when the daily limit or budget is reached and returns a visible, retryable paused state; structured log events for auth, quota and field errors without payloads or the key.

## Process
1. **Explore (read-only):** read the contract, the F2 interface and fake. Fetch the provider's current documentation for the chosen generation and note the documented request, header and error shapes.
2. **Plan:** at most 6 bullets: request shape, error mapping table, retry numbers, ledger, risks. If the generation or field names are not confirmed, ask and stop.
3. **Tests first:** start a local fake HTTP server with synthetic payloads modelled on the documented shapes. Failing tests: success returns only approved fields (SS-F2-P); each of 403/denied, 429/quota, 404/not found, timeout, malformed JSON and an extra unapproved field maps correctly and results in no score (SS-F2-F); transient quota retries up to the cap then stops with a retryable state and a permanent failure does not retry; request carries the key in a header and the logged line and error text contain neither the key nor payload (SS-S2); the ledger blocks the call at the limit and at the budget (SS-S3); redirects are not followed. Show them fail.
4. **Implement:** smallest change that passes. Reuse the F2 interface; do not alter F2 tests.
5. **Verify:** format, lint, typecheck, tests, audit. Optionally, if the owner supplied a test key, run one manual call and record only the outcome code in your report.
6. **Self-review the diff:** list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: one client module, typed results, no wrapper-of-a-wrapper, comments for the why (for example `// INTEGRATION_CONTRACT: permanent failures stop for operator review`).
- Standards for this stage: `02-STANDARDS.md §S1` (timeout, no redirects, size cap, key server-side, SSRF: host fixed by config), `§S5` (backoff with jitter and cap, graceful degradation, no false success), `§S7` (fake HTTP server with synthetic payloads; the client is never mocked inside its own tests).
- Do not build: a webhook endpoint, a second provider, profile writes, scraping, a review reader, a search or autocomplete call unless SS-01/SS-02 approve it in writing, cache of Places responses beyond the evidence snapshot.
- No new dependencies unless `_state/PLAN.md` names them (HTTP client, schema library if not already present).
- Never edit, skip, delete or loosen an existing test.
- Automated tests never reach the real Places host. Test mode and approved test businesses only until the owner approves live use.
- Never commit a key or a real Place ID; fixtures are synthetic.

## Acceptance (done means)
- [ ] SS-F2-P: approved fields only, source/timestamp supplied to the evidence service, against the fake HTTP server
- [ ] SS-F2-F: all five failures map correctly, retry rules hold, no score and no unsupported field
- [ ] SS-S2: key and payloads absent from logs, errors and URLs
- [ ] SS-S3: quota limit and API usage budget stop calls and show a retryable paused state
- [ ] Format, lint, typecheck, tests, audit pass
- [ ] Standards checks: S1 timeout/no-redirect/size-cap tests; S5 backoff cap test
- [ ] Diff contains only this stage's work
- [ ] No secrets, real Place IDs or provider payloads in logs or fixtures
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not loop, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs now covered, (4) new dependencies with registry checks, (5) assumptions, including the API generation used, (6) open questions, (7) **human review focus**: how the key is sent and stored, error mapping, retry numbers, quota guard. Then propose one Conventional Commit message (for example `feat(places): add Places client with quota guard`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
SS-02 is `OPEN`, the field list or quota unit is missing, the provider documentation contradicts the contract, access is denied (re-quote or manual/import fallback needs owner approval; never scrape or fabricate), a live key is needed, or the owner wants a Places call the contract does not list.
