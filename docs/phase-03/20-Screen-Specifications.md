# 20 — Screen Specifications
v0.1 | Draft
All screens: loading skeleton, empty state, error/retry, validation, offline/stale message if applicable, accessible labels, localized date/unit, authorization. All data synthetic in prototype. FR references in sitemap.
| Screen | Main content | Main action | Edge/empty state |
|---|---|---|---|
| UI-01 | Login/register/recovery | Continue | Generic credential error; reauth |
| UI-02 | Step form, profile, relevant restrictions, allergies | Save/next | Missing critical inputs block generation |
| UI-03 | 3 goal cards, suggested target/date, custom target and dates, explanation | Validate | Unsafe/inconsistent/unsupported target blocked |
| UI-04 | Work/sleep, fixed tasks, availability, cooking and eating-out habits, budget, shopping days, equipment | Generate | Conflicting availability, missing inputs |
| UI-05 | Date coverage, generation state, status by section | Retry/cancel/review | Partial output not ready |
| UI-06 | Nine tabs/sections, date ranges, preview totals, dependency/conflict list | Apply selected/all after confirmation | Stale draft, blocked dependency, no selection |
| UI-07 | Today date, quick actions, timeline, meals/workout, upcoming/actual/forecast | Open next activity/log | No plan → create; no activity → add task |
| UI-08 | Day/week/month toggle; date headers, left time axis, 1/3/4/5h/activity; categories | Add task or open event | Overlap, no events, scroll on mobile |
| UI-09 | Title, start/end, category, repeats, lock, reminder, actual state | Save/skip/complete | Invalid time, overlap, recurrence scope |
| UI-10 | Date/week tabs, specific meal photos, macros, planned/actual/forecast and known coverage | Open recipe/change/log | Unknown nutrition not zero |
| UI-11 | Photo, concrete dish, portions, grams, raw/cooked, recipe steps, cost/prep | Change portion/meal | Missing approved image or conversion |
| UI-12 | Old/new dish, nutrition and cost deltas, stock/purchase/prep/schedule impacts | Confirm selected change | Allergies, already bought, stale stock |
| UI-13 | Planned link optional, dish/portion/source, known/estimate/unknown calories and price | Save actual | Duplicate or missing data |
| UI-14 | Shopping date, coverage dates, grouped needs/stock/to-buy, estimate, actual purchase | Record purchase | Overlapping coverage, partial purchase |
| UI-15 | Search/filter lots, on-hand/reserved/available, expiry eligibility | Add lot/open lot | Empty pantry; unsafe excluded |
| UI-16 | Lot metadata, movement history, reservations, quantities, price | Consume/reserve/release/waste/correct | Insufficient/stale lot; confirm irreversible actions |
| UI-17 | Period selector, budget/cash paid/consumed value/forecast separate, ledger | Add/correct expense | Unknown cost, refund, period end |
| UI-18 | Full plan phases, equipment and costs, weekly sessions/rest | Open session | No equipment alternative, no plan |
| UI-19 | Session time, warmup/rest/cooldown, exercise photo/GIF, name/description/sets/reps/duration, actual set logs | Record set/finish/stop | Pain → stop; partial completion retained |
| UI-20 | Habit weekly grid, trend charts, actual vs goal, measurements | Log habit/measurement | N/A vs unlogged; no fabricated trend |
| UI-21 | Feedback, missingness, AI proposal, old/new future impact | Accept/keep/skip | Safety concern or insufficient feedback |
| UI-22 | Goal and plan versions, active/paused/archive, accepted sections | Pause/resume/replace | Preserve history, show impacted future tasks |
| UI-23 | Calendar connection, scopes, destination, status and conflicts | Connect/reconcile/disconnect | Permission revoked, retryable error |
| UI-24 | Reminder type/time/channel, quiet hours, consent | Save preferences | Denied push → in-app remains |
| UI-25 | Profile, language/timezone, account data/export/delete | Save or verified privacy action | Reauth, status, irreversible warning |
| UI-26 | Catalog search, version, source/license/approval | Publish reviewed version | Unauthorized, missing rights/data |
| UI-27 | Inbox, unread status, linked activity | Open/mark read | Empty, deleted activity fallback |
## Calendar interaction specification
Fixed top date headers and left time axis. Proportional timeline proposed pending P2-D12: intervals change tick labels/grid density, never event duration. Activity mode displays start/end boundaries; close adjacent labels may collide, resolve by accessible detail and alternate agenda. Overlapping events use side-by-side lanes; show true timestamps. Month view shows summaries and opens day. Drag/drop optional enhancement; task editor available for keyboard/touch. Calendar date navigation covers full selected plan.
## Review interaction
Nine-section plan with status per section and expandable date details. Selection is not acceptance. Preview displays dependencies, counts, warnings, actual calendar changes. Confirm separate action, revalidate version on server. If rejected, draft remains. Google sync status distinct from local success.
