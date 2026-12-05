# 11 — SRS: Functional Requirements
v0.1 | Draft | 05/12/2026
Normative wording "shall/phải" describes proposed testable requirements, not blanket PO approval. MVP BR-001–027 and BR-029; BR-028 later. IDs stable.

| ID | System shall | BR | Acceptance / observable outcome |
|---|---|---|---|
| FR-001 | Register, authenticate, recover and sign out securely | 024 | Invalid/expired credentials denied; session revoked on logout |
| FR-002 | Create/edit own health and lifestyle profile: age, height, weight, relevant restrictions, work, sleep, availability, diet, allergies, budget, tools | 001,024 | Missing required inputs flagged; no inferred medical conditions |
| FR-003 | Offer weight loss, weight gain and muscle gain; recommend target and duration, allow custom values and start/end | 002 | Each goal distinct; user can edit both values; no fixed six-month requirement |
| FR-004 | Validate goal/profile against reviewed safety policy; identify missing or unsupported cases | 002,023 | Invalid/unsafe/unknown critical constraints block actionable plan, explain and permit correction or referral |
| FR-005 | Compute nutrition targets and assumptions from versioned verified method and data | 003 | Reproducible output, units, provenance and estimate labels; no hardcoded deficit for all goals |
| FR-006 | Capture fixed activities, available windows, meal modes, shopping preferences and exercise resources | 001,004 | Generation consumes current constraint snapshot |
| FR-007 | Generate draft covering all dates of chosen duration, with 9 sections, explicit rest days and details | 004,020 | No missing dates/sections; generation status visible; not ready until validated |
| FR-008 | Validate candidate structure, dates, nutritional totals, safety, time constraints, budget and approved content | 023,025 | Reject inconsistent candidate; preserve existing plan and report blocking reasons |
| FR-009 | Present review with editable sections, dependency and conflict impact; regenerate affected scope | 008,020 | Preview never creates live events; no hidden dependency acceptance |
| FR-010 | Apply entire or selected plan components on explicit confirmation with version and duplicate checks | 008,020 | Only confirmed activities/dependencies created; duplicate request same result; stale preview re-review |
| FR-011 | Display weekly time grid with day/date, intervals 1/3/4/5h or activity boundaries | 005 | Same real start/end after display change; configurable timezone |
| FR-012 | Create, view, edit, cancel/delete eligible personal tasks, recurring occurrences and categories | 006,021 | Validate interval, overlap warning, recurring scope; preserve completed history |
| FR-013 | Display daily timeline and open meal/workout/task detail | 007 | Same event ID/data as weekly calendar |
| FR-014 | Record completion, skip, cancellation and actual activity details | 006,014,021 | Status and history survive schedule revisions |
| FR-015 | Recommend reschedule/shorten/skip on conflict or missed session | 021 | Fixed commitments preserved; no automatic catch-up; user confirms |
| FR-016 | Show concrete meal names, images, recipe, servings, gram, raw/cooked unit, nutrition, cost and prep time for all planned dates | 009 | Missing approved image gets fallback; totals agree with ingredients |
| FR-017 | Allow ingredient/meal substitution with nutrient/cost/quantity recalculation | 012 | Preview all affected quantities, not only protein; source recipe unchanged |
| FR-018 | Set planned meal mode (home/eat-out/delivery/prepared) and change before eating | 013 | Recompute shopping/prep/calendar effects after approval; preserve purchases |
| FR-019 | Log actual meals, portions, source, known/estimated/unknown nutrition and actual price | 013,014 | Unplanned meal supported; editable estimates; unknown not zero |
| FR-020 | Report planned, actual and forecast nutrition separately | 014 | Actual + remaining planned only once; unknown coverage shown |
| FR-021 | Set daily/weekly/monthly budget and view projected cost, consumed value and cash paid separately | 010 | Paid purchases counted once; remaining days use actual period |
| FR-022 | Record purchases, eating-out expenses and corrections with transaction links | 010,022 | Actual paid retained when meal changes; correction auditable |
| FR-023 | Generate shopping list for user-selected shopping day and coverage range | 011 | Aggregate normalized ingredients; subtract only eligible unallocated stock; avoid overlap double-count |
| FR-024 | Edit shopping quantities, record partial/full purchases and link pantry lots | 011,022 | Purchased quantity and price separate from estimate; remaining need recalculated |
| FR-025 | Maintain pantry lots with quantity/unit, acquisition, storage, known/unknown expiry and status | 022 | Separate lots preserved; unsafe/expired/ineligible stock excluded |
| FR-026 | Record pantry movements: purchase, consumption, waste, correction, reservation/release | 022 | Nonnegative on-hand and available; trace to meal/transaction; concurrent allocation protected |
| FR-027 | Preview/confirm downstream impacts when changing meals after shopping or prep | 012,013,022 | Release reservations, retain paid expenses/completed prep, safe leftovers only |
| FR-028 | Maintain approved food/recipe/exercise/media catalog and version/provenance | 025 | Admin-only mutations; member personal plan unaffected until explicit revision |
| FR-029 | Build workout plan by goal, ability, time, location, equipment and cost; include alternatives | 015 | Within user constraints; equipment cost separate; no equipment option where appropriate |
| FR-030 | Show session warmup/main/rest/cooldown, exercise image, name, description, sets/reps or duration | 016 | Correct unit, media and time consistency |
| FR-031 | Log sets/reps/duration, completion or stop; show planned vs actual session | 016,017,021 | Partial completion retained; no duplicate completed sets |
| FR-032 | Show progression phases and propose changes based on actual ability/recovery | 017 | No mandatory increase solely by date; confirmation before changes |
| FR-033 | Suggest work-specific lifestyle habits and optional tasks | 018 | User selects; no automatic calendar insertion |
| FR-034 | Manage habit schedule, track completed/not completed/not logged/not applicable | 019 | Rest days excluded from denominator; user-defined habit supported |
| FR-035 | Record weight/waist and optional strength/other relevant measurements with timestamp and unit | 019,002 | Historical edits traceable; trend and missing values visible |
| FR-036 | Show progress vs target and plan adherence | 019 | Actual vs target distinguished; no guaranteed outcome |
| FR-037 | Collect weekly check-in (sleep, fatigue, hunger, ability, spending, schedule) and offer future revision | 026 | No auto-apply; unsafe suggestions blocked; allow skip/keep |
| FR-038 | Pause/resume/end or replace goal/plan; show future impact | 021,002,020 | Preserve past actuals and personal tasks; no automatic extension |
| FR-039 | Connect/disconnect Google Calendar with consent and choose eligible calendar | 027 | Declined/revoked access keeps internal app usable |
| FR-040 | Read authorized availability, map confirmed internal events to external events, show sync status | 027,021 | No duplicates after retry; no unauthorized external writes; conflict surfaced |
| FR-041 | Handle external edits/deletes, stale consent, errors and retry per sync policy | 027 | No silent destructive overwrite; internal data preserved; conflict review |
| FR-042 | Configure reminders by type, time, channel and quiet hours; trigger scheduled reminders/check-in | 027,026 | Respect consent/preferences; deduplicate; suppress obsolete reminders |
| FR-043 | Provide same account and agreed MVP flows on Web and Mobile; detect concurrent stale edits | 029 | Saved change visible on other client after refresh/sync; stale update rejected or reconciled |
| FR-044 | Enforce owner/role access for every read/write/export; support correction/export/deletion | 024 | Cross-user tests denied; deletion status and policy visible |
| FR-045 | Record audit/version metadata and source/estimate status for plan revisions and consequential changes | 014,023,024,025 | Prior plan/log preserved according to retention policy; no sensitive info in diagnostics |
| FR-046 | Provide dashboard summary linking current calendar, meal, workout, stock, budget and progress | 007,010,019,022 | Values use same sources as detail; unknown not represented as zero |

## Planning output contract
Nine sections per BR-004: profile snapshot; goal/duration/milestones; nutrition; schedule; meals/budget/shopping; workout/equipment/progression; lifestyle; habit and measurement; review summary. Each plan version covers inclusive start/end local dates, stable IDs, status per component, catalog/source versions, units, expected vs actual data and validation findings. Generation may use internal batches, but final review only when every date and required component is present. Do not pre-allocate purchases for far future as actual stock; show forecasts separately. A partially accepted plan retains unaccepted components as draft. Full-duration plan remains editable for future dates.

## Out of MVP
BR-028 photo meal recognition, wearable, location recommendations. No medical diagnosis/treatment, automatic purchases or unapproved external actions.
