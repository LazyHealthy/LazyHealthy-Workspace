# 29 — Architecture Review & Handover
v0.1 | Draft | 05/12/2026

## NFR traceability
| NFR | Design response | Verification planned |
|---|---|---|
| 01–04 | OIDC, owner/role, consent, protected data and lifecycle (27) | Access/security/export/delete tests |
| 05 | Safety and verified catalog gate (25) | Expert-reviewed rules and fixtures |
| 06–07 | Transactions/outbox/idempotency, integration recovery (26,27) | Concurrency, replay, timeout |
| 08–09 | Date-range projection, separate worker, full-plan progress (24,25) | Load tests, long generation/recovery |
| 10–12 | Phase 3 UI/accessibility, shared API, timezone/unit (24,28) | Keyboard/real-device/date tests |
| 13–15 | Redacted telemetry, architecture tests, backups (27,28) | Scan/log review/restore drills |
| 16–17 | Approved versioned catalog, explicit preview/apply (25,27) | Provenance/approval tests |
| 18 | Phase 3 usability acceptance, shared flows | Representative tester sessions |

## Risk register
| ID | Risk | Mitigation / gate |
|---|---|---|
| AR-01 | Unsafe health advice or unreliable nutrition data | Review methodology, safety policies, source data before actionable plans |
| AR-02 | Long-duration output cost/latency | Internal chunking, bounded retry, progress, load/cost spike; no silent truncation |
| AR-03 | Duplicate calendar events or lost updates | Deterministic mapping, reconciliation, consent and version checks |
| AR-04 | Inventory/payment inconsistency | Atomic movement + ledger, locks, idempotent purchase |
| AR-05 | Sensitive data exposure | Minimize, encrypt, owner access tests and privacy policy |
| AR-06 | Calendar customization/UX difficulty | FullCalendar vs custom spike, accessibility and activity mode |
| AR-07 | Mobile build/notification complexity | Native dev builds, Android/iOS device tests, signing plan |
| AR-08 | Expanded MVP capacity | Incremental epics; estimate after tech spikes; keep approved scope |
| AR-09 | Unreviewed package/license/storage compatibility | Pin dependencies after proof, check Hangfire provider and UI licenses |
 
## Decisions to review
ADR-001–012 proposed in document 23. Prior P2-D01–12 and Phase 3 P3-D01–08 remain pending; no approval inferred from continuation. PR #2 is still open at draft creation. Phase 4 branches from merged main (Phase 2) and references Phase 3 draft commit, so architecture PR can be reviewed independently. No repo/infra/credentials created or app tests run. 
   
## Phase 5 deliverables
- Domain model + ERD by module, logical relationship cardinalities, owner IDs, table/key/index constraints; separate planned/actual/forecast and lot/movement/reservation/cash.
- API resource groups, authorization, DTO shape, errors, date range/pagination, revision/ETag and idempotency, preview/confirm, generation status, Google sync status.
- Transaction/outbox event contracts; mapping, audit, consent, migration/seeding, test fixture plan.
- Trace FR→endpoint/entity and constraints; keep unresolved product/safety/provider decisions explicit.
   
## Release blockers
Safety thresholds and content data/licensing; privacy/legal/retention; OIDC provider and OAuth verification; AI model/rates/provider retention; package/platform compatibility; hosting/load/backup; Google direction, pantry valuation/horizon, multiple goals/plans and notification policies. No claim these resolved. Architecture can be reviewed now, implementation of actionable health guidance gated. 
