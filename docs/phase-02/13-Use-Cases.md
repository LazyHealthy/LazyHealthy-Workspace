# 13 — Use Case Catalogue & Specification
v0.1 | Draft | 05/12/2026

All member flows require authenticated owner access unless stated. Preconditions and postconditions are testable; failed validation must not mutate confirmed state. FR references point to 11-SRS-Functional-Requirements.md.

```mermaid
flowchart LR
 G[Guest] --> AUTH([Register / sign in])
 U[Member] --> P([Profile and goal])
 U --> GEN([Generate / review / apply plan])
 U --> CAL([Manage calendar])
 U --> M([Meals / actual logs])
 U --> S([Shopping / pantry / budget])
 U --> W([Workout / habits / progress])
 U --> C([Weekly check-in / reminders])
 U --> SY([Calendar integration])
 U --> PRIV([Privacy controls])
 A[AI service] --- GEN
 A --- C
 GC[Google Calendar] --- SY
 N[Notification provider] --- C
 AD[Catalog admin] --> CAT([Manage approved catalog])
```

| UC | Name | Actor | FR |
|---|---|---|---|
| UC-01 | Account/session | Guest, Member | 001,044 |
| UC-02 | Profile and constraints | Member | 002,006 |
| UC-03 | Set flexible goal | Member | 003–005 |
| UC-04 | Generate full-duration draft | Member, AI | 006–008,045 |
| UC-05 | Review and apply | Member | 009,010,045 |
| UC-06 | Calendar and daily timeline | Member | 011–014 |
| UC-07 | Reschedule, pause, replace | Member | 015,038 |
| UC-08 | Browse meals and change recipe | Member | 016,017,027 |
| UC-09 | Eat out and log actual meal | Member | 018–020,027 |
| UC-10 | Budget and expense | Member | 021,022 |
| UC-11 | Shopping list and purchases | Member | 023,024 |
| UC-12 | Pantry inventory and allocation | Member | 025–027 |
| UC-13 | Catalog maintenance | Catalog admin | 028 |
| UC-14 | Workout execution | Member | 029–032 |
| UC-15 | Lifestyle and habits | Member | 033,034 |
| UC-16 | Measurement and dashboard | Member | 035,036,046 |
| UC-17 | Weekly check-in | Member, AI | 037 |
| UC-18 | Google Calendar connection/sync | Member, Google | 039–041 |
| UC-19 | Notifications | Member, scheduler, provider | 042 |
| UC-20 | Multi-client and privacy | Member | 043–045 |

## Detailed flows

### UC-01 Account/session
Pre: guest or existing member. Main: enter credentials or register → verify required identity details → authenticate → issue authorized session → open dashboard. Alternatives: recover account, sign out, expired session requires re-authentication. Exceptions: invalid credentials generic error, repeated failures rate limited; no account enumeration. Post: authenticated session or no private data exposed. Auth mechanism open.

### UC-02 Profile and constraints
Pre: member. Main: enter profile, relevant health restrictions, preferences, budget, schedule and equipment → validate ranges/units and required fields → save snapshot version. Alternatives: save incomplete onboarding; edit later, mark affected plan for review. Exceptions: unknown required safety inputs block generation rather than inferred values. Post: versioned profile; existing active plan unchanged.

### UC-03 Set flexible goal
Pre: enough profile to evaluate goal. Main: select loss/gain/muscle → show reasoned target and duration suggestion → accept or customize → evaluate approved safety policy → save goal draft. Alternatives: custom start/end and target; unavailable muscle measurement can use proposed strength/measurement proxy with explicit labels. Exceptions: target direction inconsistent, dates invalid, unsafe or unsupported profile → explanation and alternatives/referral; no actionable plan. Post: validated goal draft or blocked state, not promised outcome.

### UC-04 Generate full-duration draft
Pre: validated goal and constraints. Main: snapshot inputs → request generation job → compute nutrition using verified source → propose all nine sections → generate every date (batch allowed) → validate totals, content, time, restrictions and coverage → expose complete draft. Alternatives: cancel/retry or regenerate affected part; stale constraints require revalidation. Exceptions: provider timeout, malformed output, missing date, unsafe recipe, no feasible slot → failed/needs input; preserve live plan. Post: validated draft or no apply action. No external calendar writes.

### UC-05 Review and apply
Pre: valid draft, current user authorized. Main: select all or specific components/date scope → show events, dependencies, conflicts, estimated costs → explicitly confirm → recheck versions/constraints → atomic internal apply → sync only if consented → display accepted/draft components. Alternatives: uncheck parts, revise, reject; dependency not accepted means exclude dependent item or request explicit acceptance. Exceptions: stale draft, double click, newly busy slot, partial storage failure; no duplicate writes, rollback internal transaction or replay original success. External failure shown separately, not rollback internal success. Post: accepted components live; unaccepted remain draft, audit retained.

### UC-06 Calendar and daily timeline
Pre: member. Main: choose local date/week → change interval 1/3/4/5h or activity boundaries → open detail → create/edit task with category and start/end → warn overlap → confirm → both views update. Alternatives: recurrence scope occurrence/future, mark completed/skipped/cancelled. Exceptions: invalid interval, stale version or protected historical record; preserve log. Post: calendar event stored once; grid preference independent of event time.

### UC-07 Reschedule, pause, replace
Pre: planned event/active plan. Main: choose conflict/missed session/pause/change goal → show feasible alternatives and affected future events → confirm → retain past logs and unrelated tasks → apply versioned changes. Alternatives: skip without compensation, shorten, resume via review, end plan. Exceptions: no suitable slot or unsafe activity; do not force catch-up. Post: future plan updated, original history retained.

