# 15 — Requirement Traceability & Acceptance
v0.1 | Draft. Design cases, not executed tests. Phase 1 AC references preserved; BR-028 later.

| BR | FR | UC | Phase 1 AC |
|---|---|---|---|
| 001 | 002,006 | 02,04 | 01 |
| 002 | 003–005,035,038 | 03,07,16 | 27,28 |
| 003 | 005,008 | 03,04 | 01,27 |
| 004 | 006–008 | 04 | 03,19,29 |
| 005 | 011,013 | 06 | 05 |
| 006 | 012,014 | 06 | 06,07 |
| 007 | 013,046 | 06,16 | 05 |
| 008 | 009,010 | 05 | 03,04,24,30 |
| 009 | 016 | 08 | 15,21 |
| 010 | 021,022,046 | 10,16 | 08,10,22,26 |
| 011 | 023,024 | 11 | 11–13 |
| 012 | 017,027 | 08,12 | 11,15,25 |
| 013 | 018,019,027 | 09 | 08,11,14 |
| 014 | 014,019,020,045 | 06,09 | 09,14 |
| 015 | 029 | 14 | 16,17 |
| 016 | 030,031 | 14 | 17 |
| 017 | 031,032 | 14 | 16 |
| 018 | 033 | 15 | P2-08 |
| 019 | 034–036,046 | 15,16 | 18 |
| 020 | 007,009,010,038 | 04,05,07 | 29,30 |
| 021 | 012,015,031,038 | 06,07,14 | 16,23,24 |
| 022 | 022,024–027 | 10–12 | 10,12,25,31,32 |
| 023 | 004,008,045 | 03,04,05 | 02,19,28 |
| 024 | 001,002,044,045 | 01,02,20 | 20 |
| 025 | 008,028,045 | 04,13 | 21 |
| 026 | 037,042 | 17,19 | 37 |
| 027 | 039–042 | 18,19 | 33,34,36 |
| 028 | Deferred | Deferred | Not MVP |
| 029 | 043 | 20 | 35 |

FR/UC IDs use abbreviated numeric suffixes in matrix. Every Must BR has mapped FR and UC. Existing Phase 1 ACs may cover only part of a BR; add lower-level tests at implementation.

## New Phase 2 acceptance/edge cases
| ID | Given / When | Then | FR / NFR |
|---|---|---|---|
| P2-01 | Plan start/end span leap day/month end | Every actual local date covered, no assumed 4-week month | 007 / 09 |
| P2-02 | Generation batch fails after earlier batches | Not ready, no live calendar changes, retry/cancel visible | 007,008 / 07,09 |
| P2-03 | User changes profile after generation | Preview stale; revalidate before applying | 008,010 / 06 |
| P2-04 | User selects workout only, optional habit not selected | Only explicit components/dependencies created | 010 / 17 |
| P2-05 | Two concurrent allocations of same 100g for 80g each | At most one full reservation; no negative available | 026 / 06 |
| P2-06 | Lot expires before future meal | Not considered eligible for that meal; propose purchase | 025,023 |
| P2-07 | Actual meal unknown calories; remaining plan known | Show incomplete total, known subtotal and missingness; not zero | 019,020 |
| P2-08 | Office habit suggestion rejected | No task/habit added | 033 / 17 |
| P2-09 | Calendar external create times out after provider succeeds | Reconcile mapping then retry; no duplicate | 040,041 / 07 |
| P2-10 | External event deleted or edited | Show conflict under proposed policy; local stays intact until reviewed | 041 |
| P2-11 | Revoked OAuth while sync queued | Job checks consent and stops; local unaffected | 039,041 / 03 |
| P2-12 | Web/mobile edit same version simultaneously | One commits; stale update rejected or explicitly reconciled | 043 / 06 |
| P2-13 | Notification rescheduled after queued old reminder | Obsolete reminder cancelled/suppressed; no duplicate | 042 |
| P2-14 | Quiet hours overlap reminder | Respect configured policy; no unauthorized push | 042 |
| P2-15 | Muscle goal without valid body-composition measurement | No fabricated muscle-mass value; offer supported metric with label | 003,035 |
| P2-16 | Catalog media retired | Approved fallback and historical reference preserved | 028 / 16 |
| P2-17 | User requests private data export/deletion | Reauth, owner-only, documented status and retention | 044 / 01,04 |
| P2-18 | Health restriction conflicts with goal | Block unsafe plan; explanation/correction/referral | 004,008 / 05 |
| P2-19 | Repeated purchase submission | One linked stock movement and cash transaction | 022,024 / 06 |
| P2-20 | Pause or replacement while future reminders scheduled | Future affected reminders suppressed; past logs preserved | 038,042 |
| P2-21 | Event crosses midnight or DST boundary | Local dates/timezone correct; no duplicate occurrence | 011,012 / 12 |
| P2-22 | Screen-reader/keyboard navigates review and workout | Labeled controls, visible focus, no color-only status | 009,030 / 10 |

## Test strategy
Unit: nutrient/quantity conversions and rounding, stock/expense invariants, interval overlap, coverage, goal validation using approved rules. Integration: database transaction and idempotency, AI malformed/timeout fixtures, OAuth mocks, sync reconciliation, notification consent. E2E: goal → full draft → partial apply → meal change → pantry/log → check-in on both clients. Security: owner/role isolation, token handling, deletion/export, secret scan. No actual implementation tests run.
