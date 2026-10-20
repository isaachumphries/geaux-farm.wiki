# Architecture

**Status:** planning · **Updated:** 2026-10-07 · **Owner area:** C — Backend & Community (Supabase parts) / D — App Shell, UX & Design System (app shell)

Technical blueprint for the Geaux Farm Flutter app: stack, packages, code layout, routing, on-device schema, frozen Dart contracts, offline behavior, and testing.

Related docs: [Master plan](00-master-plan) · [Layout plan](01-layout-plan) · [Onboarding](02-onboarding) · [Plant catalog](03-plant-catalog) · [Recommendations](04-recommendations) · [Garden and care](05-garden-and-care) · [Weather](06-weather) · [Community](07-community) · [Local tab](08-local-tab) · [Team and timeline](10-team-and-timeline)

## Stack

- Flutter stable, targeting Android + iOS. The team's sleep-helper project targeted Flutter 3.47 / Dart 3.13.
- Material 3 with custom tokens from [01](01-layout-plan).
- Create the app inside the existing repo dir (it currently contains only `README.md`):

```sh
flutter create --org com.geauxfarm --platforms android,ios geaux_farm
```

## Packages

Add with `flutter pub add`, taking the latest stable version at setup time.

| Group | Packages |
|---|---|
| State, routing, DB | `flutter_riverpod`, `go_router`, `drift`, `drift_flutter` |
| Backend | `supabase_flutter` (2.18.0 at planning time) |
| Network, notifications, time | `http`, `flutter_local_notifications`, `timezone`, `flutter_timezone` |
| Device and UI | `geolocator`, `geocoding`, `image_picker`, `fl_chart`, `intl`, `url_launcher`, `uuid` |
| Dev | `drift_dev`, `build_runner`, `flutter_lints` |

Fonts (Fraunces, Inter) are bundled as asset TTFs in `assets/fonts/`, not fetched at runtime, so they work offline.

## Folder layout

```text
geaux_farm/
├── lib/
│   ├── main.dart
│   ├── app/
│   │   ├── app.dart
│   │   ├── router.dart
│   │   └── theme.dart
│   ├── core/
│   │   ├── db/
│   │   ├── env.dart
│   │   ├── http.dart
│   │   └── units.dart
│   └── features/
│       ├── onboarding/      {data, domain, presentation}
│       ├── climate/         {data, domain, presentation}
│       ├── catalog/         {data, domain, presentation}
│       ├── recommendations/ {data, domain, presentation}
│       ├── garden/          {data, domain, presentation}
│       ├── care/            {data, domain, presentation}
│       ├── weather/         {data, domain, presentation}
│       ├── community/       {data, domain, presentation}
│       ├── local/           {data, domain, presentation}
│       └── settings/        {data, domain, presentation}
├── assets/
│   ├── plants/
│   │   ├── plants.json
│   │   └── images/
│   └── fonts/
├── supabase/
│   ├── migrations/
│   ├── seed.sql
│   └── tests/
├── test/                    (mirrors features)
├── env.example.json         (committed)
└── env.json                 (gitignored)
```

Climate build code lives in `features/climate/`. Scoring and in-season logic live in `features/recommendations/domain/`.

## State management

Riverpod without codegen, using `Notifier` / `AsyncNotifier`.

| Provider | Kind | Notes |
|---|---|---|
| `catalogProvider` | `FutureProvider<List<Plant>>` | Loads `plants.json` once |
| `userProfileProvider` | `StreamProvider` from Drift | |
| `primarySpaceProvider` | `StreamProvider` from Drift | |
| `climateProvider` | `AsyncNotifier` | Exposes `rebuild()` |
| `recommendationsProvider` | Derived | `List<ScoredPlant>` |
| `weatherProvider` | `AsyncNotifier` | Exposes `refresh()` |
| `plantingsProvider` | `StreamProvider` | |
| `careScheduleProvider` | Derived | Tasks for the next 7 days |
| `authStateProvider` | `StreamProvider` | Signed-in user (or null) from `AuthRepository`, which wraps Supabase auth changes |
| `communityFeedProvider` | `AsyncNotifier` family | Keyed by sort + filters, paged |

Domain functions are pure, take explicit `today` / `now` parameters, and never read the clock.

## Routes

go_router, with `StatefulShellRoute.indexedStack` for the tabs.

