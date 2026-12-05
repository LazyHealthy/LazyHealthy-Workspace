# 12 — SRS: Non-functional Requirements
v0.1 | Draft | Targets below are proposed, not measured SLAs.

| ID | Quality requirement / proposed acceptance |
|---|---|
| NFR-01 | Privacy: least-privilege role/owner enforcement server-side, cross-account tests for all sensitive endpoints; deny by default. |
| NFR-02 | Protect traffic in transit and sensitive data at rest; credentials and external tokens outside client logs/repo; verify secret scan and redacted diagnostics. |
| NFR-03 | Consent: explain data used for AI, calendar and notifications; allow disconnect; minimum fields sent; no automatic full-profile sharing. |
| NFR-04 | Data lifecycle: export and deletion workflow with documented retention and backups; completion SLA and applicable law not set until policy reviewed. |
| NFR-05 | Safety: reviewed, versioned safety rules and nutrition/exercise source data; all invalid/unknown critical constraints block application; no diagnosis, unsafe compensatory dieting or exercise. |
| NFR-06 | Consistency: atomic internal plan application, stock and expense mutations; idempotency for retries; version check for concurrent edits. Test duplicates, partial failures and races. |
| NFR-07 | Reliability: AI/calendar/notification failures do not corrupt internal data; show retry/failed status; retries bounded, no duplicate external events/reminders. |
| NFR-08 | Performance proposed: typical cached/normal day/week read p95 ≤2s and local mutation p95 ≤2s under a stated test environment; excludes external calls. Dataset/load to define before test. |
| NFR-09 | Long generation: nonblocking job status with progress/date coverage and recoverable retry/cancel; no fixed promise of generation duration; do not expose incomplete plan as ready. |
| NFR-10 | Accessibility: keyboard navigation, labels, text alternatives, visible focus and non-color-only statuses; target WCAG 2.2 AA subject to verification at design. |
| NFR-11 | Cross-platform: Web and Mobile cover agreed MVP use cases; layout adapts to screen; shared account/timezone/data; OS/browser support matrix open. |
| NFR-12 | Localization: initial Vietnamese and VND proposed; support explicit units, calendar local date/time, locale-safe display. Store timestamps unambiguously; recurring events retain local timezone semantics. |
| NFR-13 | Observability: correlation ID, plan job status, sync/retry errors and audit events; no raw health inputs/tokens in telemetry; retention open. |
| NFR-14 | Maintainability: trace BR→FR→UC→AC; modular components and versioned catalog/rules; automated unit/integration/E2E release gates. |
| NFR-15 | Recoverability: tested backup/restore and reconciliation for external sync; proposed initial RPO 24h/RTO 8h subject to hosting/resources approval. |
| NFR-16 | Content integrity: licensed media and verified provenance; fallback when content invalid/unavailable; versioned nutrition/price estimates. |
| NFR-17 | User control: no plan or future adjustment written without confirmation; no duplicate/implicit dependent actions; show impacts and preserve history. |
| NFR-18 | Usability: PO review and usability tests on onboarding, partial apply, meal change and pantry; target completion by ≥4/5 representative testers without assistance (pilot target, not statistical guarantee). |

## Release gates
All Must BRs covered on Web/Mobile; zero unresolved critical safety, access control, data-loss or duplicate-write defects. Test full-duration generation on realistic multi-month fixture, date boundaries, retries, concurrent stock allocation and sync revoke. Actual load model, availability target, monitoring, security threat model, data sources, clinical review, retention and media license required before production. No implementation tests run in this documentation phase.
