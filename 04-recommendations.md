# Recommendations

**Status:** planning · **Updated:** 2026-10-07 · **Owner area:** B — Horticulture & Recommendations (climate profile: A — Climate & Weather)

How Geaux Farm turns a location into a climate profile and scores, filters, sorts, and explains every catalog plant for the user. This doc owns the climate profile, compatibility scoring, the in-season rule, sorting, filters, card mapping, and the Home season line.

Related docs: [Master plan](00-master-plan) · [Layout plan](01-layout-plan) · [Onboarding](02-onboarding) · [Plant catalog](03-plant-catalog) · [Garden and care](05-garden-and-care) · [Weather](06-weather) · [Architecture](09-architecture)

Code locations:

| Concern | Location |
|---|---|
| Climate build | `lib/features/climate/` |
| Scoring, in-season, sorting | `lib/features/recommendations/domain/` (pure Dart functions) |

Recompute recommendations whenever the profile, the space, the climate profile, or the calendar day changes. Contracts (`ClimateProfile`, `Compatibility`, `UserContext`) are defined in [09](09-architecture#dart-contracts).

## Climate profile

`ClimateService.build(lat, lon, countryCode, postcode)` runs once during onboarding ([OB-02b](02-onboarding)) and again when needed.

**1. Fetch the last 5 complete years** (Y = current year):

```
GET https://archive-api.open-meteo.com/v1/archive?latitude={lat}&longitude={lon}&start_date={Y-5}-01-01&end_date={Y-1}-12-31&daily=temperature_2m_min,temperature_2m_max,precipitation_sum,relative_humidity_2m_mean,cloud_cover_mean,sunshine_duration&timezone=auto&temperature_unit=fahrenheit&precipitation_unit=inch
```

Do not request UV: `uv_index_max` is null in the archive.

**2. Monthly normals** (per month 1–12, skipping nulls):

| Field | Formula |
|---|---|
| `avgLowF` | mean of daily min |
| `avgHighF` | mean of daily max |
| `meanF` | (avgLowF + avgHighF) / 2 |
| `precipIn` | that month's total over 5 years ÷ 5 |
| `rhPct` | mean |
| `cloudPct` | mean |
| `sunshineHours` | mean sunshine_duration ÷ 3600 |

**3. Annual values:**

| Field | Formula |
|---|---|
| `annualExtremeMinF` | mean over the 5 years of each year's lowest daily min |
| `annualPrecipIn` | Σ monthly precipIn |
| `annualRhPct` | mean of daily RH |

**4. Zone:**

```
if countryCode == "US" and postcode is 5 digits:
    zone = GET https://phzmapi.org/{zip}.json → .zone
    zoneSource = usda
otherwise, or on any failure:
    z = annualExtremeMinF + 60
    if z < 0: zone = "1a"
    else:
        number = clamp(floor(z / 10) + 1, 1, 13)
        letter = (z mod 10) < 5 ? "a" : "b"
        zone = "{number}{letter}"
    zoneSource = computed
```

Example: 19.66 → z 79.66 → `8b`.

**5. Frost dates** (only when lat ≥ 0; when lat < 0 both are null and the UI hides the frost line):

- Per year: last spring frost = last date Jan 1–Jul 31 with min ≤ 32°F; first fall frost = first date Aug 1–Dec 31 with min ≤ 32°F.
- If ≥3 of 5 years have the event, use the median day-of-year. Otherwise null ("Frost is rare here" / "Fall frost is rare").

**6. Persist** to Drift `climate_months` (12 rows) + `climate_meta`, with `computed_at` ([schema](09-architecture#drift-schema)).

- Rebuild when the location changes or `computed_at` is older than 365 days.
- Network failure throws `ClimateUnavailableException`. UI behavior is defined in [02](02-onboarding).

## Indoor and greenhouse model

| Setup | Monthly climate | RH | Zone check | Light |
|---|---|---|---|---|
| Indoor | every month `{avgLowF: 65, avgHighF: 75, meanF: 70}` | 40 | skipped | see [Scoring](#scoring) |
| Greenhouse | same as indoor | 40 | skipped | always `full` |

Greenhouse differs from indoor only in light.

## Scoring

```dart
Compatibility scorePlant(Plant p, UserContext ctx, GrowSetup setup, DateTime today);
```

Score = sum of 6 components, each `weight × fit` with fit in 0–1, rounded with Dart `.round()`.

**Climate (35)**

| Case | Fit |
|---|---|
| Outdoor annual/biennial | 1 if any month 1–12 passes the [in-season rule](#in-season-rule); otherwise the max over months of (window months passing ÷ n) |
| Outdoor perennial | 1 if the zone numeric ([03](03-plant-catalog)) is within [zones.min, zones.max]; 0.5 if ≤ 1.0 outside the range; otherwise 0 |
| Indoor/greenhouse | 1 if `growTempF.min ≤ 65 && growTempF.max ≥ 75`, else 0.5 |

Then multiply by 0.8 if (`humidity == low` and RH ≥ 70) or (`humidity == high` and RH < 45). RH = `annualRhPct` outdoors, 40 indoor/greenhouse.

**Light (20)**

- User sun level: outdoor = `space.sun`; indoor = `space.sun` if the space is a windowsill, else `partial`; greenhouse = `full`.
- Levels shade=0, partial=1, full=2. Distance to the nearest level in `p.sun`: 0 → 1, 1 → 0.5, 2 → 0.

**Space (15)**

```
if setup == indoor:                       fit = indoorOk ? min(1, area/sqFtPerPlant) : 0
else if space type in {windowsill, balcony}: fit = containerOk ? min(1, area/sqFtPerPlant) : 0
else:                                     fit = min(1, area/sqFtPerPlant)
```

**Care (15)**

```
everyDays = outdoor ? everyDaysOutdoor : everyDaysIndoor
required  = clamp(ceil(7 / everyDays), 1, 7)
fit       = min(1, careDays / required)
```

**Goals (10)** — S = user goals ∩ {food, design}. If S is empty, fit 1. Else 1 if `p.purposes` overlaps S, otherwise 0.3.

**Experience (5)** — d = difficulty − level (beginner 1, intermediate 2, expert 3). d ≤ 0 → 1, d = 1 → 0.5, d = 2 → 0.2.

**Labels**

| Score | Label | `CompatLevel` / color |
|---|---|---|
| ≥80 | "Great fit" | `great` |
| 60–79 | "Good fit" | `good` |
| 40–59 | "Possible with care" | `possible` |
| <40 | "Tough here" | `indoor` color |

**Outdoor viability:** `outdoorViable` = outdoor climate fit ≥ 0.5.

**Default setup for lists:** windowsill → indoor; every other space → outdoor.

## In-season rule

```dart
bool inSeason(Plant p, List<ClimateMonth> months, int month /* 1–12 */);
```

`months` is indexed 0 = January, so month m is `months[m−1]`.

```
n         = min(12, ceil((starts[0].daysMax + productiveDays) / 30))
plantable = plantTempF.min ≤ months[month−1].meanF ≤ plantTempF.max
window    = for k in 0..n−1:
              months[(month−1+k) % 12].avgLowF  ≥ growTempF.min &&
              months[(month−1+k) % 12].avgHighF ≤ growTempF.max
inSeason  = plantable && the whole window passes
```

- `month` = today's month. The rule uses the climate of the selected setup ([indoor model](#indoor-and-greenhouse-model)).
- The `MonthStrip` shows inSeason for each of the 12 months.

## Sorting

Only `scorable` plants ([03](03-plant-catalog#api-importer-readiness)). Order by:

1. inSeason desc
2. score desc
3. difficulty asc
4. commonName asc

| Surface | Content |
|---|---|
| Home first-run carousel (`HM-01`) | first 10 |
| Home active "In season now" (`HM-02`) | first 10 with inSeason |
| `RC-01` Recommendations | all |

## Filters

One chip active at a time, ANDed with search. Search = case-insensitive substring match on common or scientific name.

| Chip | Rule |
|---|---|
| All | no filter |
| Food | purposes ∋ food |
| Herbs | category herb |
| Flowers | category flower |
| Shrubs | category shrub |
| Indoor | `space.indoorOk` |
| Low maintenance | maintenance level Low ([03](03-plant-catalog)) |

## Card mapping

`PlantCard` contents, top to bottom:

| Element | Source |
|---|---|
| Image | `image.asset` |
| Name (1 line) | `commonName` |
| `CompatBadge` | "{score} · {label}" |
| `schedule` icon + time-to-grow | time-to-grow label ([03](03-plant-catalog)) |
| `water_drop` icon + care time | "Daily ~{dailyMinutes}m · Weekly ~{weeklyMinutes}m" (dailyMinutes 0 → "Daily —") + `MaintenancePill` |
| Season chips | ≤2 `SeasonChip`s |
| `PlantNowRibbon` | "Plant now" if inSeason |
| "Indoor / greenhouse" chip | setup is outdoor and not `outdoorViable` (card state `indoorOnly`) |

## Score breakdown

`ScoreBreakdown` on `PD-01`: 6 bars, each with fit % and a reason.

| Bar | Reason text |
|---|---|
| Climate | annual: "Grows well here: {comma list of in-season month abbreviations}"; perennial: "Hardy in zones {min}–{max}; you're in {zone}"; indoor: "Indoor temperatures suit it". Append " · dislikes humidity" or " · wants more humidity" when the multiplier applied |
| Light | "Needs {sun list}; your spot gets {level}" |
| Space | "Needs ~{sqFt} sq ft; you have {area}", or "Not suited to containers", or "Not an indoor plant" |
| Care time | "Water every ~{everyDays} days; you have {careDays} care days" |
| Your goals | "Matches: {goal}" or "Not one of your goals" |
| Experience | "Difficulty: Easy" / "Moderate" / "Challenging" |

## Season line

Rendered on Home as `"{Season} · {phrase} in {city}"`.

| Months (northern hemisphere) | Season |
|---|---|
| Dec–Feb | Winter |
| Mar–May | Spring |
| Jun–Aug | Summer |
| Sep–Nov | Fall |

Shift by 6 months when lat < 0.

Phrase from the average meanF of the current month and the next 2:

| Average meanF | Phrase |
|---|---|
| <40 | "Indoor growing season" |
| 40–64.9 | "Cool-season planting" |
| ≥65 | "Warm-season planting" |

## Fixture and worked example

**Baton Rouge, LA** (Open-Meteo archive 2021–2025). meanF = (avgLowF + avgHighF) / 2.

| Month | avgLowF | avgHighF | meanF | precipIn | rhPct |
|---|---|---|---|---|---|
| 1 | 42.9 | 60.6 | 51.75 | 5.41 | 75 |
| 2 | 47.5 | 65.9 | 56.70 | 3.96 | 77 |
| 3 | 54.3 | 72.3 | 63.30 | 5.60 | 75 |
| 4 | 60.6 | 77.9 | 69.25 | 5.37 | 74 |
| 5 | 68.7 | 84.8 | 76.75 | 6.37 | 77 |
| 6 | 74.4 | 90.0 | 82.20 | 4.42 | 77 |
| 7 | 76.6 | 90.7 | 83.65 | 5.36 | 80 |
| 8 | 76.6 | 92.1 | 84.35 | 5.21 | 74 |
| 9 | 71.6 | 87.9 | 79.75 | 5.37 | 73 |
| 10 | 62.6 | 81.1 | 71.85 | 2.12 | 69 |
| 11 | 53.7 | 71.0 | 62.35 | 3.48 | 75 |
| 12 | 49.7 | 66.3 | 58.00 | 5.51 | 79 |

Fixture constants:

| Constant | Value |
|---|---|
| annualRhPct | 75 |
| annualExtremeMinF | 19.66 (→ `8b`; phzmapi for 70803 also returns `8b`) |
| Last spring frost | median Feb 20 (2021-02-20, 2022-02-06, 2023-03-20, 2024-01-21, 2025-02-21) |
| First fall frost | null (2 of 5 years) |

**Worked-example user:** balcony, 32 sq ft, sun partial, rain reaches plants, goals {food, hobby}, beginner, availability `[64,0,64,0,0,2,2]` (Mon & Wed 6–8 PM, Sat & Sun 8–10 AM → careDays 4). Date 2026-10-07. Default setup outdoor.

Plants are the 4 full records in [03](03-plant-catalog#full-example-records).

**Expected results:**

|plant|climate|light|space|care|goals|exp|score|label|inSeason|
|---|---|---|---|---|---|---|---|---|---|
|kale|35|20|15|15|10|5|100|Great fit|yes|
|english-lavender|28|10|15|15|3|2.5|74|Good fit|yes|
|sweet-basil|35|20|15|15|10|5|100|Great fit|no (Dec low 49.7 < 50)|
|cherry-tomato|35|10|15|15|10|2.5|88|Great fit|no (Dec low 49.7 < 50)|

**Resulting order:** kale, english-lavender, sweet-basil, cherry-tomato.

**Season line:** "Fall · Cool-season planting in Baton Rouge". The 3-month mean is (71.85 + 62.35 + 58.0)/3 = 64.07.

**Why lavender ranks above basil.** Basil scores a perfect 100 and lavender only 74, yet lavender comes first. The user asked for in-season plants first, so `inSeason` is the primary sort key and score only breaks ties within each group. In October, lavender is plantable and its whole growing window fits Baton Rouge's normals. Basil's window runs into December, whose average low of 49.7°F is below basil's `growTempF.min` of 50, so planting basil now would end in a cold snap before it finishes producing. Basil still shows as a Great fit with a month strip that points the user to spring.

## Tests

`test/recommendations/`, all against the fixture above:

| Test | Expected |
|---|---|
| Computed zone | 19.66 → `8b`; −65 → `1a` |
| Frost dates | last spring frost median Feb 20; fall frost null |
| In-season, October | kale yes, english-lavender yes, sweet-basil no, cherry-tomato no |
| cherry-tomato | in season in March and in August |
| sweet-basil | in season in April |
| Scores and sort | the expected results table and resulting order |
| Synthetic perennial, zones 10a–12b, growTempF 55–95 | outdoor at 8b → climate 0 and `indoorOnly` state; indoor setup → climate 1 |
| Season line | "Fall · Cool-season planting in Baton Rouge" |