| Path | Notes |
|---|---|
| `/onboarding/{welcome,location,climate,space,goals,time,source,summary}` | Onboarding steps ([02](02-onboarding)) |
| `/home` | Home tab |
| `/home/recommendations` | RC-01 |
| `/plants/:plantId` | PD-01 |
| `/weather` | WX-01 |
| `/settings` | ST-01 |
| `/settings/edit/:step` | Single-step edit mode |
| `/garden` | GD-01 |
| `/garden/planting/:id` | GD-02 |
| `/garden/project/:id` | GD-03 |
| `/care` | CR-01; query `date` |
| `/community` | CM-01 |
| `/community/guide/:id` | CM-02 |
| `/community/editor/:id` | CM-03; `new` for a new guide |
| `/community/me` | CM-05 |
| `/local` | LC-01 (stretch) |
| `/local/post/:id` | LC-02 (stretch) |
| `/local/new` | LC-03 (stretch) |

- Redirect: while `onboarding_completed_at` is null, any non-`/onboarding` location → `/onboarding/welcome`.
- Sign-in is a bottom sheet, not a route.

## Drift schema

schemaVersion 1. Any schema change bumps `schemaVersion` with a migration step. Garden data is device-local in MVP; there is no cross-device sync. `?` marks nullable columns.

### `user_profile`

| Column | Type | Notes |
|---|---|---|
| id | int | Always 1 |
| city | text | |
| admin1 | text | |
| country_code | text | |
| postcode? | text | |
| lat | real | Rounded to 2 decimals ([02](02-onboarding)) |
| lon | real | Rounded to 2 decimals |
| timezone | text | |
| goals | text | JSON list |
| goal_other_text? | text | |
| experience | text | |
| heard_from? | text | |
| heard_other_text? | text | |
| availability | text | JSON list of 7 ints |
| units | text | `'imperial'` \| `'metric'` |
| notifications_enabled | bool | Default true |
| notification_permission_asked | bool | Default false |
| first_plant_prompt_dismissed | bool | Default false |
| onboarding_completed_at? | datetime | |

### `spaces`

| Column | Type | Notes |
|---|---|---|
| id | text | uuid |
| type | text | `SpaceType` |
| area_sq_ft | int | |
| sun | text | `SunLevel` |
| sun_unsure | bool | |
| rain_exposed | bool | |
| in_container_default | bool | |
| is_primary | bool | |

### `climate_months`

| Column | Type | Notes |
|---|---|---|
| month | int | 1–12, pk |
| avg_low_f | real | |
| avg_high_f | real | |
| precip_in | real | |
| rh_pct | real | |
| cloud_pct | real | |
| sunshine_hours | real | |

### `climate_meta`

| Column | Type | Notes |
|---|---|---|
| id | int | Always 1 |
| annual_extreme_min_f | real | |
| annual_precip_in | real | |
| annual_rh_pct | real | |
| zone | text | |
| zone_source | text | `ZoneSource` |
| last_spring_frost_doy? | int | |
| first_fall_frost_doy? | int | |
| lat | real | |
| lon | real | |
| computed_at | datetime | |

### `weather_days`

| Column | Type | Notes |
|---|---|---|
| date | text | pk |
| weather_code | int | |
| tmax_f | real | |
| tmin_f | real | |
| precip_in | real | |
| precip_prob? | int | |
| uv_max? | real | |
| sunshine_s | real | |
| daylight_s | real | |
| et0_in | real | |
| sunrise | text | |
| sunset | text | |
| fetched_at | datetime | |

### `weather_current`

| Column | Type | Notes |
|---|---|---|
| id | int | Always 1 |
| json | text | Raw `current` block |
| fetched_at | datetime | |

### `plantings`

| Column | Type | Notes |
|---|---|---|
| id | text | |
| plant_id | text | Catalog id |
| space_id | text | |
| nickname | text | |
| setup | text | `GrowSetup` |
| in_container | bool | |
| start_method | text | |
| planted_on? | date | |
| status | text | `PlantingStatus` |
| project_id? | text | |
| created_at | datetime | |

### `care_events`

| Column | Type | Notes |
|---|---|---|
| id | text | |
| planting_id | text | Cascade delete |
| type | text | `water\|skip_water\|fertilize\|prune\|harvest\|note` |
| at | datetime | |
| note? | text | |
| photo_path? | text | |

### `guide_projects`

| Column | Type | Notes |
|---|---|---|
| id | text | |
| guide_id | text | |
| title | text | |
| cover_url? | text | |
| materials_json | text | |
| steps_json | text | |
| created_at | datetime | |

## Dart contracts

