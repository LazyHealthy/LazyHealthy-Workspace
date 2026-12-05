# 26 — Calendar & Notification Architecture
v0.1 | Proposed | FR-011–015,039–042
P2-D05/P2-D09/P2-D12 open. Proposed policy: read selected busy windows; export explicitly approved app-managed events to a dedicated calendar; external edits/deletes become review conflicts. Not blanket two-way overwrite.

## Google Calendar
- Separate app login from Calendar authorization. Server OAuth authorization-code flow, state/PKCE where applicable, server callback; choose least privilege scopes for actual features after spike and Google consent verification. Do not request full calendar scope by default. FreeBusy supports availability; managed event access needs appropriate write/read scope. Store encrypted refresh token server-side, never in client or job payload. Show purpose, selected calendars, disconnect.
- Local event stable ID and revision; mapping (account, internal event ID, destination calendar ID, external event ID, last synced version, ETag/status). Unique mapping. Use provider-valid deterministic event ID (base32hex-compatible derived stable key) for create retry, store mapping before send where feasible; reconcile GET after timeout/conflict. Verify actual API behavior and conditional request semantics. No external call in DB transaction.
- Outbox contains event ID/version/action and consent reference. Worker checks latest revision/consent immediately before dispatch; serialize per mapping or use version lease. Stale operations suppressed. Exponential backoff with jitter and provider Retry-After where available, bounded retry; 401 refresh or reauth, 403/429 distinguish quota vs revoked/forbidden, permanent errors surfaced. If revoked during request, stop subsequent jobs and explain in-flight limitation. 
- Incremental sync cursor per calendar/query configuration; persist new token only after pages processed; 410 invalid cursor triggers full resync of external cache/mappings, never clears local activities. External change conflict opens review; no write/delete unrelated events. All-day events and recurring exceptions policy pending. No accidental attendees/invites.
- Internal status Pending/Synced/Conflict/RetryableError/PermanentError/Disconnected. Local save remains successful even on external failure; manual retry UI.
 
```mermaid
sequenceDiagram
 participant U as User
 participant A as API
 participant D as DB
 participant W as Sync worker
 participant G as Google
 U->>A: Confirm selected plan
 A->>D: Events + mapping intent + outbox (transaction)
 A-->>U: Saved locally, sync pending
 W->>D: Claim and recheck consent/version
 W->>G: Upsert app-managed event
 alt success
 G-->>W: Event ID and revision
 W->>D: Save mapping/synced status
 else timeout
 W->>G: Reconcile existing ID before retry
 W->>D: Retryable or synced
 end
```
 
## Notification pipeline
Store member preferences, timezone, quiet hours, permitted channels, device registrations. Scheduler selects due occurrences (including weekly check-in and stock alerts where opted in). Stable dedup key member/event occurrence/version/type/channel; check current status/consent immediately before dispatch. On task reschedule/cancel, obsolete reminders suppressed. In-app notification has unique ID; push delivered via provider receipt, receipt is not user read nor task completion. Push network may deliver duplicates despite attempts; dedup in-app/display where possible, do not claim exactly-once external delivery. Unknown provider outcome reconciled or shown, avoid spam. Invalid device tokens disabled. Quiet policy proposal defer nonurgent to next allowed time or suppress if no longer relevant; user review required. Sensitive title/body omitted from lock screen by default. Mobile push development build, device credentials/APNs/FCM and real device tests required.
 
## References
- Google scopes https://developers.google.com/workspace/calendar/api/auth
- Google create events https://developers.google.com/workspace/calendar/api/guides/create-events
- Google incremental sync https://developers.google.com/workspace/calendar/api/guides/sync
- Google freebusy https://developers.google.com/workspace/calendar/api/v3/reference/freebusy/query
- Expo push setup https://docs.expo.dev/push-notifications/push-notifications-setup/
