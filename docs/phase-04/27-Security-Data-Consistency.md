# 27 — Security & Data Consistency
v0.1 | Proposed | NFR-01–07,12,13,15,17

## Identity and authorization
Use a vetted OpenID Connect provider (selection open), authorization code + PKCE, not an improvised issuer. Web same-origin BFF/session cookie HttpOnly/Secure/SameSite policy with CSRF protection for writes; server-side token storage; no long-lived credentials in browser storage. Mobile system browser authorization and PKCE, access tokens short-lived, refresh rotation and secure OS storage; no client secret bundled. API validates issuer/audience/signature/expiry and server-side ownership/role for every resource. Never trust userId or admin flag from payload. Deny by default, account recovery with rate limit and generic responses; revoke session and disconnect separately. Admin catalog permission separate from user health records. Identity linking and provider choice need spike; not the same as Google Calendar consent.
 
## Data protection
TLS; managed encryption at rest; encrypted external credentials with restricted access and rotation; secrets manager per environment; redact logs, traces and provider payloads. AI receives minimum necessary values and allowed catalog IDs; no credentials or entire private profiles. Record consent and explain provider processing; confirm provider retention and applicable Vietnam/other privacy obligations before launch. User export/delete uses reauth, job status, documented retention and backup lifecycle; never promise immediate erasure from immutable backups without policy. No production data in development/test/public repository. Media metadata and license verification; use approved assets.
 
## Transaction boundaries
| Use case | One internal transaction | External effects |
|---|---|---|
| Plan apply | Check snapshot/revision and selected dependencies; create approved components, occurrences and outbox; persist idempotent result | Sync via worker after commit |
| Meal change | Update future meal version, release/reallocate eligible stock, shopping needs, prep tasks, outbox; retain actual logs and cash ledger | Calendar update queued |
| Purchase | Unique request, stock lot/movement, purchase line, actual payment transaction and allocation update | None required |
| Consume/waste/correct | Lock relevant lots, append movements, update on-hand/reservations and consumed value | Notification candidate via outbox |
| Pause/replace | Versioned plan, future events/reminders, preserved logs and personal tasks | Queue only affected managed events |
 
Use EF Core transaction with explicit coordination. For inventory, deterministic lock order by lot ID or atomic guarded update plus optimistic concurrency; constraints reject negative quantity, reservation above eligible on-hand, duplicate IDs. For calendar application, protect account/time-window consistency with serialization/lock or transaction revalidation; overlapping user tasks may be allowed by confirmed policy, not silently overwrite. For replay, unique owner + operation + idempotency key, hash request; same key different payload conflict. Atomic persist result and mutation. For competing client edits, ETag/version or expectedVersion; reject stale update (409/412 proposed) with current version and user review. Use decimal/numeric for quantities and money (precision/scale Phase 5); VND integer minor-unit convention initially proposed, currencies explicit. Unknown price/nutrients nullable with quality/status, not zero.
 
## Outbox and jobs
Domain changes + outbox in same DB transaction. Dispatcher polls/claims rows with lease, publishes/executes, marks processed only after confirmed outcome; duplicate processing possible, consumers idempotent. Unique dedup keys and provider reconciliation. Failure leaves record retryable/dead-letter, redacted diagnostics and manual resolution. Outbox payload references IDs/revision, not raw health inputs. No network requests inside stock/plan transaction. Hangfire storage provider/community license and semantics test before commit; fallback PostgreSQL job table + hosted worker. Jobs run with bounded concurrency.
 
## Threats and controls
| Threat | Control / verification |
|---|---|
| Cross-account ID enumeration | Owner-scoped queries and authorization tests, deny without leak |
| Token or secret exposure | Secure storage, log redaction, secret scanning, rotation |
| CSRF/XSS | Same-origin BFF, antiforgery, CSP, escaping, no raw AI HTML |
| Prompt injection | Untrusted text, allowed IDs, independent schema/domain validator, no write tool |
| Duplicate/retry | Unique constraints, idempotency, provider reconciliation |
| Inventory race | Guarded updates/locks and real PostgreSQL concurrency tests |
| External revoke/error | Consent check, bounded retry, local source of truth |
| Unsafe recommendations | Reviewed rules/data required; fail closed, no automatic compensation |
| Data loss | Restore drills and migrations with tested backups |
 
## Verification
Unit rules, integration tests with actual PostgreSQL, owner/role isolation, concurrent stock/plan application, idempotency and replay, AI fake timeout/refusal/schema errors, Google fake timeout after create and revoked access. Run threat model and privacy review before pilot. RPO/RTO targets from SRS remain proposed, not verified.
 
References: EF Core transactions https://learn.microsoft.com/en-us/ef/core/saving/transactions ; concurrency https://learn.microsoft.com/en-us/ef/core/modeling/concurrency ; ASP.NET JWT authentication https://learn.microsoft.com/en-us/aspnet/core/security/authentication/configure-jwt-bearer-authentication?view=aspnetcore-10.0 .
