# Garden and Care

**Status:** planning · **Updated:** 2026-10-07 · **Owner area:** B — Horticulture & Recommendations

How a plant gets into My Garden and how Geaux Farm schedules weather-aware watering and other care into the user's free time, with local reminders. Domain logic is pure Dart in `lib/features/care/domain/`.

Related docs: [Master plan](00-master-plan) · [Layout plan](01-layout-plan) · [Plant catalog](03-plant-catalog) · [Recommendations](04-recommendations) · [Weather](06-weather) · [Community](07-community) · [Architecture](09-architecture)

## Grow this flow

`PD-02` Grow this sheet → `PD-03` Added.

| Control | Behavior |
|---|---|
| Setup segmented (Outdoors / Indoors / Greenhouse) | Defaults to Indoors for a windowsill space, otherwise Outdoors. Changing it re-runs `scorePlant` ([04](04-recommendations#scoring)) and updates the badge |
| Warning | Outdoors with `!outdoorViable` shows a non-blocking warning: "This plant struggles outdoors in {city}. Indoors or a greenhouse gives it a better shot." |
| "In a pot or container" toggle | Defaults to `true` for windowsill/balcony spaces |
| Start method | Picker from `starts`, default the first |
| Planted date | Default today, range today−365 to today. Helper: "Already growing it? Set the date you planted." |
| Nickname | Optional, default commonName |
| "Add to my garden" | Inserts an `active` planting, recomputes the schedule, shows PD-03 |

**PD-03** shows the first task "Water it in today". If notification permission has never been requested, it shows the pre-prompt:

- "Turn on" requests the OS permission (Android 13+ `POST_NOTIFICATIONS`; iOS alert/sound/badge).
- "Not now" leaves it for Settings.
- Permission is never requested during onboarding.

## Plantings

Drift fields are in [09](09-architecture#drift-schema).

| Status | Meaning |
|---|---|
| `planned` | From a guide copy ([07](07-community#grow-this)), no planted date. Shows "Start planting", which sets `planted_on = today` and `active` |
| `active` | Growing |
| `harvested` | Marked harvested |
| `removed` | Removed |

**Stage** is computed, never stored:

```
daysSince = today − planted_on
progress  = clamp(daysSince / start.daysMin, 0, 1)

if start method is seed and daysSince < 10: "Sprouting"
else if progress < 1:                        "Growing"
else by maturityKind:
    harvest   → "Ready to harvest"
    bloom     → "Blooming"
    establish → "Established"
    foliage   → "Growing"
```

Foliage plants hide the progress ring.

## Watering model

```dart
DateTime waterDue(Planting pl, Plant p, Space s, List<CareEvent> events, Map<DateTime, WeatherDay> days, DateTime today);
```

**Outdoor setup — soil-moisture deficit:**

| Need | kc | threshold (in) |
|---|---|---|
| low | 0.5 | 1.0 |
| medium | 0.8 | 0.6 |
| high | 1.05 | 0.4 |

Threshold ×0.5 when `in_container`.

```
effRain(d) = space.rain_exposed ? 0.8 × precip(d) : 0
L = date of last `water` or `skip_water` event
    (no such event → due on planted_on)

deficit(L) = 0
for each day d > L:
    if weather_days has d:            // past 7 + forecast 7
        deficit(d) = max(0, deficit(d−1) + kc·ET0(d) − effRain(d))
    else:                             // fallback rate
        deficit(d) = max(0, deficit(d−1) + threshold / everyDaysOutdoor)   // rain 0
    if deficit(d) ≥ threshold: return d
    stop searching after L + 3·everyDaysOutdoor
```

Due < today means overdue. Weather data comes from [06](06-weather#caching-and-refresh).

**Indoor/greenhouse:** due = L + everyDaysIndoor.

**Rain hint:** when the setup is outdoor, rain-exposed, due ≤ tomorrow, and tomorrow's forecast precip ≥ 0.25 in with probability ≥ 70%, the TaskRow shows "Rain expected tomorrow — consider skipping".

**Skip** logs `skip_water`, which resets the deficit like watering.

### Fixtures

Kale in a container on a rain-exposed space → threshold 0.6 × 0.5 = 0.3, kc 0.8. L = day 0. Fallback rate = 0.3 / 3 = 0.1.

**Fixture 1 — no rain → due day 3**

| Day | ET0 | kc·ET0 | Rain | Effective rain | Deficit |
|---|---|---|---|---|---|
| 1 | 0.17 | 0.136 | 0 | 0 | 0.136 |
| 2 | 0.19 | 0.152 | 0 | 0 | 0.288 |
| 3 | 0.17 | 0.136 | 0 | 0 | **0.424** ≥ 0.3 |

**Fixture 2 — 0.5 in rain on day 3 → due day 6**

| Day | ET0 | kc·ET0 | Rain | Effective rain | Deficit |
|---|---|---|---|---|---|
| 1 | 0.17 | 0.136 | 0 | 0 | 0.136 |
| 2 | 0.19 | 0.152 | 0 | 0 | 0.288 |
| 3 | 0.17 | 0.136 | 0.5 | 0.4 | 0.024 |
| 4 | 0.15 | 0.120 | 0 | 0 | 0.144 |
| 5 | 0.16 | 0.128 | 0 | 0 | 0.272 |
| 6 | no data | fallback +0.1 | — | 0 | **0.372** ≥ 0.3 |

## Other care tasks

For each `care.tasks` entry ([03](03-plant-catalog)):

- due = (last event of that type, or `planted_on`) + everyDays.
- `harvest` tasks only appear once progress = 1.
- `other` tasks display their note.

## Scheduling into free time

```dart
DateTime slotFor(DateTime due, Availability a, DateTime now);
```

- Block start hour = 6 + 2·block (availability from [02](02-onboarding)). Candidates are the next 14 days.
- Pick the latest date ≤ due's date that has a block starting ≥ now, then the earliest such block on that date (morning watering is preferred).
- If there is none, pick the earliest block ≥ now.
- Tasks with no slot within 14 days show "Outside your free times" and use 8:00 on the due date.

## Notifications

Packages: `flutter_local_notifications` + `timezone` + `flutter_timezone`.

| Item | Rule |
|---|---|
| Channel | `care_reminders` "Care reminders" |
| Scheduling | `zonedSchedule` with `AndroidScheduleMode.inexactAllowWhileIdle` (no exact-alarm permission needed) |
| Grouping | All tasks sharing a slot become one notification |
| Title | "Garden time" |
| Body | e.g. "Water Basil, Kale · Fertilize Tomato" — at most 3 names per verb, then "+N more" |
| id | (slot epoch minutes) mod 2^31 |
| Payload | `care?date=YYYY-MM-DD`; tap opens `/care?date=…` |
| Capacity | max 56 care + 3 weather alerts ([06](06-weather#garden-alerts)) = 59 pending, under the iOS 64 limit |
| Settings toggle off | cancel all and schedule nothing |

**Recompute** = cancel all care ids, then schedule every slot in the next 7 days. Triggers:

- app start/resume
- any care event
- planting add/remove/status change
- weather refresh
- availability edit

**Limitation:** there is no background refresh. If the app is unopened for 7+ days, reminders stop until it is opened.

## Screens

| Frame | Contents |
|---|---|
| `GD-01` My Garden | Sections Active / Planned / Projects. Empty state "Your garden is empty — pick a first plant" → `RC-01` |
| `GD-02` Planting detail | Header, stage + progress ring, next water chip, action buttons Water / Skip / due task buttons / Add note, upcoming tasks, care log (reverse chronological), "Mark harvested", "Remove" |
| `CR-01` Care schedule | 7-day selector starting today, tasks grouped by slot time, Overdue section on today. Swipe right = done (logs the event) |

Journal photo on notes is MVP-if-time: `image_picker`, stored in the app documents dir, path saved in `care_events.photo_path`.

Visual specs are in [01](01-layout-plan).

## Tests

`test/care/`:

| Test | Expected |
|---|---|
| Deficit fixture 1 | due day 3 (tolerance 1e-9) |
| Deficit fixture 2 | due day 6 (tolerance 1e-9) |
| Indoor interval | due = L + everyDaysIndoor |
| `slotFor`: due Thursday, availability Mon/Wed/Sat block 6, now Monday 20:30 | Wednesday 18:00 |
| `slotFor`: due today, today's only block already past | next available block |
| `slotFor`: blocks 0 and 6 every day, due Friday, now Wednesday | Friday 06:00 |
| Grouping 3 tasks at one slot | 1 notification with the exact body format |
| Rain hint | on/off at the 0.25 in / 70% boundaries |
| Stage: seed start, daysSince 5 | "Sprouting" |
| Stage: cherry-tomato transplant (daysMin 55), daysSince 30 | "Growing" |
| Stage: same, daysSince 70 | "Ready to harvest" |
