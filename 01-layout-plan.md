# Layout Plan (Figma Brief)

**Status:** planning · **Updated:** 2026-10-07 · **Owner area:** D — App Shell, UX & Design System

The brief the team works from in Figma: file structure, design tokens, components, every frame, and the prototype flows. Behavior and copy live in the linked feature docs; this doc defines how screens look and connect.

Related docs: [Master plan](00-master-plan) · [Onboarding](02-onboarding) · [Plant catalog](03-plant-catalog) · [Recommendations](04-recommendations) · [Garden & care](05-garden-and-care) · [Weather](06-weather) · [Community](07-community) · [Local tab](08-local-tab) · [Architecture](09-architecture) · [Team & timeline](10-team-and-timeline)

## Figma file structure

|Page|Contents|
|---|---|
|`00 Cover`|File title, status, links to these docs|
|`01 Foundations`|Color, type, spacing, radius, icon variables|
|`02 Components`|All components below, with variants|
|`03 Onboarding`|`OB-*` frames|
|`04 Home & Plants`|`HM-*`, `RC-*`, `PD-*` frames|
|`05 Garden & Care`|`GD-*`, `CR-*` frames|
|`06 Weather`|`WX-*` frames|
|`07 Community`|`CM-*` frames|
|`08 Local (stretch)`|`LC-*` frames|
|`09 Settings`|`ST-*` frames|
|`10 Prototype flows`|Flows A–D|
|`99 Archive`|Retired explorations|

Rules:

- Frame naming: `<CODE> <Name>/<state>`, e.g. `OB-05 Availability/default`.
- Base frame 390×844. Every screen is also checked at 360×800.
- Auto layout on everything.
- Tokens are Figma Variables in one "Light" mode (light theme only for MVP).

## Foundations (tokens)

### Colors

|Token|Hex|Use|
|---|---|---|
|`leaf-700`|`#2F6B3A`|Primary buttons, active nav|
|`leaf-500`|`#4C9A5B`|Progress, selected|
|`leaf-100`|`#E3F1E4`|Selected fills|
|`geaux-gold`|`#F2B705`|Accent fills: "Plant now" ribbon, highlights. Never text on white (fails contrast); use `soil-900` text on gold|
|`gold-100`|`#FFF4CC`|Alert backgrounds|
|`tiger-purple`|`#4B2E83`|Community/brand: stars, remix|
|`soil-900`|`#2B2620`|Primary text|
|`soil-600`|`#6B6258`|Secondary text|
|`stone-200`|`#E7E2D9`|Borders|
|`cream-50`|`#FAF7F0`|App background|
|`white`|`#FFFFFF`|Cards|

Compatibility colors:

|Token|Hex|Note|
|---|---|---|
|`great`|`#2E7D32`||
|`good`|`#7CB342`||
|`possible`|`#F9A825`||
|`indoor`|`#8D6E63`|Soil brown, deliberately not red: an incompatible plant is not an error|

Alert colors:

|Token|Hex|
|---|---|
|`frost`|`#3B82C4`|
|`heat`|`#D9480F`|
|`error`|`#C62828`|

### Type

Nunito for everything (matches the Figma file; it replaced the earlier Fraunces/Inter pairing). Google Font under the OFL, bundled as static TTFs.

|Style|Font|Size/line|Weight|
|---|---|---|---|
|`display`|Nunito|32/40|ExtraBold (800)|
|`h1`|Nunito|24/32|ExtraBold (800)|
|`h2`|Nunito|20/28|ExtraBold (800)|
|`body`|Nunito|16/24|Medium (500)|
|`body-sm`|Nunito|14/20|Medium (500)|
|`label`|Nunito|12/16|Bold (700)|
|`caption`|Nunito|11/14|SemiBold (600)|

### Spacing, radius, elevation

|Token|Value|
|---|---|
|Spacing scale|4 / 8 / 12 / 16 / 24 / 32|
|Screen padding|16|
|Radius: chips|8|
|Radius: cards|16|
|Radius: sheets|24|
|Cards|Flat, 2px `stone-200` border with a bottom ledge (bottom edge 4px total); filled elements use a darker ledge of their own hue|
|Shadow|Sheets and dialogs only|
|Minimum touch target|48×48, except availability cells (see `AvailabilityGrid`)|

### Icons

Material Symbols Rounded throughout (e.g. `water_drop`, `schedule`, `eco`).

## Components

Each is a Figma component with the listed variants.

