# Team and Timeline

**Status:** planning · **Updated:** 2026-10-07 · **Owner area:** All

Suggested subject-matter-expert areas, working agreements, and the 3-week milestone plan with gates, cut order, and the demo script.

Related docs: [Master plan](00-master-plan) · [Layout plan](01-layout-plan) · [Onboarding](02-onboarding) · [Plant catalog](03-plant-catalog) · [Recommendations](04-recommendations) · [Garden and care](05-garden-and-care) · [Weather](06-weather) · [Community](07-community) · [Local tab](08-local-tab) · [Architecture](09-architecture)

> These are suggested areas of expertise for a 4-person team. The team chooses who takes which; nothing here is a task assignment.

## SME areas

| Area | Covers | Docs kept current | Shadow |
|---|---|---|---|
| **A — Climate & Weather** | Open-Meteo geocoding/forecast/archive, phzmapi, climate profile, WX-01, alerts, weather inputs to watering | [06](06-weather), climate part of [04](04-recommendations#climate-profile) | B |
| **B — Horticulture & Recommendations** | plants.json authoring + validation, scoring, in-season rule, watering model, care tasks, horticultural accuracy of seed guides | [03](03-plant-catalog), scoring part of [04](04-recommendations#scoring), [05](05-garden-and-care) | A |
| **C — Backend & Community** | Supabase project, migrations, RLS, storage, OTP auth + SMTP, feed/detail/editor/star/grow/remix/report, local board backend | [07](07-community), [08](08-local-tab), Supabase part of [09](09-architecture#supabase) | D |
| **D — App Shell, UX & Design System** | Figma, tokens/components in Flutter, router, onboarding UI incl. availability grid, notifications plumbing and permissions, accessibility, demo polish | [01](01-layout-plan), [02](02-onboarding), app-shell parts of [09](09-architecture) | C |

Being an SME for an area means:

- first reviewer for PRs in the area
- keeps the area's doc true
- owns that area's [Day-2 contract](#day-2-contract-freeze)
- narrates that area in the demo

## Working agreements

- 15-minute daily standup.
- One daily merge window.
- A weekly rotating integration captain keeps `main` green and runs the [demo script](#demo-script) on a device each evening.
- Contracts change only with a PR that updates the owning doc.

## Day-2 contract freeze

| Contract | Owning doc |
|---|---|
| plants.json schema | [03](03-plant-catalog) |
| Dart contracts | [09](09-architecture#dart-contracts) |
| `0001_init.sql` | [07](07-community#supabase-schema) |
| Route table | [09](09-architecture#routes) |
| Design tokens | [01](01-layout-plan) |

## Milestones and gates

Day 1 = first build day.

### Week 1 — Foundation & onboarding

- Day 2: Flutter scaffold, theme, router, Drift DB.
- Day 3: Figma foundations + components + OB/HM-01/PD-01 frames.
- Day 4: Supabase project + `0001` + OTP sign-in working.
- Day 5: geocoding + climate build + zone.
- Day 6: scoring + in-season + tests; 30 plants.
- **Gate 1 (Day 7): "A fresh install on an Android emulator completes onboarding for a real city, shows the climate reveal, and lands on Home with a correctly sorted first-plant carousel from ≥30 plants."**

### Week 2 — Core loop

- Grow-this flow, My Garden, care events.
- Watering model + `slotFor` + notifications on Android and iOS.
- Weather cache + WX-01 + alerts.
- Feed (Top/Trending/New), guide detail, sign-in, star.
- Day 12: all 60 plants.
- 10 seed guides in `seed.sql`.
- **Gate 2 (Day 14): "Adding a plant schedules a reminder that fires in the user's next free block; marking it watered reschedules; a star from one account shows in the count on another device."**

### Week 3 — Community write & polish

- Editor + image upload, Grow this → guide project, remix, report/hide.
- Settings.
- Empty/error/offline states; accessibility pass; iOS device check.
- Local tab only if [its gate](08-local-tab#gate) holds.
- Day 19 feature freeze; Day 20 bug bash + demo rehearsal; Day 21 demo.
- **Gate 3: the demo script passes end-to-end on one Android and one iOS device or simulator.**

## Cut order

Cut from the top when a gate slips:

1. Local tab
2. Remix
3. Journal photos
4. Step images in guides
5. Trending tab
6. Frost-date display

Never cut: onboarding, recommendations + first-plant flow, Grow this, watering reminders, weather card, community read/star/post/Grow this.

## Bug severity

| Level | Meaning |
|---|---|
| P0 | Crash, data loss, or a blocked core loop |
| P1 | Wrong result in the core loop (score, due date, reminder time) |
| P2 | Cosmetic |

## Demo script

1. Fresh install.
2. Search "Baton Rouge" → climate reveal shows Zone 8b.
3. Balcony, 32 sq ft, Partial sun, rain on.
4. Food + Hobby, New to this.
5. Paint Mon/Wed 6–8 PM and Sat/Sun 8–10 AM → "4 care days · 8 hrs/week".
6. Skip the source question → summary → "Find my first plant".
7. The carousel starts Kale, English Lavender (in season) before Sweet Basil and Cherry Tomato.
8. Open Kale → breakdown → Grow this → Turn on reminders → Home shows "Water it in today".
9. Mark it watered → Care shows the next due date in a free block.
10. Community → Top → "Fall greens for Louisiana" → Grow this → Garden shows the project + planned plants.
11. Sign in with an email code → star it → publish a short guide.
12. Weather card → WX-01 with alerts and "Your climate".
