# ADR-003 — Single-agency-operator authorization

- **Status:** Accepted
- **Context:** The pilot has one agency operator and no public report submission, client portal or business-owner account.
- **Decision:** Use one maintained operator authentication mechanism with secure sessions and operator-scoped authorization. Worker may fetch/score/render but cannot change checklist weights or business inputs. Every business, evidence, score and report query checks operator ownership; anonymous access is denied.
- **Consequences:** No public report links or multi-user roles are built. The client must own offboarding and API credentials. Multi-client or client-facing access needs a new ADR and price.
