# Progress

_Snapshot as of 2026-10-20. Source: GitHub issues, PRs, and the kanban board._

Process note: issues close only when a milestone branch lands on `main`, and the board status is maintained by hand. The two disagree in places (for example [#31](https://github.com/isaachumphries/geaux-farm/issues/31), [#53](https://github.com/isaachumphries/geaux-farm/issues/53), and [#63](https://github.com/isaachumphries/geaux-farm/issues/63) are closed but still show In progress, and [#41](https://github.com/isaachumphries/geaux-farm/issues/41), [#43](https://github.com/isaachumphries/geaux-farm/issues/43), and [#59](https://github.com/isaachumphries/geaux-farm/issues/59) are open in Backlog with no PR titled for them). The counts below use the board status as it stands.

## At a glance

| Gate | Issues | Closed | Done | In review | In progress | Ready | Backlog | Landed on main |
|---|---|---|---|---|---|---|---|---|
| Gate 1: Foundation & onboarding | 28 | 19 | 16 | 0 | 7 | 0 | 5 | Yes. [#92](https://github.com/isaachumphries/geaux-farm/pull/92) merged 2026-10-14 and [#133](https://github.com/isaachumphries/geaux-farm/pull/133) merged 2026-10-20. `origin/milestone/gate-1` has 0 commits that are not in `origin/main`. |
| Gate 2: Core loop | 18 | 8 | 8 | 0 | 4 | 0 | 6 | No. [#93](https://github.com/isaachumphries/geaux-farm/pull/93) landed an early slice on 2026-10-14, but `origin/milestone/gate-2` is now 111 commits ahead of `origin/main`. |
| Gate 3: Community write & polish | 16 | 0 | 0 | 0 | 0 | 0 | 16 | No. The branch has not been started. |
| No gate | 16 | - | 7 | 0 | 2 | 3 | 4 | - |

The board has 78 items and the repo has 78 issues. No item is in the "In review" column. The three Ready items are the epics [#7](https://github.com/isaachumphries/geaux-farm/issues/7), [#10](https://github.com/isaachumphries/geaux-farm/issues/10), and [#12](https://github.com/isaachumphries/geaux-farm/issues/12). The "No gate" row includes the epics, the original course tasks, and the fix issues [#124](https://github.com/isaachumphries/geaux-farm/issues/124), [#125](https://github.com/isaachumphries/geaux-farm/issues/125), [#126](https://github.com/isaachumphries/geaux-farm/issues/126), and [#134](https://github.com/isaachumphries/geaux-farm/issues/134). `origin/main` also has 19 commits that are not in `origin/milestone/gate-2`, from the fixes in [#127](https://github.com/isaachumphries/geaux-farm/pull/127) and [#132](https://github.com/isaachumphries/geaux-farm/pull/132).

## By epic

### [#12](https://github.com/isaachumphries/geaux-farm/issues/12) Epic: App shell & onboarding (epic board status: Ready)

| Issue | Title | Gate | Board | Merged PRs |
|---|---|---|---|---|
| [#15](https://github.com/isaachumphries/geaux-farm/issues/15) | CI: build Android instead of web and keep format/analyze/test gates | Gate 1 | Done | - |
| [#31](https://github.com/isaachumphries/geaux-farm/issues/31) | Scaffold app architecture and cut over from the garden-info prototype | Gate 1 | In progress | [#77](https://github.com/isaachumphries/geaux-farm/pull/77) |
| [#35](https://github.com/isaachumphries/geaux-farm/issues/35) | Design tokens, Material 3 theme, and bundled Fraunces/Inter fonts | Gate 1 | Done | [#78](https://github.com/isaachumphries/geaux-farm/pull/78) |
| [#41](https://github.com/isaachumphries/geaux-farm/issues/41) | Router: go_router route table, 4-tab shell, onboarding redirect | Gate 1 | Backlog | - |
| [#53](https://github.com/isaachumphries/geaux-farm/issues/53) | Core shared widgets: Button, SelectCard, StepProgress, TextField, BottomSheet, EmptyState, PresetChip, BottomNav | Gate 1 | In progress | [#79](https://github.com/isaachumphries/geaux-farm/pull/79) |
| [#56](https://github.com/isaachumphries/geaux-farm/issues/56) | Onboarding: "How did you hear about us" (OB-06) + anonymous attribution insert | Gate 1 | Done | - |
| [#59](https://github.com/isaachumphries/geaux-farm/issues/59) | Onboarding: OnboardingDraft notifier, step navigation, Welcome (OB-01) | Gate 1 | Backlog | - |
| [#61](https://github.com/isaachumphries/geaux-farm/issues/61) | Onboarding: Location search (OB-02) with Open-Meteo geocoding and current location | Gate 1 | Done | - |
| [#65](https://github.com/isaachumphries/geaux-farm/issues/65) | Onboarding: Climate reveal (OB-02b) | Gate 1 | Done | - |
| [#66](https://github.com/isaachumphries/geaux-farm/issues/66) | Onboarding: Space (OB-03) and Goals (OB-04) steps | Gate 1 | Done | - |
| [#67](https://github.com/isaachumphries/geaux-farm/issues/67) | Onboarding: AvailabilityGrid widget and Availability step (OB-05) | Gate 1 | Done | - |
| [#69](https://github.com/isaachumphries/geaux-farm/issues/69) | Onboarding: Profile summary (OB-07), Drift persistence, single-step edit mode | Gate 1 | Done | - |
| [#70](https://github.com/isaachumphries/geaux-farm/issues/70) | Onboarding happy-path widget test with the Baton Rouge fixture | Gate 1 | Done | [#104](https://github.com/isaachumphries/geaux-farm/pull/104) |
| [#73](https://github.com/isaachumphries/geaux-farm/issues/73) | Home active (HM-02): alerts, today's tasks by block, garden snapshot, in-season carousel, top guide | Gate 2 | Backlog | - |

### [#10](https://github.com/isaachumphries/geaux-farm/issues/10) Connect a database to store the user's information (such as garden information, location, weather, garden information they shared) (epic board status: Ready)

| Issue | Title | Gate | Board | Merged PRs |
|---|---|---|---|---|
| [#33](https://github.com/isaachumphries/geaux-farm/issues/33) | Dart contracts: enums and domain models (Day-2 freeze) | Gate 1 | Done | [#80](https://github.com/isaachumphries/geaux-farm/pull/80) |
| [#43](https://github.com/isaachumphries/geaux-farm/issues/43) | Drift database v1: all tables from the schema plus stream providers | Gate 1 | Backlog | - |
| [#44](https://github.com/isaachumphries/geaux-farm/issues/44) | Core: HTTP client with 15 s timeout, typed exceptions, unit conversions | Gate 1 | Done | - |
| [#46](https://github.com/isaachumphries/geaux-farm/issues/46) | Supabase project and migration 0001_init.sql (schema, triggers, RLS, storage) with pgTAP tests | Gate 1 | In progress | [#102](https://github.com/isaachumphries/geaux-farm/pull/102) |
| [#47](https://github.com/isaachumphries/geaux-farm/issues/47) | Supabase client init, env wiring, and the portability import rule | Gate 1 | Done | [#108](https://github.com/isaachumphries/geaux-farm/pull/108) |
| [#48](https://github.com/isaachumphries/geaux-farm/issues/48) | CI: run Supabase migrations and pgTAP tests on every PR | Gate 2 | Done | [#118](https://github.com/isaachumphries/geaux-farm/pull/118) |

### [#9](https://github.com/isaachumphries/geaux-farm/issues/9) Connect a weather API to detect the weather of the user's location they input (epic board status: Backlog)

| Issue | Title | Gate | Board | Merged PRs |
|---|---|---|---|---|
| [#25](https://github.com/isaachumphries/geaux-farm/issues/25) | Climate profile build: archive fetch, monthly normals, zone, frost dates, Drift persistence | Gate 1 | Backlog | - |
| [#26](https://github.com/isaachumphries/geaux-farm/issues/26) | climateProvider with rebuild rules (location change, >365 days, failed onboarding build) | Gate 1 | Backlog | - |
| [#27](https://github.com/isaachumphries/geaux-farm/issues/27) | Weather: forecast fetch, Drift cache, staleness and refresh rules, weatherProvider | Gate 2 | In progress | [#84](https://github.com/isaachumphries/geaux-farm/pull/84) |
| [#28](https://github.com/isaachumphries/geaux-farm/issues/28) | Weather UI: WeatherMini card and WX-01 screen with climate chart and attribution | Gate 2 | Done | [#85](https://github.com/isaachumphries/geaux-farm/pull/85), [#91](https://github.com/isaachumphries/geaux-farm/pull/91), [#111](https://github.com/isaachumphries/geaux-farm/pull/111) |
| [#29](https://github.com/isaachumphries/geaux-farm/issues/29) | Garden alerts: frost, heat, heavy-rain, UV banners and frost-eve notifications | Gate 2 | Backlog | - |

### [#7](https://github.com/isaachumphries/geaux-farm/issues/7) Create a system that suggests possible additions to a user's garden (epic board status: Ready)

| Issue | Title | Gate | Board | Merged PRs |
|---|---|---|---|---|
| [#37](https://github.com/isaachumphries/geaux-farm/issues/37) | Catalog: Plant model, plants.json loader, validation test, and the 4 reference records | Gate 1 | Done | [#81](https://github.com/isaachumphries/geaux-farm/pull/81), [#86](https://github.com/isaachumphries/geaux-farm/pull/86), [#101](https://github.com/isaachumphries/geaux-farm/pull/101) |
| [#40](https://github.com/isaachumphries/geaux-farm/issues/40) | Catalog: author plant records to 30 for Gate 1 (with images and credits) | Gate 1 | In progress | [#105](https://github.com/isaachumphries/geaux-farm/pull/105), [#106](https://github.com/isaachumphries/geaux-farm/pull/106), [#113](https://github.com/isaachumphries/geaux-farm/pull/113) |
| [#52](https://github.com/isaachumphries/geaux-farm/issues/52) | Catalog: author the remaining 30 plant records (Day 12) and turn on strict validation | Gate 2 | In progress | [#120](https://github.com/isaachumphries/geaux-farm/pull/120) |
| [#58](https://github.com/isaachumphries/geaux-farm/issues/58) | Recommendations: inSeason rule and scorePlant (six fits, indoor/greenhouse model) with fixture tests | Gate 1 | Done | [#82](https://github.com/isaachumphries/geaux-farm/pull/82) |
| [#63](https://github.com/isaachumphries/geaux-farm/issues/63) | Recommendations: sorting, filters, search, season line, and recommendationsProvider | Gate 1 | In progress | [#83](https://github.com/isaachumphries/geaux-farm/pull/83), [#87](https://github.com/isaachumphries/geaux-farm/pull/87) |
| [#68](https://github.com/isaachumphries/geaux-farm/issues/68) | PlantCard, CompatBadge, and Home first-run (HM-01 / HM-01b) carousel | Gate 1 | Done | [#88](https://github.com/isaachumphries/geaux-farm/pull/88), [#89](https://github.com/isaachumphries/geaux-farm/pull/89), [#110](https://github.com/isaachumphries/geaux-farm/pull/110) |
| [#71](https://github.com/isaachumphries/geaux-farm/issues/71) | Recommendations list (RC-01) with filter chips and search | Gate 1 | In progress | - |
| [#74](https://github.com/isaachumphries/geaux-farm/issues/74) | Plant detail (PD-01): score breakdown, month strip, care, tips, image credit | Gate 2 | In progress | [#114](https://github.com/isaachumphries/geaux-farm/pull/114) |

### [#8](https://github.com/isaachumphries/geaux-farm/issues/8) Create a system that suggests possible maintenance to keep the garden healthy (epic board status: In progress)

| Issue | Title | Gate | Board | Merged PRs |
|---|---|---|---|---|
| [#17](https://github.com/isaachumphries/geaux-farm/issues/17) | Care domain: waterDue deficit model, other care tasks, rain hint, and planting stage | Gate 2 | Done | [#103](https://github.com/isaachumphries/geaux-farm/pull/103) |
| [#18](https://github.com/isaachumphries/geaux-farm/issues/18) | Care scheduling: slotFor into free time and careScheduleProvider (next 7 days) | Gate 2 | Done | [#107](https://github.com/isaachumphries/geaux-farm/pull/107) |
| [#19](https://github.com/isaachumphries/geaux-farm/issues/19) | Notifications plumbing: channels, permission request, Android/iOS platform setup | Gate 2 | Done | [#109](https://github.com/isaachumphries/geaux-farm/pull/109) |
| [#21](https://github.com/isaachumphries/geaux-farm/issues/21) | Care reminders: grouped notifications, id scheme, recompute triggers, settings toggle | Gate 2 | Done | [#112](https://github.com/isaachumphries/geaux-farm/pull/112) |
| [#23](https://github.com/isaachumphries/geaux-farm/issues/23) | Grow this sheet (PD-02) and Added screen (PD-03) with reminder pre-prompt | Gate 2 | Backlog | - |
| [#30](https://github.com/isaachumphries/geaux-farm/issues/30) | My Garden (GD-01) and Planting detail (GD-02): stage, progress ring, actions, care log | Gate 2 | Backlog | - |
| [#34](https://github.com/isaachumphries/geaux-farm/issues/34) | Care schedule screen (CR-01) with TaskRow and swipe-to-done | Gate 2 | Done | [#116](https://github.com/isaachumphries/geaux-farm/pull/116) |
| [#36](https://github.com/isaachumphries/geaux-farm/issues/36) | Journal photos on care notes | Gate 3 | Backlog | - |

### [#6](https://github.com/isaachumphries/geaux-farm/issues/6) Add a feature for users to share information of their garden to other users (epic board status: Backlog)

| Issue | Title | Gate | Board | Merged PRs |
|---|---|---|---|---|
| [#20](https://github.com/isaachumphries/geaux-farm/issues/20) | Auth: AuthRepository with email OTP and the sign-in sheet (CM-04) incl. username | Gate 1 | In progress | [#117](https://github.com/isaachumphries/geaux-farm/pull/117), [#131](https://github.com/isaachumphries/geaux-farm/pull/131) |
| [#22](https://github.com/isaachumphries/geaux-farm/issues/22) | Auth ops: custom SMTP, OTP email template, and demo accounts before Gate 2 | Gate 2 | Backlog | - |
| [#24](https://github.com/isaachumphries/geaux-farm/issues/24) | Community feed (CM-01): GuideRepository, Top/Trending/New tabs, filters, search, paging | Gate 2 | Done | [#121](https://github.com/isaachumphries/geaux-farm/pull/121) |
| [#32](https://github.com/isaachumphries/geaux-farm/issues/32) | Guide detail (CM-02) and optimistic star | Gate 2 | Backlog | - |
| [#38](https://github.com/isaachumphries/geaux-farm/issues/38) | Seed guides: seed.sql with the 10 @geauxfarm guides | Gate 2 | In progress | [#119](https://github.com/isaachumphries/geaux-farm/pull/119) |
| [#49](https://github.com/isaachumphries/geaux-farm/issues/49) | Grow this from a guide: guide project (GD-03) and planned plantings | Gate 3 | Backlog | - |
| [#50](https://github.com/isaachumphries/geaux-farm/issues/50) | Guide editor (CM-03a–e): drafts, publish validation, edit own guides | Gate 3 | Backlog | - |
| [#55](https://github.com/isaachumphries/geaux-farm/issues/55) | Guide images: cover and step image upload to the guide-images bucket | Gate 3 | Backlog | - |
| [#57](https://github.com/isaachumphries/geaux-farm/issues/57) | Remix: fork a guide into an editable draft | Gate 3 | Backlog | - |
| [#60](https://github.com/isaachumphries/geaux-farm/issues/60) | Report a guide and the hidden-pending-review state | Gate 3 | Backlog | - |
| [#64](https://github.com/isaachumphries/geaux-farm/issues/64) | My profile (CM-05): my guides, drafts, and starred | Gate 3 | Backlog | - |

### [#13](https://github.com/isaachumphries/geaux-farm/issues/13) Epic: Settings, polish & demo readiness (epic board status: Backlog)

| Issue | Title | Gate | Board | Merged PRs |
|---|---|---|---|---|
| [#3](https://github.com/isaachumphries/geaux-farm/issues/3) | Create video demo | Gate 3 | Backlog | - |
| [#16](https://github.com/isaachumphries/geaux-farm/issues/16) | Settings (ST-01): edit answers, units, notifications, account, about and data attribution | Gate 3 | Backlog | - |
| [#39](https://github.com/isaachumphries/geaux-farm/issues/39) | Empty, error, and offline states across every screen | Gate 3 | Backlog | - |
| [#42](https://github.com/isaachumphries/geaux-farm/issues/42) | Accessibility pass: contrast, touch targets, semantics, 360-wide layouts | Gate 3 | Backlog | - |
| [#45](https://github.com/isaachumphries/geaux-farm/issues/45) | iOS platform setup and device check | Gate 3 | Backlog | - |
| [#51](https://github.com/isaachumphries/geaux-farm/issues/51) | Gate 3: demo script rehearsal on Android and iOS | Gate 3 | Backlog | - |

### [#14](https://github.com/isaachumphries/geaux-farm/issues/14) Epic: Local tab (stretch) (epic board status: Backlog)

| Issue | Title | Gate | Board | Merged PRs |
|---|---|---|---|---|
| [#54](https://github.com/isaachumphries/geaux-farm/issues/54) | Local: migration 0002_local.sql with RLS and pgTAP tests | Gate 3 | Backlog | - |
| [#62](https://github.com/isaachumphries/geaux-farm/issues/62) | Local: farmers markets (USDA portal spike, Overpass fallback) | Gate 3 | Backlog | - |
| [#72](https://github.com/isaachumphries/geaux-farm/issues/72) | Local: board (LC-01–03), extension office card, and 5-tab nav | Gate 3 | Backlog | - |

### Not under an epic

| Issue | Title | Gate | Board | Merged PRs |
|---|---|---|---|---|
| [#1](https://github.com/isaachumphries/geaux-farm/issues/1) | Create Github | - | Done | - |
| [#2](https://github.com/isaachumphries/geaux-farm/issues/2) | Create Figma | - | Done | - |
| [#4](https://github.com/isaachumphries/geaux-farm/issues/4) | Create a successful automated build | - | Done | - |
| [#5](https://github.com/isaachumphries/geaux-farm/issues/5) | Add a feature for users to submit information of their garden | - | Done | - |
| [#75](https://github.com/isaachumphries/geaux-farm/issues/75) | Add AGENTS.md contributor and agent guide | Gate 1 | Done | [#76](https://github.com/isaachumphries/geaux-farm/pull/76) |
| [#124](https://github.com/isaachumphries/geaux-farm/issues/124) | pgTAP: pin the report-to-hide threshold in 0001_init_test.sql | - | Done | [#128](https://github.com/isaachumphries/geaux-farm/pull/128) |
| [#125](https://github.com/isaachumphries/geaux-farm/issues/125) | CI: main fails dart format (17 files) | - | Done | [#127](https://github.com/isaachumphries/geaux-farm/pull/127) |
| [#126](https://github.com/isaachumphries/geaux-farm/issues/126) | main: 22 widget tests fail — appDatabaseProvider opens a real database in tests | - | In progress | [#132](https://github.com/isaachumphries/geaux-farm/pull/132) |
| [#134](https://github.com/isaachumphries/geaux-farm/issues/134) | main does not compile: 'scale' undefined in plant_card.dart after the Gate 1 merge | - | Done | [#127](https://github.com/isaachumphries/geaux-farm/pull/127) |

## What works today (milestone/gate-2 @ 9607392)

Routes in `lib/app/router.dart`:

| Route | Screen | State |
|---|---|---|
| onboarding: welcome, location, climate, space, goals, time, source, summary | `WelcomeScreen`, `LocationScreen`, `ClimateRevealScreen`, `SpaceStepScreen`, `GoalsStepScreen`, `AvailabilityStepScreen`, `HeardAboutUsScreen`, `ProfileSummaryScreen` | real |
| `/home` (tab) | `HomeFirstRunScreen` (HM-01 / HM-01b) | real |
| `/home/recommendations` | RC-01 | placeholder (`TitledScaffold`) |
| `/garden` (tab), `planting/:id`, `project/:id` | GD-01, GD-02, GD-03 | placeholder |
| `/care` (tab) | `CareScreen` (CR-01) | real |
| `/community` (tab) | `CommunityFeedScreen` (CM-01) plus the sign-in sheet (CM-04) | real |
| `/community/guide/:id`, `editor/:id`, `me` | CM-02, CM-03, CM-05 | placeholder |
| `/plants/:plantId` | `PlantDetailScreen` (PD-01) | real |
| `/weather` | `WeatherScreen` (WX-01) with the climate chart | real |
| `/settings` | `SettingsScreen` | present (the full ST-01 scope is [#16](https://github.com/isaachumphries/geaux-farm/issues/16), still in Backlog) |

Data sources found in `lib/`:

- **Open-Meteo:** geocoding (`onboarding/data/open_meteo_geocoding_repository.dart`), forecast (`weather/data/forecast_client.dart`), and the archive (`climate/data/archive_client.dart`).
- **phzmapi.org:** hardiness zone lookup (`climate/data/phzmap_client.dart`).
- **Supabase:** `core/env.dart`, `main.dart`, `community/data/supabase_auth_repository.dart`, and `supabase_guide_repository.dart`. There is one migration, `supabase/migrations/0001_init.sql`.

Catalog and tests:

- **Catalog:** `assets/plants/plants.json` has 40 records. The target is 60. Gate 1 needed at least 30.
- **Dart tests:** 95 `*_test.dart` files under `test/`.
- **pgTAP:** two files in `supabase/tests`, `0001_init_test.sql` and `seed_test.sql`.

Test run on gate-2 at `9607392` (2026-10-20, `flutter test --coverage`): 869 passed, 1 skipped, 0 failed. Hand-written line coverage is 93% (4726/5028 lines, `*.g.dart` excluded). The [#126](https://github.com/isaachumphries/geaux-farm/issues/126) fix is on `main` but not yet on gate-2.

## Gate statements (plan/10-team-and-timeline.md)

**Gate 1 (Day 7): "A fresh install on an Android emulator completes onboarding for a real city, shows the climate reveal, and lands on Home with a correctly sorted first-plant carousel from ≥30 plants."**

**Status: met in code, but not confirmed on an emulator.**

- All onboarding screens, the climate reveal, and the Home first-run screen are routed.
- The happy-path test exists ([#70](https://github.com/isaachumphries/geaux-farm/issues/70), via [#104](https://github.com/isaachumphries/geaux-farm/pull/104)).
- Sorting is implemented ([#63](https://github.com/isaachumphries/geaux-farm/issues/63)).
- The catalog has 40 records, which meets the 30 needed.
- The branch landed on `main` ([#133](https://github.com/isaachumphries/geaux-farm/pull/133)).
- Open caveats: the climate profile build and provider issues [#25](https://github.com/isaachumphries/geaux-farm/issues/25) and [#26](https://github.com/isaachumphries/geaux-farm/issues/26) are open in Backlog, and [#40](https://github.com/isaachumphries/geaux-farm/issues/40) is open even though 40 records exist.

**Gate 2 (Day 14): "Adding a plant schedules a reminder that fires in the user's next free block; marking it watered reschedules; a star from one account shows in the count on another device."**

**Status: partially met.**

- Done: the care domain, scheduling, notifications, and reminders ([#17](https://github.com/isaachumphries/geaux-farm/issues/17), [#18](https://github.com/isaachumphries/geaux-farm/issues/18), [#19](https://github.com/isaachumphries/geaux-farm/issues/19), [#21](https://github.com/isaachumphries/geaux-farm/issues/21)), CR-01 with swipe-to-done ([#34](https://github.com/isaachumphries/geaux-farm/issues/34)), and the community feed ([#24](https://github.com/isaachumphries/geaux-farm/issues/24)).
- Missing for "adding a plant": Grow this / Added ([#23](https://github.com/isaachumphries/geaux-farm/issues/23)) and My Garden / Planting detail ([#30](https://github.com/isaachumphries/geaux-farm/issues/30)) are in Backlog, and the GD routes are placeholders.
- Missing for "a star": Guide detail with the optimistic star ([#32](https://github.com/isaachumphries/geaux-farm/issues/32)) is in Backlog, and the route is a placeholder. The demo accounts ([#22](https://github.com/isaachumphries/geaux-farm/issues/22)) are also in Backlog.
- The branch has not landed on `main`.

**Gate 3: "the demo script passes end-to-end on one Android and one iOS device or simulator."**

**Status: not yet.** All 16 Gate 3 issues are in Backlog, including iOS setup ([#45](https://github.com/isaachumphries/geaux-farm/issues/45)) and the rehearsal ([#51](https://github.com/isaachumphries/geaux-farm/issues/51)).

## Open risks / blockers

- **[#126](https://github.com/isaachumphries/geaux-farm/issues/126)** (bug, open, In progress): 22 widget tests fail because `appDatabaseProvider` opens a real database. The fix ([#132](https://github.com/isaachumphries/geaux-farm/pull/132)) reached `main` through [#127](https://github.com/isaachumphries/geaux-farm/pull/127), but gate-2 has not been synced with `main` (19 commits behind).
- **Gate 2 is blocked on the add-plant path and the star path:** [#23](https://github.com/isaachumphries/geaux-farm/issues/23), [#30](https://github.com/isaachumphries/geaux-farm/issues/30), and [#32](https://github.com/isaachumphries/geaux-farm/issues/32) are all in Backlog with no PRs. [#73](https://github.com/isaachumphries/geaux-farm/issues/73) (Home active) and [#29](https://github.com/isaachumphries/geaux-farm/issues/29) (alerts) are also in Backlog.
- **Still open from Gate 1:** [#20](https://github.com/isaachumphries/geaux-farm/issues/20) and [#46](https://github.com/isaachumphries/geaux-farm/issues/46) have PRs merged but are still In progress. [#25](https://github.com/isaachumphries/geaux-farm/issues/25), [#26](https://github.com/isaachumphries/geaux-farm/issues/26), [#41](https://github.com/isaachumphries/geaux-farm/issues/41), [#43](https://github.com/isaachumphries/geaux-farm/issues/43), and [#59](https://github.com/isaachumphries/geaux-farm/issues/59) are in Backlog. [#71](https://github.com/isaachumphries/geaux-farm/issues/71) (RC-01) is In progress, and its route is still a placeholder.
- **Catalog:** 40 of 60 records ([#52](https://github.com/isaachumphries/geaux-farm/issues/52) is In progress).
- **Cut candidates:** [#28](https://github.com/isaachumphries/geaux-farm/issues/28) (done), [#36](https://github.com/isaachumphries/geaux-farm/issues/36), [#55](https://github.com/isaachumphries/geaux-farm/issues/55), and [#57](https://github.com/isaachumphries/geaux-farm/issues/57).
- **Stretch:** [#54](https://github.com/isaachumphries/geaux-farm/issues/54), [#62](https://github.com/isaachumphries/geaux-farm/issues/62), and [#72](https://github.com/isaachumphries/geaux-farm/issues/72).
- **Unclosed PRs:** [#122](https://github.com/isaachumphries/geaux-farm/pull/122) and [#123](https://github.com/isaachumphries/geaux-farm/pull/123) were closed without merging. [#46](https://github.com/isaachumphries/geaux-farm/issues/46) landed through [#102](https://github.com/isaachumphries/geaux-farm/pull/102) instead.

## Next up

The Ready column has no gate-assigned items, only the three ungated epics:

- [#7](https://github.com/isaachumphries/geaux-farm/issues/7) Catalog & recommendations epic
- [#10](https://github.com/isaachumphries/geaux-farm/issues/10) Data layer epic
- [#12](https://github.com/isaachumphries/geaux-farm/issues/12) App shell & onboarding epic

Based on the gate statements, the next Gate 2 items to pull from Backlog are [#23](https://github.com/isaachumphries/geaux-farm/issues/23), [#30](https://github.com/isaachumphries/geaux-farm/issues/30), [#32](https://github.com/isaachumphries/geaux-farm/issues/32), and [#22](https://github.com/isaachumphries/geaux-farm/issues/22). Nothing for Gate 3 is Ready.

## Test and CI expansion (started 2026-10-20)

Eight Gate 2 issues add spec-conformance tests and CI checks. Each test has to fail when the rule it guards is broken (mutation probes), and every PR targets `milestone/gate-2`, where CI runs it.

| Issue | Scope | PR |
|---|---|---|
| [#135](https://github.com/isaachumphries/geaux-farm/issues/135) | CI: coverage report and 90% gate on hand-written code, Drift codegen freshness check | [#144](https://github.com/isaachumphries/geaux-farm/pull/144) (CI green, in review) |
| [#136](https://github.com/isaachumphries/geaux-farm/issues/136) | Drift tables, converters, streams; schema snapshot and migration guard | [#155](https://github.com/isaachumphries/geaux-farm/pull/155), [#156](https://github.com/isaachumphries/geaux-farm/pull/156), [#157](https://github.com/isaachumphries/geaux-farm/pull/157) (CI green, in review) |
| [#137](https://github.com/isaachumphries/geaux-farm/issues/137) | pgTAP RLS matrix for every table and the guide-images storage policies | [#147](https://github.com/isaachumphries/geaux-farm/pull/147) (CI green, in review) |
| [#138](https://github.com/isaachumphries/geaux-farm/issues/138) | Care domain vs plan/05: watering deficit, rain hint, stage, free-time slotting | [#149](https://github.com/isaachumphries/geaux-farm/pull/149), [#150](https://github.com/isaachumphries/geaux-farm/pull/150), [#151](https://github.com/isaachumphries/geaux-farm/pull/151) (CI green, in review) |
| [#139](https://github.com/isaachumphries/geaux-farm/issues/139) | Climate profile, HTTP failures, 60-minute forecast cache, alerts vs plan/04 and plan/06 | [#146](https://github.com/isaachumphries/geaux-farm/pull/146), [#148](https://github.com/isaachumphries/geaux-farm/pull/148) (CI green, in review) |
| [#140](https://github.com/isaachumphries/geaux-farm/issues/140) | Scoring, in-season, sorting, catalog derived values vs plan/03 and plan/04 | [#160](https://github.com/isaachumphries/geaux-farm/pull/160), [#161](https://github.com/isaachumphries/geaux-farm/pull/161), [#162](https://github.com/isaachumphries/geaux-farm/pull/162) (CI green, in review) |
| [#141](https://github.com/isaachumphries/geaux-farm/issues/141) | Route table vs plan/09, onboarding validation, copy, and persistence vs plan/02 | [#158](https://github.com/isaachumphries/geaux-farm/pull/158), [#159](https://github.com/isaachumphries/geaux-farm/pull/159) (CI green, in review) |
| [#142](https://github.com/isaachumphries/geaux-farm/issues/142) | Community feed ranking and paging, filters, auth state transitions vs plan/07 | [#152](https://github.com/isaachumphries/geaux-farm/pull/152), [#153](https://github.com/isaachumphries/geaux-farm/pull/153), [#154](https://github.com/isaachumphries/geaux-farm/pull/154) (CI green, in review) |

Results: 18 PRs, all open against `milestone/gate-2` with CI green and waiting for the AGENTS.md § 9 review. Together they add 257 passing Dart tests (plus 1 skipped for bug #145), 70 pgTAP assertions, and two CI jobs: a coverage gate at 90% of hand-written lines, and a check that generated code is up to date. The PR bodies list 239 mutation probes. With all 18 branches merged onto gate-2 locally (2026-10-20), there are no conflicts, format and analyze are clean, `flutter test` passes 1126 tests with 2 skipped (up from 869), and hand-written line coverage is 95.07% (up from 93.99%).

Bugs the new tests found:

- [#143](https://github.com/isaachumphries/geaux-farm/issues/143): owners can't delete their own guide images through the Storage API, because the bucket has no SELECT policy. Pinned as a pgTAP `todo`.
- [#145](https://github.com/isaachumphries/geaux-farm/issues/145): when the app starts offline, a failed token refresh escapes `authChanges` as an uncaught error. The test is skipped until the bug is fixed.
