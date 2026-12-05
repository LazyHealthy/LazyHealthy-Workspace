# 18 — User Flows
v0.1 | Proposed; no automatic confirmation.
## UF-01 First-time user (UC-01–05)
```mermaid
flowchart TD
 A[Sign in] --> B[Profile and restrictions]
 B --> C[Goal type]
 C --> D[Suggested or custom target and dates]
 D --> E{Validated?}
 E -->|No| D
 E -->|Yes| F[Work, availability, meal mode, budget, tools]
 F --> G[Generate entire duration]
 G --> H{Complete and valid?}
 H -->|No| I[Retry / input / cancel]
 H -->|Yes| J[Review nine sections]
 J --> K[Select all or parts]
 K --> L[Dependency and conflict preview]
 L --> M[Explicit confirmation]
 M --> N[Today and Calendar]
```
Save incomplete onboarding; never infer missing safety inputs. Return to previous step without discarding entries. Goal suggestion is optional, not a medical prescription.
## UF-02 Daily execution (UC-06,14–16)
Today → upcoming activity → recipe/workout/task → record actual result → update daily summary. Skip/rest/unknown differ from completed. Task changes only future unless explicit correction.
## UF-03 Eat out / change meal (UC-08–09)
Meal → Change → planned eat-out or already eaten → dish/portion/known-estimated-unknown values → preview new nutrient/cost/pantry/prep effects → confirm. If already eaten, log actual separately; never require diet compensation. Bought stock and cash stay recorded. Unbought quantities recomputed.
## UF-04 Shopping & Pantry (UC-10–12)
Select shopping day + coverage → compare needs and eligible stock → edit list → record bought quantity and actual payment → lot added → reserve for selected meals → consume/release/waste/correct. Show lot details and separate cash vs consumed value. Existing stock can be added without inventing payment.
## UF-05 Calendar management (UC-06–07)
Calendar → date/view/interval → task → create/edit → overlap check → recurrence scope if applicable → save. Conflict: show both events, suggest alternate time, keep locked events, confirm before changing. Mobile week scrolls horizontally; day agenda accessible.
## UF-06 Weekly check-in (UC-17)
Reminder or Progress → feedback → summary with missingness → suggested future changes → review selected impacts → accept/keep/skip. Safety warning offers pause or appropriate assessment.
## UF-07 Google Calendar (UC-18)
Settings → explain scopes → authorize → choose calendar → display sync policy → export confirmed events if authorized → status. Conflict/error → review/reconcile/retry; disconnect stops sync, internal schedule remains. Direction/ownership policy pending P2-D05.
## UF-08 Privacy / reminders (UC-19–20)
Settings → choose permissions and reminder preferences; export/delete requires verification and clear consequences. Stale edits on two clients show refresh/review. No sensitive push content by default.
