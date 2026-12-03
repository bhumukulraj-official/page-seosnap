# ADR-004 — Bounded Places evidence and deterministic missing-data scoring

- **Status:** Accepted
- **Context:** Places fields can be unavailable and API calls can fail or consume quota. A score must not invent missing data or imply a ranking guarantee.
- **Decision:** Call only the approved Places fields with a server-side key, quota and timeout. Persist the raw approved field snapshot and missing-field list before scoring. Compute the score deterministically from the checklist/weight version and explicit missing-data rule. Generate the PDF synchronously/with a bounded job from the reviewed score and evidence version. No ranking or profile-edit claim is made.
- **Consequences:** Results are explainable and provider failures remain visible. The client must close field/quota/checklist/PDF rules. Additional providers, automated profile edits or ranking promises require new scope and provider/policy review.
