# Integration contract — Google Places (SEO Snap)

Status: **proposed; key, quota, fields and live access not yet confirmed**. Owner: Client agency operator + Studio lead. Close SS-02 before build.

| Item | Contract |
|---|---|
| Provider / direction | Google Places API; outbound business/Place details request and inbound approved fields. No profile writes, reviews or scraping. |
| Sandbox vs live | Test key/project and approved test businesses first; live only after client approval and quota/billing confirmation. |
| Credentials / scopes | Server-side API key reference restricted to the approved Places API, referrer/IP restrictions where supported and minimum field mask; rotate at handover. |
| Callback | No webhook is required. Responses are validated against the approved schema and stored as evidence snapshots. |
| Idempotency | Business + Place ID + field mask + fetch version identifies a snapshot; retry of the same report/export does not duplicate scores/reports. |
| Failure / timeout | Denied key, quota exceeded, not found, timeout or malformed response leaves visible retryable evidence state and no score. |
| Retry | Bounded backoff for transient quota/timeouts; permanent failures stop for operator review. Manual retry uses the same business/field mask. |
| Data limits | Request/store only approved available fields; missing fields are labelled, not guessed. Evidence retention follows SS-04. |
| Cost / quota | Client pays Places usage directly; the app enforces the approved quota and does not promise unlimited lookups. | 