Frozen Day 2 ([10](10-team-and-timeline#day-2-contract-freeze)).

```dart
enum SpaceType { windowsill, balcony, smallYard, largeYard, communityPlot }
enum SunLevel { shade, partial, full }
enum Goal { food, design, hobby, other }
enum Experience { beginner, intermediate, expert }
enum HeardFrom { friendFamily, instagram, tiktok, appStore, lsuCampus, farmersMarket, other }
enum GrowSetup { outdoor, indoor, greenhouse }
enum CompatLevel { great, good, possible, indoor }
enum ZoneSource { usda, computed }
enum PlantingStatus { planned, active, harvested, removed }
enum CareEventType { water, skipWater, fertilize, prune, harvest, note }

class Availability {
  final List<int> days;
  int get careDays;
  int get hoursPerWeek;
  bool isFree(int weekday1to7, int block0to7);
}

class ClimateMonth {
  final int month;
  final double avgLowF, avgHighF, precipIn, rhPct, cloudPct, sunshineHours;
  double get meanF;
}

class ClimateProfile {
  final List<ClimateMonth> months /* index 0 = January */;
  final double annualExtremeMinF, annualPrecipIn, annualRhPct;
  final String zone;
  final ZoneSource zoneSource;
  final int? lastSpringFrostDoy, firstFallFrostDoy;
  final DateTime computedAt;
}

class UserContext {
  final UserProfile profile;
  final Space space;
  final ClimateProfile climate;
}

class Compatibility {
  final int score;
  final CompatLevel level;
  final Map<String, double> fits /* keys: climate, light, space, care, goals, experience */;
  final bool inSeason;
  final bool outdoorViable;
  final List<bool> monthStrip /* 12 */;
}

Compatibility scorePlant(Plant p, UserContext ctx, GrowSetup setup, DateTime today);
bool inSeason(Plant p, List<ClimateMonth> months, int month /* 1–12 */);
DateTime slotFor(DateTime due, Availability a, DateTime now);
DateTime waterDue(Planting pl, Plant p, Space s, List<CareEvent> events,
    Map<DateTime, WeatherDay> days, DateTime today);
```

Behavior: `scorePlant` / `inSeason` in [04](04-recommendations#scoring); `waterDue` in [05](05-garden-and-care#watering-model); `slotFor` in [05](05-garden-and-care#scheduling-into-free-time). Enum meanings in [02](02-onboarding#stored-values).

## Supabase

- `Supabase.initialize(url, anonKey)` with values from `--dart-define-from-file=env.json` (keys `SUPABASE_URL`, `SUPABASE_ANON_KEY`).
- The anon key is public by design; RLS is the protection. The service-role key never ships in the app.
- Schema is defined only in [07](07-community#supabase-schema) and [08](08-local-tab#schema).
- All schema changes go through `supabase/migrations/` and are applied with the Supabase CLI.
- Portability rule: only `lib/main.dart` (for `Supabase.initialize`), `lib/core/env.dart`, and `lib/features/{community,local}/data/` may import `supabase_flutter`. Presentation and domain code depend on repository interfaces (`GuideRepository`, `AuthRepository`, `LocalBoardRepository`) and plain Dart models, never on Supabase types. Swapping the backend later (PocketBase, AWS Amplify) then means rewriting those repositories and migrating the data; screens don't change.

## Offline behavior

| Feature | Offline? | Behavior |
|---|---|---|
| Location search | Needs network | Error state |
| Climate build | Needs network | "Continue anyway" |
| Recommendations | Works | Uses cached climate |
| Garden / care / reminders | Fully offline | — |
| Weather | Cached | Staleness banner |
| Community read | Needs network | Error + Retry; no offline cache |
| Star / post / remix / report | Needs network | Snackbar |

## Errors

- Repositories throw typed `NetworkException`, `ClimateUnavailableException`, `AuthRequiredException`.
- Presentation maps them to error states or snackbars.
- HTTP timeout 15 s, no automatic retries.

## Platform setup

Follow each plugin's README; known items:

- Android `ACCESS_COARSE_LOCATION` only (use `LocationAccuracy.low`; coarse is enough for climate).
- Android `POST_NOTIFICATIONS`, `RECEIVE_BOOT_COMPLETED`.
- Android core library desugaring for `flutter_local_notifications`.
- iOS `NSLocationWhenInUseUsageDescription`: "Geaux Farm uses your location to look up your local climate."
- iOS `NSPhotoLibraryUsageDescription` and `NSCameraUsageDescription` for guide images.

## Testing

- `flutter test` runs the unit tests listed in [03](03-plant-catalog)–[07](07-community).
- Widget test `test/onboarding/onboarding_flow_test.dart` drives the happy path with provider overrides that fake geocoding and the climate build, using the Baton Rouge fixture ([04](04-recommendations#fixture-and-worked-example)).
- pgTAP via `supabase test db`.
- Manual device script in [10](10-team-and-timeline#demo-script).

## Git workflow

- `main` is protected.
- Branches: `<area>/<short-name>`.
- Every PR needs 1 review, ideally by the SME of the touched area ([10](10-team-and-timeline#sme-areas)).
- `flutter analyze` and `flutter test` must be clean before merge.
- The plants.json validation test must pass.