### UC-08 Browse meals and change recipe
Pre: planned meal or draft. Main: view image, recipe, servings, gram/raw-cooked units, macros, estimate, preparation → select replacement → recalculate against nutrition/budget/safety → preview affected meals/shopping/reservations/tasks → confirm. Alternatives: change ingredient or whole recipe; no approved match means request another. Exceptions: allergen, unavailable conversion, stale stock; block unsafe substitution or clearly label unknown. Post: personal meal version updated; catalog unchanged.

### UC-09 Eat out and log actual meal
Pre: member; planned meal optional. Main: choose planned eat-out or unplanned meal → enter dish, portion, price, estimated/known nutrients → confirm actual log if consumed, otherwise update forecast → calculate actual plus outstanding planned meals → show impact and optional future adjustments. Alternatives: delivery, prepared meal, missing price/nutrition stored unknown, edit existing log. Exceptions: duplicate submission, already cooked meal, already bought stock → retain historical purchases/prep, release unused reservation only if appropriate. Post: actual/forecast separated; no automatic restriction or compensatory exercise.

### UC-10 Budget and expense
Pre: member, currency/period defined. Main: set period budget → record actual purchase/eating-out transaction or linked payment → display cash paid, consumed value, expected remaining expenses separately → correct via traceable adjustment. Alternatives: unknown purchase price, refund, new budget. Exceptions: duplicate transaction or invalid amount; no second cash expense when stock consumed. Post: reconciled ledger with source and period. Cost valuation policy open.

### UC-11 Shopping list and purchases
Pre: planned meals in coverage dates. Main: choose shopping date and service interval → normalize ingredient requirements → subtract eligible unallocated lots → show estimate → record actual quantity/price and batch → update remaining need. Alternatives: multiple shopping days, partial purchase, already-owned goods. Exceptions: overlapping intervals, changed plan, unavailable item; revalidate reservations and no negative quantity. Post: stock and ledger linked, no duplicate expense.

### UC-12 Pantry inventory and allocation
Pre: member. Main: enter lot with unit, storage, acquired date and expiry status → reserve eligible stock for meal → consume/record movement → update on-hand, available and history. Alternatives: release reservation, discard, correct inventory, partial consumption, add existing stock without inventing cash transaction. Exceptions: stale concurrent update, expired/unsafe stock, insufficient quantity, unknown safety; reject movement or exclude lot as appropriate. Post: nonnegative reconciled inventory, reservations linked to meal, actual purchase retained.

### UC-13 Catalog maintenance
Pre: authorized admin. Main: create/update food, recipe, exercise and media source/version → check units, provenance/license and content → publish approved version. Alternatives: retire invalid entry, replace image with fallback. Exceptions: missing license or invalid data → draft only; member access denied to admin changes. Post: versioned catalog; historical plans retain snapshot.

### UC-14 Workout execution
Pre: valid planned session or independently selected exercise. Main: view warmup, exercise image/name/instruction/sets/reps or duration/rest/cooldown → record actual set → complete or stop → update progress → propose future progression if appropriate. Alternatives: alternate exercise, partial session, equipment unavailable. Exceptions: pain or unsafe constraint → stop and recommend appropriate assessment; no automatic intensity escalation. Post: session actual log and status preserved.

### UC-15 Lifestyle and habits
Pre: member. Main: receive occupation-aware recommendations → select habit/task → configure cadence → record status. Alternatives: custom habit, rest/not applicable, skip. Exceptions: missing log not treated as failure or completed. Post: optional reminders/calendar only after consent; adherence denominator excludes not applicable.

### UC-16 Measurement and dashboard
Pre: member. Main: enter weight/waist or supported metric with date/unit → validate → store → display trend, target and activity summary. Alternatives: correct prior measurement, omit optional metric. Exceptions: invalid unit/value, insufficient data → no fabricated trend. Post: actual records distinct from projected milestones, no diagnosis.

### UC-17 Weekly check-in
Pre: active plan or member opts in. Main: collect sleep/fatigue/hunger/activity/spending/schedule feedback → compare logged data and missingness → AI suggests future changes → validate → review/accept selected changes or keep plan. Alternatives: skip week, request no change. Exceptions: safety signals, insufficient data, provider error → stop inappropriate adjustment, retain plan or offer pause/referral. Post: check-in stored; confirmed future revisions only.

### UC-18 Google Calendar connection/sync
Pre: member and optional consent. Main: authorize scopes → select calendar → read authorized busy windows → user confirms managed event export → map internal/external IDs → show sync status. Alternatives: no consent means local only; disconnect; external edit/delete conflict shown for review. Exceptions: expired token, rate limit, timeout after write → bounded reconciliation/retry, no duplicate, no external unrelated-event modification. Post: local event remains source for managed activity, sync state independent. Exact policy proposed in document 16.

### UC-19 Notifications
Pre: member preferences and platform permissions. Main: enable type/channel/time → scheduler selects due eligible reminder → provider delivers → record delivery status. Alternatives: quiet hours suppress/defer by policy, disable category, update event cancels outdated reminder. Exceptions: denied permission or delivery failure → no repeated spam; display disabled/failed where appropriate. Post: no change to event completion; no sensitive push text by default.

### UC-20 Multi-client and privacy
Pre: authorized member. Main: access same account on Web/Mobile → server validates version on update → refresh reflects saved state; user requests export/delete/disconnect after verification. Alternatives: stale edit prompts refresh/review; cancel deletion before commitment if supported. Exceptions: cross-owner request denied; expired session reauth; failed external cleanup reported without exposing tokens. Post: consistent authorized data, deletion/export state auditable; retention/legal policy open.
