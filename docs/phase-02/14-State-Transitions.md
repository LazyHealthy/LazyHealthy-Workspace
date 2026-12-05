# 14 — State Transitions & Data Invariants
v0.1 | Draft

## Plan lifecycle
```mermaid
stateDiagram-v2
 [*] --> Draft
 Draft --> Generating
 Generating --> NeedsInput
 NeedsInput --> Generating
 Generating --> Failed
 Failed --> Generating
 Generating --> ReadyForReview
 ReadyForReview --> Draft: revise
 ReadyForReview --> Active: confirm selected components
 Active --> Paused: confirm pause
 Paused --> Active: validate and confirm resume
 Active --> Completed: end date or confirmed end
 Active --> Archived: replace
 Paused --> Archived: replace
 Completed --> Archived
 Draft --> Archived: discard
```
Plan state and section approval are independent: component Draft/Accepted/Rejected/Superseded. Active means at least one accepted component; a pending revision is a separate draft, not destructive mutation. ReadyForReview requires full date coverage and validation. Apply atomically checks version and selection; repeated confirmation uses idempotency key. End-date processing never fabricates logs. Generation cancellation returns to draft/discard with explicit state.

## Calendar occurrence
Planned → InProgress (optional) → Completed or Skipped; Planned → Cancelled. A reschedule changes future occurrence version, not past actual log. Corrections append revision/audit. Past task delete policy must protect historical log. Interval [start,end), timezone local display, recurrence timezone retained. External all-day/busy event policy open.

## Meal and pantry
Meal plan item Draft → Accepted → Superseded/Cancelled. Actual meal log separate, linked optionally; corrected log version replaces contribution, never counts twice. Meal mode home/eat-out/delivery/prepared. A reservation is Held → Consumed (including partial with remainder Released) or Released. Stock on hand = opening + purchases + positive corrections - consumption - waste - negative corrections. Available = eligible on hand - outstanding reservations; must be nonnegative; reserve/consume/release under atomic ownership and lot/version check. Expiry eligibility evaluated for intended use date, not just shopping date. Unknown expiry/storage does not assert safe. A movement is immutable except reversal/adjustment. Actual cash expense is linked to purchase/payment, not consumption; refunded/corrected transaction adjusts ledger once.

## Workout / habit
Workout Planned → InProgress → Completed/Partial/Stopped/Skipped/Cancelled. Set logs distinct from exercise catalog; no automatic completion by scheduled time. Habit statuses Completed/NotCompleted/NotLogged/NotApplicable; adherence excludes not applicable and shows missingness separately. Progress measurements are observations, not promises.

## Google sync
Disconnected → Connected → Revoked/Disconnected. Event sync NotRequested → Pending → Synced / RetryableError / Conflict / PermanentError. RetryableError → Pending after bounded retry; Conflict → Pending after confirmed resolution. Internal event is valid even if sync fails. Track external calendar ID + event ID + internal event ID + last synced version. Revoke stops jobs; reconnect checks mappings before recreating. External deletion/edit never silently deletes or overwrites local event under proposed policy.

## Notification
Scheduled → Suppressed/Cancelled/Queued → Delivered/Failed/UnknownDelivery. Delivery is not task completion. Dedup by member/event/version/type/channel/scheduled occurrence. Quiet hour handling, provider receipt semantics and retry limits open.

## Core invariants
1. No live event for unconfirmed draft components.
2. No duplicate local/external event on repeated apply/retry.
3. No past actual log loss when future plan changes.
4. No negative pantry stock/available, no double reservation, no expired/unsafe lot allocation.
5. No double cash charge when bought stock consumed; unknown not zero.
6. All reads/writes owner scoped; no secret/private data in diagnostics.
7. No ready plan with missing dates or invalid safety constraints.
