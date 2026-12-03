# ADR-001 — Next.js full-stack application with Google Places

- **Status:** Accepted
- **Context:** SEO Snap needs one agency operator UI, a Google Places evidence fetch, deterministic scoring and PDF reports for one business per report.
- **Decision:** Use one maintained Next.js full-stack application with server-side domain modules and one Google Places integration. Use a bounded worker for Places calls and PDF rendering. Do not add scraping, automated profile edits or a ranking service.
- **Consequences:** One deployment fits ₹27,000. The client must approve Places key/quota/billing and hosting. Additional data providers or profile-management features require a new ADR and scope/price review.
