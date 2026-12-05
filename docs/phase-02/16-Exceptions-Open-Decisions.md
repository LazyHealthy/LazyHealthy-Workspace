# 16 — Exceptions, Open Decisions & Review Gate
v0.1 | Draft | No new PO approval assumed

## Exception handling
| Code | Condition | UX and data behavior |
|---|---|---|
| E-01 | Missing critical profile | Ask for missing input; retain draft; block unsafe generation |
| E-02 | Unsafe or unsupported goal | Explain, allow safer input or appropriate professional guidance; no actionable unsafe plan |
| E-03 | AI timeout/malformed/incomplete | Show failed/needs input; retry or cancel; no partial live write |
| E-04 | No feasible schedule | Show constraint conflict; let user change availability or select alternatives |
| E-05 | Stale preview/version | Recalculate impact and request confirmation again |
| E-06 | Allergy or invalid nutrition data | Block unsafe item, choose verified alternative or stop |
| E-07 | Unknown calories/price | Store unknown, distinguish incomplete totals, offer edit |
| E-08 | Insufficient/unsafe stock | Exclude lot, release/reallocate only with valid movement; propose shopping |
| E-09 | Duplicate purchase/apply/log request | Return previous result where idempotent; no duplicate |
| E-10 | External sync failed/timeout | Keep local, reconcile before retry, show status |
| E-11 | OAuth revoke | Stop external read/write jobs; retain local, clear authorization securely |
| E-12 | External edit/delete | Flag conflict, no silent overwrite/deletion |
| E-13 | Notification permission denied | Keep task usable, disable affected channel |
| E-14 | Concurrent Web/Mobile changes | Reject stale version, reload/review |
| E-15 | Pain/injury or concerning feedback | Stop inappropriate workout/adjustment, offer pause and appropriate assessment |
| E-16 | Account/role mismatch | Deny without disclosing other account data |

## Decisions for PO
| ID | Topic | Recommended default (not approved) | Alternative / impact |
|---|---|---|---|
| P2-D01 | Audience | Adults only initially, Vietnamese/VND | Broader audience requires extra safety/localization |
| P2-D02 | Goals | One primary goal per active plan; optional secondary metrics | Combined goals need conflict/optimization rules |
| P2-D03 | Muscle gain | Strength, reps, circumferences and weight trend; body composition optional if valid measurement | Mandatory muscle mass would require measurement source and uncertainty |
| P2-D04 | Duration | User-chosen date range; generation by internal batch, full coverage before ready; set technical limit after load test, no arbitrary reduction | Unbounded range needs capacity/cost controls |
| P2-D05 | Calendar sync | Read authorized busy blocks; export only confirmed app-managed events to dedicated Google calendar; external edit/delete becomes review conflict | Full bidirectional edits need ownership/conflict policy; never alter unrelated events |
| P2-D06 | Pantry | Lot-based, earliest eligible expiry first; reserve for near-term confirmed meals; long-range needs forecast; manual override within safety | FIFO or manual allocation; define reservation horizon |
| P2-D07 | Valuation | Actual lot acquisition cost prorated by consumed quantity; cash paid separate; unknown cost stays unknown | Weighted average cost needs accounting rule; refunds/fees open |
| P2-D08 | Mobile | Android + iOS target, shared backend; framework/offline later | One OS first conflicts with broader interpretation and requires PO decision |
| P2-D09 | Notification | In-app + mobile push opt-in, quiet hours, no sensitive lock-screen details | Email/web push additional channel; choose fallback and quiet policy |
| P2-D10 | Admin | Separate role for catalog approval; no health record access by default | Internal tooling vs full admin UI |
| P2-D11 | Multiple plans | One active primary health plan per member; drafts can coexist | Multiple active plans require overlapping goal/budget/stock rules |
| P2-D12 | Activity-axis | Keep proportional time as default, optional activity-boundary labels; UI prototype for compressed mode | Compressed timeline must communicate nonlinear time and preserve actual times |

## Release blockers (not resolved by product preference alone)
- Safety thresholds, eligibility/screening and nutrition calculation methodology must be reviewed against credible sources and qualified expertise where needed. No numerical clinical thresholds invented in this draft.
- Verify nutrition/exercise source datasets, food safety handling, price estimation, media rights.
- OAuth scope review, provider limits, storage/retention/deletion and applicable privacy obligations.
- Agree measurable NFR load profile, availability/backup, supported platforms and generation capacity.
- Define team, delivery sequencing and test ownership.

## Handover
PO approves or revises recommended decisions. Record accepted decisions in project Decision Log; keep safety/data blockers open until independently resolved. Review all FR, UC, traceability and exception behavior, then baseline SRS. UI/UX design can use reviewed user flows; coding of health recommendations and external sync gated by safety/data/security. Phase 1 v1.0 final signoff still pending; Phase 2 draft does not imply it.
