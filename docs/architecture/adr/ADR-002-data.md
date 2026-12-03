# ADR-002 — PostgreSQL with versioned evidence, checklists and scores

- **Status:** Accepted
- **Context:** Scores and PDFs must be reproducible from the exact Places evidence and checklist/weights, and missing data must remain distinguishable from negative findings.
- **Decision:** Use PostgreSQL for `Business`, `EvidenceSnapshot`, `Checklist`, `ChecklistItem`, `Score`, `Report` and `AuditEntry`. Store Places field/source/timestamp, checklist/weight version and missing-data labels. Enforce operator scope, unique business + evidence version and unique evidence + checklist version scores; use unique report IDs.
- **Consequences:** Reports are auditable and re-fetches create new evidence versions. The client must approve retention and checklist ownership. Exact constraints/indexes are set after SS-01 to SS-04 close.
