# 17 — Sitemap & Navigation
v0.1 | Proposed
## Navigation
Web: left sidebar Dashboard, Calendar, Health Plan, Nutrition, Workout, Pantry & Shopping, Budget, Progress, Settings; account/notifications top right. Admin separate authorized area. Mobile bottom bar Today, Calendar, Nutrition, Workout, More; More contains Health Plan, Pantry, Shopping, Budget, Progress, Settings. Dashboard quick actions link to frequently used stock/log/check-in. No feature exclusive to desktop except proposed admin authoring layout (mobile access requirements remain open).
## Screen inventory
| ID | Route concept (not final URL) | Screen | FR |
|---|---|---|---|
| UI-01 | auth | Register/sign in/recovery | 001 |
| UI-02 | onboarding/profile | Profile + health constraints | 002,006 |
| UI-03 | onboarding/goal | Goal suggestion/custom date & target | 003–005 |
| UI-04 | onboarding/lifestyle | Work, diet, equipment, shopping, budget | 006 |
| UI-05 | plan/generation | Full-duration generation progress | 007,008 |
| UI-06 | plan/review | Nine sections + selection and dependencies | 009,010 |
| UI-07 | today | Dashboard / daily timeline | 013,046 |
| UI-08 | calendar | Day/week/month, interval controls | 011–015 |
| UI-09 | calendar/event | Task detail/editor, recurrence/conflict | 012,014,015 |
| UI-10 | nutrition | Meal plan day/week/date selector | 016,020 |
| UI-11 | nutrition/recipe | Recipe detail, grams and preparation | 016,017 |
| UI-12 | nutrition/change | Substitute/eat-out and impact review | 017,018,027 |
| UI-13 | nutrition/log | Actual meal, unknown/estimate | 019,020 |
| UI-14 | shopping | Shopping day and coverage list | 023,024 |
| UI-15 | pantry | Ingredient list, availability | 025,026 |
| UI-16 | pantry/lot | Lot/movements/reservation/expiry | 025–027 |
| UI-17 | budget | Period summary and transactions | 021,022 |
| UI-18 | workout | Program, equipment, phases | 029,032 |
| UI-19 | workout/session | Exercise media, sets/reps/rest/log | 030,031 |
| UI-20 | progress | Habit and measurement trends | 033–036 |
| UI-21 | check-in | Weekly feedback and review | 037 |
| UI-22 | plan/manage | Pause/resume/replace/history | 038,045 |
| UI-23 | settings/calendar | Consent, sync status/conflict | 039–041 |
| UI-24 | settings/notifications | Channels, quiet hours | 042 |
| UI-25 | settings/account | Profile, privacy, export/delete | 043–045 |
| UI-26 | admin/catalog | Food/recipe/exercise/media approval | 028 |
| UI-27 | notifications | Notification inbox | 042 |
Deep links: activity ID from Today/Calendar opens same detail; recipe changes link back to impact preview; shopping entries link to lot and expense; progress links to check-in. Navigation retains selected date on back. Unaccepted plan sections stay in plan review, not Today.
