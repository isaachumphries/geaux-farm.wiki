# Onboarding

**Status:** planning · **Updated:** 2026-10-07 · **Owner area:** D — App Shell, UX & Design System

Defines every onboarding screen: exact copy, controls, validation, persistence, and the stored values the rest of the app reads.

Related docs: [Master plan](00-master-plan) · [Layout plan](01-layout-plan) · [Recommendations](04-recommendations#climate-profile) · [Garden and care](05-garden-and-care) · [Architecture](09-architecture#dart-contracts)

## Flow overview

The user can go back on every step. `StepProgress` shows 5 dots: Location, Space, Goals, Time, Source.

```mermaid
flowchart TD
    W["OB-01 Welcome"] --> L["OB-02 Location - dot 1"]
    L --> R["OB-02b Climate reveal"]
    R --> S["OB-03 Space - dot 2"]
    S --> G["OB-04 Goals - dot 3"]
    G --> T["OB-05 Availability - dot 4"]
    T --> H["OB-06 Heard about us - dot 5"]
    H --> P["OB-07 Profile summary"]
    P -->|"Find my first plant"| HM1["HM-01 Home first-run"]
    P -->|"I'll set up later"| HM1b["HM-01b Home first-run collapsed"]
```

## OB-01 Welcome

| Element | Copy |
|---|---|
| Title | "Grow something at home." |
| Sub | "Tell us about your space and we'll match you with plants that thrive where you live." |
| CTA | "Get started" |
| Footnote | "Takes about 2 minutes. No account needed." |

## OB-02 Location

- Title: "Where do you live?"
- Sub: "We use your city's climate — rainfall, humidity, sunlight, UV and seasons — to pick plants that will thrive."
- Search field, placeholder "Search city or ZIP".
  - Debounced 300 ms, minimum 2 characters.
  - Calls `GET https://geocoding-api.open-meteo.com/v1/search?name={q}&count=8&language=en`.
  - Result rows read "{name}, {admin1}, {country_code}".
  - No results: "No matches. Try a nearby city or ZIP."
- Button "Use my current location":
  - Requests when-in-use permission (`geolocator`), then reverse-geocodes with the `geocoding` package (`placemarkFromCoordinates` → locality, administrativeArea, isoCountryCode, postalCode).
  - Timezone comes from the device via `flutter_timezone`.
  - Denied: snackbar "Location is off — search for your city instead."
- Stored coordinates are rounded to 2 decimals (~1 km) for privacy.
- Selecting a result opens OB-02b.

## OB-02b Climate reveal

Starts the climate profile build ([Recommendations](04-recommendations#climate-profile)). Loading text: "Reading 5 years of local weather…".

| Card line | Content |
|---|---|
| Zone | "Zone {zone}" |
| Summer | "Summer highs ~{max monthly avgHigh}°F" |
| Winter | "Winter lows ~{min monthly avgLow}°F" |
| Rain | "{annual precip} in of rain a year" |
| Humidity | "Humid" if annual mean RH ≥ 70, "Dry" if ≤ 45, else "Moderate" |
| Frost | "Last spring frost ~{Mon D}", or "Frost is rare here" |

- CTA: "Looks right".
- Error state: "Couldn't load climate data." with "Retry" and "Continue anyway". If the user continues, the build reruns on next app start, and recommendations show a loading state until it succeeds.

## OB-03 Space

Title "Where will your plants live?" — single-select `SelectCard`s:

| Option | Subtitle | Default area (sq ft) |
|---|---|---|
| Windowsill / indoors | "A sunny window or indoor shelf" | 4 |
| Balcony or patio | "Pots and containers outside" | 16 |
| Small yard bed | "Under 50 sq ft of ground" | 32 |
| Large yard | "50+ sq ft of ground" | 128 |
| Community plot | "A shared garden bed" | 64 |

**"About how much room?"** Slider with stops 2, 4, 8, 16, 32, 64, 128, 256, 500 sq ft. Label "≈ {n} sq ft · {comparison}":

| n | comparison |
|---|---|
| ≤4 | "a windowsill" |
| ≤16 | "a few big pots" |
| ≤32 | "a 4×8 raised bed" |
| ≤128 | "a small vegetable garden" |
| else | "a big garden" |

**"How much direct sun does it get?"**

| Option | Subtitle | Stored |
|---|---|---|
| Full sun | "6+ hours" | `full` |
| Partial | "3–6 hours" | `partial` |
| Shade | "Under 3 hours" | `shade` |
| Not sure | "We'll assume partial — you can check later" | `partial`, `sunUnsure = true` |

Balcony/patio only: switch "Rain reaches my plants", default on.

Derived defaults:

| Space | `rainExposed` | `inContainer` |
|---|---|---|
| Windowsill | false | true |
| Balcony | the switch | true |
| Others | true | false |

## OB-04 Goals

Title "Why do you want to grow?" — multi-select, minimum 1:

| Option | Subtitle |
|---|---|
| Food | "Herbs, veggies & fruit" |
| Design | "Flowers, shrubs & curb appeal" |
| Hobby | "Something calming to care for" |
| Other | reveals a text field, max 60 characters |

Then "Have you grown plants before?" — segmented control, default "New to this":

| Segment | Stored |
|---|---|
| New to this | `beginner` |
| A little | `intermediate` |
| A lot | `expert` |

## OB-05 Availability

when2meet style.

- Title: "When can you tend your plants?"
- Sub: "Drag to paint the times you're usually free. We'll only send reminders then."
- Grid: 7 columns Mon–Sun × 8 rows of 2-hour blocks.

| Block | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|
| Start | 6 AM | 8 AM | 10 AM | 12 PM | 2 PM | 4 PM | 6 PM | 8 PM |

Interaction:

- Pointer-down on a cell sets paint mode to the opposite of that cell's state; every cell the drag enters gets that state.
- A tap toggles one cell.
- Light haptic on each change.
- The grid fits without scrolling, so drag never fights scroll.

Preset chips (applying a preset ORs it into the grid):

| Chip | Effect |
|---|---|
| "Weekday mornings" | Mon–Fri block 0 |
| "Weekday evenings" | Mon–Fri block 6 |
| "Weekend mornings" | Sat–Sun blocks 1–2 |
| "Clear" | empties the grid |

- Live summary: "{careDays} care days · {hours} hrs/week". careDays = days with ≥1 block; hours = blocks × 2.
- Continue is disabled until ≥1 block is selected. Link "Not sure? Use 8–10 AM every day" sets block 1 on all 7 days.

## OB-06 Heard about us

- Title: "How did you hear about Geaux Farm?"
- Single-select: Friend or family, Instagram, TikTok, App Store / Google Play, LSU / campus, Farmers market, Other (text, max 60).
- Buttons "Continue" (enabled after a choice) and "Skip".

## OB-07 Profile summary

- Title: "Your garden profile".
- Rows: Location, Space (type + area), Sun, Goals, Experience, Free time (summary string).
- Tapping a row opens that step in edit mode; Save returns here.
- Primary "Find my first plant" → `HM-01` with the carousel in view.
- Secondary "I'll set up later" → `HM-01b`.

## Persistence

- Answers live in an in-memory Riverpod `OnboardingDraft` notifier. If the app is killed mid-onboarding, it restarts at Welcome (acceptable for a 2-minute flow).
- On finish, one Drift transaction writes `user_profile` (with `onboarding_completed_at = now`) and the primary `spaces` row ([Drift schema](09-architecture#drift-schema)).
- If a source was chosen, a fire-and-forget insert goes to Supabase `attribution_responses` (`source`, `other_text`) ([schema](07-community#supabase-schema)). No user id is attached, there is no retry, and failure is ignored.

## Editing later

Settings rows open the same step screens in single-step edit mode. Changing location rebuilds the climate profile, then recommendations and watering predictions recompute.

## Stored values

Matches the [Dart contracts](09-architecture#dart-contracts).

| Answer | Type | Extra |
|---|---|---|
| Space | `SpaceType{windowsill, balcony, smallYard, largeYard, communityPlot}` | |
| Sun | `SunLevel{shade, partial, full}` | `sunUnsure` |
| Goals | `Goal{food, design, hobby, other}` | `goalOtherText` |
| Experience | `Experience{beginner, intermediate, expert}` | |
| Source | `HeardFrom{friendFamily, instagram, tiktok, appStore, lsuCampus, farmersMarket, other}` | `heardOtherText` |
| Availability | `List<int>` of 7 (Mon..Sun), bit *i* = block *i* | |