|Component|Variants / spec|
|---|---|
|`PlantCard`|size=`compact` (160×232, carousel) \| `list` (full width, 112 tall); state=`default` \| `inSeason` \| `indoorOnly`. Contents and field sources: [Recommendations — card mapping](04-recommendations#card-mapping)|
|`CompatBadge`|level=`great` \| `good` \| `possible` \| `indoor`|
|`MaintenancePill`|level=`low` \| `medium` \| `high`|
|`SeasonChip`|—|
|`PlantNowRibbon`|—|
|`SelectCard`|single \| multi; selected \| unselected|
|`StepProgress`|5 dots|
|`AvailabilityGrid`|7 cols Mon–Sun × 8 rows of 2-hour blocks; cell 40 wide × 44 tall, 2px gaps; 40-wide row-label column; total about 340 wide (fits 360-wide screens with 16 padding); selected=`leaf-500`|
|`PresetChip`|—|
|`WeatherMini`|—|
|`AlertBanner`|type=`frost` \| `heat` \| `rain` \| `uv` \| `offline`|
|`TaskRow`|type=`water` \| `fertilize` \| `prune` \| `harvest`; state=`due` \| `overdue` \| `rainSkip` \| `done`|
|`PlantingCard`|—|
|`ProgressRing`|—|
|`GuideCard`|—|
|`StatButton`|kind=`star` \| `grow` \| `remix`; active \| inactive|
|`MonthStrip`|12 cells; plant-now months filled `geaux-gold`|
|`ScoreBreakdown`|6 labeled bars|
|`EmptyState`|—|
|`BottomNav`|4-tab and 5-tab variants|
|`BottomSheet`|—|
|`TextField`|—|
|`Button`|primary \| secondary \| text|

## Frames

Onboarding copy is quoted from [Onboarding](02-onboarding); if they ever differ, 02 wins. States listed are the Figma variants to draw.

### Onboarding

#### OB-00 Splash

- **Purpose:** launch screen while the app loads.
- **Contents:** logo/wordmark centered on `cream-50`.
- **Components:** none.
- **States:** default.
- **Prototype:** auto → OB-01 (first run) or HM-01/HM-02 (onboarded).

#### OB-01 Welcome

- **Purpose:** introduce the app and start onboarding. See [02 — Welcome](02-onboarding).
- **Contents:** title "Grow something at home."; sub "Tell us about your space and we'll match you with plants that thrive where you live."; primary `Button` "Get started"; footnote "Takes about 2 minutes. No account needed."
- **Components:** `Button`.
- **States:** default.
- **Prototype:** "Get started" → OB-02.

#### OB-02 Location

- **Purpose:** pick the city that drives the climate profile.
- **Contents:** back + `StepProgress` (dot 1, Location); title "Where do you live?"; sub "We use your city's climate — rainfall, humidity, sunlight, UV and seasons — to pick plants that will thrive."; `TextField` placeholder "Search city or ZIP"; result rows "{name}, {admin1}, {country_code}"; secondary `Button` "Use my current location".
- **Components:** `StepProgress`, `TextField`, `Button`.
- **States:** empty, typing-results, gps-loading, no-results ("No matches. Try a nearby city or ZIP."), error (includes the denied-location snackbar "Location is off — search for your city instead.").
- **Prototype:** result row → OB-02b.

#### OB-02b Climate reveal

- **Purpose:** show the derived climate so the user can confirm it.
- **Contents:** loading text "Reading 5 years of local weather…"; climate card with "Zone {zone}", "Summer highs ~{max monthly avgHigh}°F", "Winter lows ~{min monthly avgLow}°F", "{annual precip} in of rain a year", humidity label ("Humid" / "Moderate" / "Dry"), frost line ("Last spring frost ~{Mon D}" or "Frost is rare here"); primary `Button` "Looks right".
- **Components:** `Button`.
- **States:** loading, default, error ("Couldn't load climate data." with "Retry" and "Continue anyway").
- **Prototype:** "Looks right" / "Continue anyway" → OB-03.

#### OB-03 Space

- **Purpose:** capture space type, area, sun, and rain exposure.
- **Contents:** `StepProgress` (Space); title "Where will your plants live?"; five `SelectCard`s (Windowsill / indoors — "A sunny window or indoor shelf"; Balcony or patio — "Pots and containers outside"; Small yard bed — "Under 50 sq ft of ground"; Large yard — "50+ sq ft of ground"; Community plot — "A shared garden bed"); "About how much room?" slider with label "≈ {n} sq ft · {comparison}"; "How much direct sun does it get?" options Full sun "6+ hours", Partial "3–6 hours", Shade "Under 3 hours", Not sure "We'll assume partial — you can check later"; balcony/patio only: switch "Rain reaches my plants".
- **Components:** `StepProgress`, `SelectCard` (single), slider, `Button`.
- **States:** default, balcony-selected (rain switch visible).
- **Prototype:** Continue → OB-04.

#### OB-04 Goals

- **Purpose:** capture goals and experience.
- **Contents:** `StepProgress` (Goals); title "Why do you want to grow?"; multi-select `SelectCard`s Food "Herbs, veggies & fruit", Design "Flowers, shrubs & curb appeal", Hobby "Something calming to care for", Other (reveals a text field); "Have you grown plants before?" segmented New to this / A little / A lot.
- **Components:** `StepProgress`, `SelectCard` (multi), `TextField`, `Button`.
- **States:** default, other-selected.
- **Prototype:** Continue → OB-05.

#### OB-05 Availability

- **Purpose:** when2meet-style grid of free time; drives care-fit and reminder times.
- **Contents:** `StepProgress` (Time); title "When can you tend your plants?"; sub "Drag to paint the times you're usually free. We'll only send reminders then."; `AvailabilityGrid`; `PresetChip`s "Weekday mornings", "Weekday evenings", "Weekend mornings", "Clear"; live summary "{careDays} care days · {hours} hrs/week"; link "Not sure? Use 8–10 AM every day"; Continue (disabled until ≥1 block).
- **Components:** `StepProgress`, `AvailabilityGrid`, `PresetChip`, `Button`.
- **States:** empty, painted, preset-applied.
- **Prototype:** Continue → OB-06.

#### OB-06 Heard about us

- **Purpose:** optional attribution question.
- **Contents:** `StepProgress` (Source); title "How did you hear about Geaux Farm?"; single-select Friend or family, Instagram, TikTok, App Store / Google Play, LSU / campus, Farmers market, Other (text); `Button`s "Continue" and "Skip".
- **Components:** `StepProgress`, `SelectCard` (single), `TextField`, `Button`.
- **States:** default, selected, other-selected.
- **Prototype:** Continue / Skip → OB-07.

#### OB-07 Profile summary

- **Purpose:** review answers before Home.
- **Contents:** title "Your garden profile"; rows Location, Space, Sun, Goals, Experience, Free time; primary "Find my first plant"; secondary "I'll set up later".
- **Components:** `Button`, list rows.
- **States:** default.
- **Prototype:** row → that step in edit mode (Save returns here); "Find my first plant" → HM-01; "I'll set up later" → HM-01b.

### Home & plants

#### HM-01 Home first-run

- **Purpose:** guide the user to a first plant.
- **Contents:** app bar with greeting + gear; `WeatherMini`; season line, e.g. "Fall · Cool-season planting in Baton Rouge" (rule in [04](04-recommendations#season-line)); "Pick your first plant" header with "See all"; compact `PlantCard` carousel of the top 10; text `Button` "I'll pick later"; `BottomNav`.
- **Components:** `WeatherMini`, `PlantCard` (compact), `Button`, `BottomNav`.
- **States:** default, loading (climate pending), offline.
- **Prototype:** card → PD-01; "See all" → RC-01; "I'll pick later" → HM-01b; `WeatherMini` → WX-01; gear → ST-01.

#### HM-01b Home first-run collapsed

- **Purpose:** after "I'll pick later", keep a light nudge.
- **Contents:** as HM-01, but the carousel becomes a single slim "Pick your first plant" card that stays until the first planting exists.
- **Components:** `WeatherMini`, card, `BottomNav`.
- **States:** default.
- **Prototype:** slim card → RC-01.

#### HM-02 Home active

- **Purpose:** daily dashboard once a planting exists.
- **Contents:** `AlertBanner`s; "Today" `TaskRow`s grouped by availability block; garden snapshot row; "In season now" carousel; "Top guide this week" `GuideCard`.
- **Components:** `AlertBanner`, `TaskRow`, `PlantingCard`, `PlantCard` (compact), `GuideCard`, `WeatherMini`, `BottomNav`.
- **States:** default, no-tasks-today, loading, offline.
- **Prototype:** `TaskRow` → CR-01; snapshot → GD-02; carousel card → PD-01; `GuideCard` → CM-02.

#### RC-01 Recommendations

- **Purpose:** full sorted plant list.
- **Contents:** filter chips All / Food / Herbs / Flowers / Shrubs / Indoor / Low maintenance (mapping in [04](04-recommendations#filters)); search `TextField`; list `PlantCard`s.
- **Components:** chips, `TextField`, `PlantCard` (list), `EmptyState`.
- **States:** default, loading, empty (no matches).
- **Prototype:** card → PD-01.

#### PD-01 Plant detail

- **Purpose:** explain one plant and its fit.
- **Contents:** hero image; name; `CompatBadge`; `ScoreBreakdown`; time to grow; daily/weekly care; `SeasonChip`s; `MonthStrip`; tips; image credit; sticky "Grow this".
- **Components:** `CompatBadge`, `ScoreBreakdown`, `MaintenancePill`, `SeasonChip`, `MonthStrip`, `Button`.
- **States:** default, indoorOnly (chip "Indoor / greenhouse").
- **Prototype:** "Grow this" → PD-02.

#### PD-02 Grow this sheet

- **Purpose:** configure and add a planting. Behavior in [05](05-garden-and-care#grow-this-flow).
- **Contents:** setup segmented Outdoors/Indoors/Greenhouse with re-scored badge; incompatibility warning text; container toggle; start method; planted date; optional nickname; "Add to my garden".
- **Components:** `BottomSheet`, `CompatBadge`, `Button`.
- **States:** default, outdoor-warning.
- **Prototype:** "Add to my garden" → PD-03.

#### PD-03 Added

- **Purpose:** confirm and ask for reminders in context.
- **Contents:** success message; first task "Water it in today"; reminder pre-prompt "Get reminders during your free times?" with "Turn on" / "Not now".
- **Components:** `TaskRow`, `Button`.
- **States:** default, permission-already-asked (no pre-prompt).
- **Prototype:** "Turn on" / "Not now" → HM-02.

### Garden & care

#### GD-01 My Garden

- **Purpose:** list plantings and guide projects.
- **Contents:** sections Active / Planned / Projects.
- **Components:** `PlantingCard`, `ProgressRing`, `EmptyState`, `BottomNav`.
- **States:** default, empty ([05](05-garden-and-care#screens) copy, links to RC-01).
- **Prototype:** planting → GD-02; project → GD-03; empty CTA → RC-01.

#### GD-02 Planting detail

- **Purpose:** one planting's status, actions, and log.
- **Contents:** as listed in [05 — Screens](05-garden-and-care#screens).
- **Components:** `ProgressRing`, `TaskRow`, `Button`.
- **States:** default, foliage (no ring), harvested.
- **Prototype:** Water → updated next-water chip.

#### GD-03 Guide project

- **Purpose:** a copied community guide.
- **Contents:** materials checklist; steps checklist; linked plantings.
- **Components:** checklist rows, `PlantingCard`.
- **States:** default.
- **Prototype:** linked planting → GD-02.

#### CR-01 Care schedule

- **Purpose:** the daily care list.
- **Contents:** 7-day selector; tasks grouped by block; Overdue section; "Rain expected tomorrow — consider skipping" state ([05](05-garden-and-care#watering-model)).
- **Components:** `TaskRow`, `AlertBanner`, `EmptyState`, `BottomNav`.
- **States:** default, overdue, rainSkip, empty.
- **Prototype:** swipe/mark done → `TaskRow` done state.

#### CR-02 Notification mock

- **Purpose:** show reminder appearance on Android and iOS (format in [05](05-garden-and-care#notifications)).
- **Contents:** Android and iOS notification mockups.
- **Components:** none.
- **States:** Android, iOS.
- **Prototype:** tap → CR-01.

### Weather

#### WX-01 Weather

- **Purpose:** weather and local climate detail. Data in [06](06-weather#weather-ui).
- **Contents:** current conditions; alerts; 7-day strip; UV; humidity; cloud cover; sunrise/sunset/daylight; "Your climate" section with monthly normals chart, zone, frost dates; Open-Meteo attribution footer.
- **Components:** `AlertBanner`, chart.
- **States:** default, loading, offline (`AlertBanner offline`), error (no cache).
- **Prototype:** back → HM-01/HM-02.

### Community

#### CM-01 Feed

- **Purpose:** browse guides.
- **Contents:** tabs Top / Trending / New; filter chips; search.
- **Components:** `GuideCard`, `TextField`, chips, `BottomNav`.
- **States:** default, loading, empty, error.
- **Prototype:** card → CM-02; profile → CM-05.

#### CM-02 Guide detail

- **Purpose:** read and act on a guide.
- **Contents:** cover; author; 3 `StatButton`s; cost/time/difficulty row; materials; steps; plants with compat badges; "Remixed from" link; overflow → Report.
- **Components:** `StatButton`, `CompatBadge`, `BottomSheet`.
- **States:** default, loading, error, starred, growing.
- **Prototype:** Star (signed out) → CM-04; Grow this → GD-03; Remix → CM-03a.

#### CM-03a–e Guide editor

- **Purpose:** create or edit a guide.
- **Contents:** CM-03a Basics, CM-03b Materials, CM-03c Steps, CM-03d Plants, CM-03e Preview.
- **Components:** `TextField`, `SelectCard`, `Button`, `StepProgress`.
- **States:** default, validation-error.
- **Prototype:** a → b → c → d → e; Publish → CM-02.

#### CM-04 Sign-in sheet

- **Purpose:** sign in on first community action.
- **Contents:** email → 6-digit code → username.
- **Components:** `BottomSheet`, `TextField`, `Button`.
- **States:** email, code, username, error.
- **Prototype:** done → originating action.

#### CM-05 My profile

- **Purpose:** the user's guides and stars.
- **Contents:** My guides with drafts; Starred.
- **Components:** `GuideCard`, `EmptyState`.
- **States:** default, empty.
- **Prototype:** draft → CM-03a; guide → CM-02.

### Local (stretch)

See [Local tab](08-local-tab#screens).

#### LC-01 Local hub

- **Purpose:** markets and the seed/tip board.
- **Contents:** extension office card at top ([08](08-local-tab#extension-office-card)); segmented Markets / Board.
- **Components:** segmented control, list rows, `EmptyState`, `BottomNav` (5 tabs).
- **States:** default, loading, empty, error.
- **Prototype:** board post → LC-02; new → LC-03.

#### LC-02 Board post

- **Purpose:** view a post and replies.
- **Contents:** per [08](08-local-tab#screens).
- **Components:** `TextField`, `Button`.
- **States:** default, closed.
- **Prototype:** back → LC-01.

#### LC-03 New board post

- **Purpose:** compose a post.
- **Contents:** per [08](08-local-tab#screens).
- **Components:** `SelectCard`, `TextField`, `Button`.
- **States:** default, validation-error.
- **Prototype:** Post → LC-02.

### Settings

#### ST-01 Settings

- **Purpose:** edit preferences and account.
- **Contents:** edit each onboarding answer; units °F/in vs °C/mm; notifications on/off; account sign-in/out; about + data attribution.
- **Components:** list rows, switches, `Button`.
- **States:** signed-in, signed-out.
- **Prototype:** answer row → that onboarding step in edit mode; sign-in → CM-04.

## Prototype flows

Page `10 Prototype flows`. Same journeys as [master plan — core journeys](00-master-plan).

|Flow|Path|
|---|---|
|A — first run → first plant|OB-00 → OB-01 → OB-02 → OB-02b → OB-03 → OB-04 → OB-05 → OB-06 → OB-07 → HM-01 → PD-01 → PD-02 → PD-03 → HM-02|
|B — reminder → mark watered|CR-02 → CR-01 → `TaskRow` done|
|C — community → Grow this|CM-01 → CM-02 → GD-03 (planned plantings in GD-01)|
|D — publish a guide|CM-01 → CM-04 → CM-03a–e → CM-02|

```mermaid
flowchart LR
  OB01["OB-01 Welcome"] --> OB02["OB-02 Location"] --> OB02b["OB-02b Climate reveal"] --> OB03["OB-03 Space"] --> OB04["OB-04 Goals"] --> OB05["OB-05 Availability"] --> OB06["OB-06 Heard about us"] --> OB07["OB-07 Profile summary"]
  OB07 --> HM01["HM-01 Home first-run"]
  OB07 --> HM01b["HM-01b Collapsed"]
  HM01 --> PD01["PD-01 Plant detail"] --> PD02["PD-02 Grow this sheet"] --> PD03["PD-03 Added"] --> HM02["HM-02 Home active"]
```

## Design review checklist

- [ ] Every frame has loading/empty/error states where data is remote.
- [ ] Text contrast ≥ 4.5:1.
- [ ] Touch targets meet 48×48 (availability cells excepted).
- [ ] Every screen fits at 360 wide.
- [ ] Copy matches [02-onboarding.md](02-onboarding).
