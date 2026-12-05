# 19 — Design System
v0.1 | Proposed
Design goal: calm, practical, visually rich but not cluttered; Vietnamese first (pending P2-D01), light/dark themes; health not shame or competition.
## Tokens
| Token | Light | Dark |
|---|---|---|
| page | #F4F7F5 | #101714 |
| surface | #FFFFFF | #18221D |
| surface-muted | #EEF3EF | #22312A |
| text | #17251D | #E8F2EB |
| text-muted | #52645A | #A9BDB0 |
| border | #D5E0D8 | #35493D |
| primary | #166534 | #86EFAC |
| on-primary | #FFFFFF | #102417 |
| info | #1D4ED8 | #93C5FD |
| warning | #92400E | #FCD34D |
| danger | #B91C1C | #FCA5A5 |
Category accents: meals green, workout blue, work neutral, personal amber, rest purple. Pair color with label/icon; verify contrast before implementation. Typography: system sans supporting Vietnamese; 12/14/16/20/24/32 px; body 16 mobile, 14–16 web; tabular figures for hours, grams and costs. Spacing 4/8/12/16/24/32; radius 8/12/16; 44px mobile touch target proposed. Focus visible.
## Components
App shell/sidebar/bottom bar; buttons primary/secondary/destructive; tabs/date navigation; time grid and event block; timeline row with time/icon/title/details/status; meal photo card 4:3 with specific dish name; recipe ingredient table with unit/raw-cooked; exercise row with start/end images or licensed GIF, instructions and set checkboxes; metric cards with estimate badge; stock lot row with on-hand/reserved/available/expiry; shopping checklist; transaction row; chart with text/table alternative; form fields with labels and inline error; confirmation sheet/modal with explicit affected items; sync badge; empty/loading/error/retry/stale states; toast + persistent failure status.
## Media
Use approved images matching named dish or movement, alt text, source/license metadata; fallback illustration if missing. Do not use private reference images in public repo or unlicensed stock assets. Images in prototype are original schematic SVG placeholders, not validated exercise guides or final photos.
## Responsive
Web sidebar around 220–248px; main 12-column responsive grid; mobile bottom nav and stacked cards, bottom sheet detail. At narrow widths keep weekly calendar horizontally scrollable, provide day/list alternative. No hover-only action. Sticky confirmation action must not obscure content. Use explicit local dates/timezone and readable actual times regardless of selected interval.
