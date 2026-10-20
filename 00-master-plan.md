# Geaux Farm — Master Plan

**Status:** planning · **Updated:** 2026-10-20 · **Owner area:** All

The single entry point for the Geaux Farm planning set: vision, feedback on the original outline, feature tiers, information architecture, core journeys, and an index of every other doc.

Related docs: [Layout plan](01-layout-plan) · [Onboarding](02-onboarding) · [Plant catalog](03-plant-catalog) · [Recommendations](04-recommendations) · [Garden and care](05-garden-and-care) · [Weather](06-weather) · [Community](07-community) · [Local tab](08-local-tab) · [Architecture](09-architecture) · [Team and timeline](10-team-and-timeline)

## Header

> Grow something at home — wherever home is.

- **Platform:** Flutter (Android + iOS)
- **Backend:** Supabase
- **Weather and climate:** Open-Meteo
- **Team:** 4 people, 3-week build
- **App repo:** `geaux_farm/`

## Product principles

- First plant chosen in under 3 minutes from install.
- Local-first: onboarding, recommendations, garden, and reminders all work with no account. An account is needed only to star, post, or remix.
- Every recommendation explains itself through a score breakdown.
- Care is weather-aware, not fixed timers.
- Community guides are structured (materials + steps + plants), so they can be copied into a garden like a GitHub repo.

## Feedback on the original outline

The outline is strong. These are the places where we push back or extend it.

