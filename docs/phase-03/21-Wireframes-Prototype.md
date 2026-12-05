# 21 — Wireframes & Prototype
v0.1 | Proposed low/mid-fidelity
## Web dashboard
```text
+---------------+----------------------------------------------+
| LazyHealthy   | Today          date       notifications/user |
| Dashboard     | Goal summary      | Upcoming activity        |
| Calendar      |----------------------------------------------|
| Health Plan   | Daily timeline     | Today's meals (photos)  |
| Nutrition     | 07:00 Breakfast    | recipe / change / log   |
| Workout       | 08:00 Work         |-------------------------|
| Pantry        | 12:00 Lunch        | Today's workout         |
| Budget        | 17:45 Workout      | sets / exercise details |
| Progress      | 19:00 Dinner       | Pantry / budget         |
| Settings      |                    |                         |
+---------------+----------------------------------------------+
```
## Web calendar
```text
< Previous    Week of ...     Next >   Today  Day/Week/Month  + Task
Interval: [1h] [3h] [4h] [5h] [Activity]    timezone
Time | Mon | Tue | Wed | Thu | Fri | Sat | Sun
06:00| ... proportional event rectangles ...
09:00| ...
12:00| ... meal, work, personal, exercise with actual timestamps
```
## Mobile
```text
Today              date / bell
Goal and next activity
07:00  Breakfast    [Open] [Log]
08:00  Work         [Detail]
12:00  Lunch        [Photo card]
17:45  Workout      [Start]
Today | Calendar | Nutrition | Workout | More
```
Mobile recipe: photo → dish/time/cost → portions/ingredients → steps → change/log sticky action. Mobile workout: session summary → image/instruction → sets/reps/actual input → finish/stop. Mobile pantry: totals → search/expiry filter → lots → movement sheet. Review plan: sections expandable, dependency preview, confirm selected actions.
## Prototype
Open prototype/index.html locally. Includes dashboard, weekly grid (1/3/4/5h/activity labels, add task, completion), meal replacement and forecast, workout sets, pantry reservation and shopping calculation, plan selection preview, budget/progress/settings mock pages and mobile layout. Uses local transient JS state and synthetic values; no API, auth, persistence, real images, verified health calculations or actual external sync. This is a review aid, not full implementation of all 27 screens. No private uploaded image reused. Native Figma not created.
