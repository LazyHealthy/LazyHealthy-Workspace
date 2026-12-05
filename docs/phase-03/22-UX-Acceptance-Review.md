# 22 — UX Acceptance & Review
v0.1 | Draft, not executed user tests
| ID | Scenario | Expected UX | FR |
|---|---|---|---|
| UX-01 | New user chooses any of three goals | Suggestion and editable target/dates; no fixed six months | 003,004 |
| UX-02 | Missing restriction data | Clear actionable validation, preserve form | 002,004 |
| UX-03 | Generation fails midway | Status and retry, no ready/apply | 007,008 |
| UX-04 | User accepts workout only | Explicit selection preview, no hidden meals | 009,010 |
| UX-05 | Switch calendar intervals | Real task start/end unchanged | 011 |
| UX-06 | Task spans midnight or overlaps | Readable true time/conflict; accessible editor | 012 |
| UX-07 | Open meal from Timeline | Same detail as Nutrition | 013,016 |
| UX-08 | Eat out after buying groceries | Explain retained cash/stock and changed forecast | 018,027 |
| UX-09 | Unknown calories/price | Clearly labeled incomplete values | 019,020 |
| UX-10 | Change recipe/portion | Explicit grams and raw/cooked status; recalculation preview | 017 |
| UX-11 | Partial purchase | Remaining need and actual price separate | 024 |
| UX-12 | Expired/reserved lot | Excluded from eligible available stock | 025,026 |
| UX-13 | Finish partial workout | Preserve actual sets, no forced catch-up | 031 |
| UX-14 | Habit rest day | N/A distinct from failure | 034 |
| UX-15 | Weekly check-in | Optional, no silent future changes | 037 |
| UX-16 | Sync error/revoke | Local event visible, sync status separate | 039–041 |
| UX-17 | Mobile and web | Reach all member MVP flows; scroll/keyboard alternatives | 043 |
| UX-18 | Privacy action | Clear impact, verify ownership, no accidental delete | 044 |
| UX-19 | Image unavailable | Labeled fallback, usable text | 016,030 |
| UX-20 | Keyboard/screen-reader | Visible focus, meaningful labels and non-color cues | NFR-10 |
## PO review (proposed design defaults)
P3-D01 green neutral visual identity, light/dark; P3-D02 desktop sidebar + mobile 5 tabs; P3-D03 dashboard timeline + photos/quick actions; P3-D04 proportional calendar with optional activity tick mode, day/list fallback (P2-D12 open); P3-D05 image-first recipe and exercise cards, licensed assets later; P3-D06 review screen with explicit selection/dependencies; P3-D07 Pantry lot view with separate on-hand/reserved/eligible; P3-D08 mobile bottom sheet and accessible full-page detail.
## Open blockers
P2-D01–12 remain open; no new decisions marked Approved by merge alone. Safety rules, media licenses, data sources, sync policy and NFR targets pending. Visual prototype does not verify production accessibility, accuracy or feasibility. Review actual Figma/high-fidelity design and run usability tests before implementation. Architecture phase may proceed on provisional assumptions with documented gates.