|#|Idea|Feedback|What we do|
|---|---|---|---|
|1|City → climate|The city gives climate but not the light at the user's actual spot, and sun hours decide success more than any other single factor.|Add a sun-exposure question to the Space step ([02](02-onboarding)).|
|2|Seasons|Calendar seasons are wrong for gardening: Baton Rouge "winter" is prime greens season.|"In season" is computed from local monthly temperature normals ([04](04-recommendations#in-season-rule)).|
|3|when2meet grid|Fine-grained grids are fiddly on phones, and the answer should do more than filter plants.|Use 2-hour blocks from 6 AM to 10 PM (7×8 grid) that fit on one screen. The grid drives both care-fit scoring and reminder times.|
|4|Compatibility|One number hides the reasons.|The card shows a score and label. The detail page shows a 6-part breakdown ([04](04-recommendations#score-breakdown)).|
|5|Incompatible plants|Hiding them removes options the user could still grow with the right setup.|Never hidden. Shown with an "Indoor / greenhouse" chip. The Grow-this flow lets the user pick a setup and re-scores for it ([05](05-garden-and-care#grow-this-flow)).|
|6|Community "copy"|Free-form posts can't be copied.|Guides are structured. "Grow this" copies the materials checklist, steps, and plants into My Garden ([07](07-community#grow-this)).|
|7|Ranking by stars|Stars alone are rich-get-richer: old posts stay on top forever.|Default tab is Top (all-time stars), as requested. Add Trending (stars in last 7 days) and New tabs ([07](07-community#feed-and-ranking)).|
|8|Watering|Fixed schedules overwater in rainy places like Louisiana.|Evapotranspiration-and-rain deficit model ([05](05-garden-and-care#watering-model)).|
|9|Accounts|Forcing sign-up during onboarding kills completion.|Ask for sign-in only on the first community action ([07](07-community#auth)).|
|10|"How did you hear about us"|Low value to the user.|Put it last and make it skippable.|
|11|Plant data|Big APIs have inconsistent fields, and none carries our scoring fields ([03](03-plant-catalog#plant-data-apis)).|Use a curated 60-plant JSON, written by hand from extension and seed-company sources ([03](03-plant-catalog#authoring-workflow)), with a schema that is importer-ready ([03](03-plant-catalog#api-importer-readiness)).|

## Feature map

|Feature|Tier|Doc|
|---|---|---|
|Onboarding|MVP|[02](02-onboarding)|
|Climate profile|MVP|[04](04-recommendations#climate-profile)|
|Recommendations + first-plant flow|MVP|[04](04-recommendations), [05](05-garden-and-care#grow-this-flow)|
|My Garden|MVP|[05](05-garden-and-care#plantings)|
|Care schedule + reminders|MVP|[05](05-garden-and-care#notifications)|
|Weather card / screen / alerts|MVP|[06](06-weather)|
|Community read / star / sign-in / post / grow-this / remix / report|MVP|[07](07-community)|
|Settings (edit answers, units, notifications)|MVP|[02](02-onboarding#editing-later), [01](01-layout-plan)|
|Journal photos on plantings|MVP-if-time|[05](05-garden-and-care#screens)|
|Step images in guides|MVP-if-time|[07](07-community#editor)|
|Local tab|Stretch|[08](08-local-tab)|
|Everything else|Backlog|[Idea backlog](#idea-backlog-post-mvp)|

## Information architecture

Weather is not a tab. It is a Home card that opens the Weather screen: weather is context, while care is the daily action. Settings is reached from the avatar/gear icon in the Home app bar. The bottom nav has 4 tabs until Local ships, then 5.

```mermaid
flowchart TD
  Nav["Bottom nav"]
  Nav --> Home
  Nav --> Garden
  Nav --> Care
  Nav --> Community
  Nav -.-> Local["Local - stretch"]

  Home --> Recs[Recommendations]
  Home --> Weather["Weather - via Home card"]
  Home --> Settings["Settings - via gear icon"]
  Recs --> PlantDetail["Plant detail"]
  Home --> PlantDetail
  Garden --> PlantingDetail["Planting detail"]
  Garden --> GuideProject["Guide project"]
  Community --> GuideDetail["Guide detail"]
  Community --> GuideEditor["Guide editor"]
  GuideDetail --> GuideEditor
```

## Core journeys

### A. First run to first plant

```mermaid
flowchart LR
  A1[Install] --> A2[Onboarding] --> A3["Climate reveal"] --> A4["Profile summary"]
  A4 --> A5["Home first-run"] --> A6["Plant card"] --> A7["Plant detail"]
  A7 --> A8["Grow this"] --> A9["Reminder permission"] --> A10["Home with today's tasks"]
```

### B. Reminder to watered

```mermaid
flowchart LR
  B1["Reminder notification"] --> B2["Care tab"] --> B3["Mark watered"] --> B4["Schedule recomputes"]
```

### C. Community guide into the garden

```mermaid
flowchart LR
  C1["Community feed"] --> C2[Guide] --> C3["Grow this"] --> C4["Guide project + planned plantings in Garden"]
```

### D. Publish a guide

```mermaid
flowchart LR
  D1[Community] --> D2["Sign in"] --> D3[Editor] --> D4[Publish]
```

## Architecture at a glance

Details in [Architecture](09-architecture).

- Flutter + Riverpod + go_router ([stack](09-architecture#stack)).
- Drift on-device DB holds all personal data ([schema](09-architecture#drift-schema)).
- Supabase: Auth (email OTP), Postgres + RLS, Storage (community only) ([Supabase](09-architecture#supabase)).
- Open-Meteo for geocoding, forecast, and archive (no API key). phzmapi.org for US hardiness zones.
- Bundled `assets/plants/plants.json` ([catalog](03-plant-catalog)).

## Milestones summary

Full schedule in [Team and timeline](10-team-and-timeline#milestones-and-gates).

|Gate|Statement|
|---|---|
|Gate 1 (Day 7)|A fresh install on an Android emulator completes onboarding for a real city, shows the climate reveal, and lands on Home with a correctly sorted first-plant carousel from ≥30 plants.|
|Gate 2 (Day 14)|Adding a plant schedules a reminder that fires in the user's next free block; marking it watered reschedules; a star from one account shows in the count on another device.|
|Gate 3|The demo script passes end-to-end on one Android and one iOS device or simulator ([demo script](10-team-and-timeline#demo-script)).|

## Idea backlog (post-MVP)

- Plant ID by photo (Pl@ntNet API).
- Harvest log with "grocery money saved".
- Companion-planting hints.
- Pest & disease guide library.
- Square-foot garden layout planner.
- Cross-device garden sync via Supabase.
- Home-screen widget for today's tasks.
- Seasonal community challenges and badges.
- Guide comments.
- Spanish localization.
- Plant API importer (Perenual) per [03](03-plant-catalog#api-importer-readiness).

## Doc index

|File|Purpose|
|---|---|
|[00-master-plan.md](00-master-plan)|Vision, feedback on the outline, feature tiers, IA, journeys, doc index, idea backlog|
|[01-layout-plan.md](01-layout-plan)|Figma brief: file structure, tokens, components, every frame, prototype flows|
|[02-onboarding.md](02-onboarding)|Onboarding steps, exact copy, controls, validation, persistence|
|[03-plant-catalog.md](03-plant-catalog)|`plants.json` schema, authoring rules, 60-plant seed list, 4 full records|
|[04-recommendations.md](04-recommendations)|Climate profile derivation, compatibility scoring, in-season rule, sorting, card mapping, worked example|
|[05-garden-and-care.md](05-garden-and-care)|My Garden, Grow-this flow, plantings, weather-adjusted watering, tasks, notifications|
|[06-weather.md](06-weather)|Open-Meteo integration, caching, weather UI, garden alerts|
|[07-community.md](07-community)|Guides, star / grow-this / remix, ranking, editor, moderation, Supabase schema + RLS|
|[08-local-tab.md](08-local-tab)|Stretch: farmers markets, seed & tip board, privacy rules|
|[09-architecture.md](09-architecture)|Stack, packages, folder layout, routes, Drift schema, Dart contracts, offline matrix, testing|
|[10-team-and-timeline.md](10-team-and-timeline)|SME areas (no assignments), 3-week milestones and gates, cut order, working agreements|

## Glossary

|Term|Definition|
|---|---|
|Compatibility score|A 0–100 sum of six weighted fits (climate, light, space, care, goals, experience) for one plant in one setup ([04](04-recommendations#scoring)).|
|In season|A plant is in season this month when the local monthly mean suits planting and the following growing window stays within its temperature range ([04](04-recommendations#in-season-rule)).|
|Care day|A day of the week on which the user has painted at least one availability block.|
|Availability block|One of eight 2-hour slots from 6 AM to 10 PM on a given weekday, painted in the onboarding grid ([02](02-onboarding)).|
|Setup (outdoor/indoor/greenhouse)|Where a planting grows; indoor and greenhouse use a fixed indoor climate, and greenhouse also assumes full light ([04](04-recommendations#indoor-and-greenhouse-model)).|
|Planting|One plant in the user's garden, with a setup, start method, planted date, and status of planned, active, harvested, or removed ([05](05-garden-and-care#plantings)).|
|Guide|A structured community post of materials, steps, and catalog plants that can be copied into a garden ([07](07-community#concepts)).|
|Star|A public, sign-in-required vote on a guide that drives Top and Trending ranking ([07](07-community#star)).|
|Grow this|Copies a guide into My Garden as a guide project plus planned plantings; works without an account ([07](07-community#grow-this)).|
|Remix|Forks a guide into the user's own editable draft linked back to the original ([07](07-community#remix)).|
|Guide project|The on-device copy of a guide created by Grow this, with checkable materials and steps and linked plantings ([05](05-garden-and-care#screens)).|
