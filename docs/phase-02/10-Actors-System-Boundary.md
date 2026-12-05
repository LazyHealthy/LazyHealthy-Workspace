# 10 — Actors & System Boundary
Version 0.1 | 05/12/2026 | Draft for PO review
Basis: Phase 1 v0.2 (BR-001–029, D-01–25). Scope approved; actor responsibilities below are proposed.

## Actors
| ID | Actor | Goal / responsibility | Access boundary |
|---|---|---|---|
| A-01 | Guest | Register, sign in, recover account | Public onboarding/auth only |
| A-02 | Member | Manage own profile, goals, calendar, health plan, meals, pantry, exercise, budget, progress, settings | Own account data only |
| A-03 | Content administrator | Maintain food, recipe, exercise, media and nutrition source catalog | Catalog only; no automatic access to member health records |
| A-04 | AI service | Return candidate plans or adjustments from minimum necessary inputs | External processor; no direct DB/calendar write or user authority |
| A-05 | Google Calendar | Exchange authorized busy intervals and managed events | Only consented calendar scopes; disconnected users retain internal calendar |
| A-06 | Notification delivery provider | Deliver permitted reminders | Minimum recipient and notification payload; no sensitive details by default |
| A-07 | System scheduler | Trigger eligible reminders, check-in and sync retry | Internal system role, not external human UML actor |

PO/developer are project stakeholders, not application actors unless separately assigned a role. No clinician role, social sharing, wearable, restaurant search or photo recognition in MVP. Admin console form and staffing remain open; catalog maintenance capability required.

## Context
```mermaid
flowchart LR
  G[Guest] --> L
  U[Member Web / Mobile] <--> L
  C[Content administrator] <--> L
  subgraph S[LazyHealthy system boundary]
    L[Application]
    L <--> P[Planning and validation]
    L <--> M[Calendar / Nutrition / Pantry / Workout / Progress]
    L <--> D[(Account and application data)]
    L <--> J[Internal scheduler]
  end
  P <--> A[AI service]
  L <--> GC[Google Calendar]
  J --> N[Notification provider]
```

## Boundary
Inside: registration, authorization, profile/goals, nutrition estimation, catalog, plan generation/orchestration, validation, approval, scheduling, meals/actual logs, pantry and purchasing, expenses, workouts, habits, measurement, check-in, reminder preferences, sync state, privacy controls. Web and Mobile share account and data.
Outside: model inference, external calendar records, external push/email delivery, third-party source data/licenses. External data untrusted until validated. No automatic purchasing or medical treatment. No raw health profile or tokens in public repo.

## Permission matrix
| Operation | Guest | Member | Catalog admin | AI | Scheduler |
|---|---|---|---|---|---|
| Register/sign in | Yes | Yes | Yes | No | No |
| Read/write private profile, meals, logs | No | Own | No | No direct access | Scoped service only |
| Confirm plan/calendar change | No | Own | No | No | No |
| Maintain catalog | No | Read approved | Yes | No | No |
| Connect/revoke external calendar | No | Own | No | No | No |
| Generate candidate suggestions | No | Request own | No | Return candidate | Trigger permitted internal jobs |
| Deliver reminders/retry sync | No | Configure own | No | No | Authorized job only |
| Export/delete account | No | Own after verification | No | No | Authorized cleanup only |

Authentication method, admin provisioning, mobile OS and integration implementation are open, not scope changes.
