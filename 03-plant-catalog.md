# Plant Catalog

**Status:** planning · **Updated:** 2026-10-20 · **Owner area:** B — Horticulture & Recommendations

Defines the bundled `plants.json` schema, authoring and validation rules, the 60-plant seed list, and the four reference records that double as test fixtures.

Related docs: [Master plan](00-master-plan) · [Recommendations](04-recommendations) · [Garden and care](05-garden-and-care) · [Architecture](09-architecture) · [Team and timeline](10-team-and-timeline)

## Purpose and file location

- File: `geaux_farm/assets/plants/plants.json` — a JSON array, loaded once at startup into memory.
- Images: `assets/plants/images/{id}.webp`, 800×600, ≤80 KB.
- Curated now; the schema is designed so an API importer can be added later ([API importer readiness](#api-importer-readiness)).

## Field reference

| Field | Type | Rule | Used by |
|---|---|---|---|
| `id` | string | kebab-case, unique, never changes | plantings, guides |
| `commonName` | string | | cards, search, sorting |
| `scientificName` | string | | plant detail, search |
| `category` | enum | `vegetable\|herb\|fruit\|flower\|shrub\|houseplant` | filters |
| `purposes` | enum[] | non-empty subset of `food\|design` | goals scoring, filters |
| `lifecycle` | enum | `annual\|biennial\|perennial`; scoring treats biennial like annual | climate scoring |
| `seasonTags` | enum[] | 1–2 of `cool-season\|warm-season\|year-round\|evergreen\|deciduous\|perennial\|winter-interest`, displayed in record order | `SeasonChip` |
| `difficulty` | int | `1\|2\|3` | experience scoring, sorting |
| `sun` | enum[] | non-empty subset of `shade\|partial\|full` | light scoring |
| `zones` | object\|null | `{min:"5a", max:"8b"}`; required when lifecycle is perennial, else `null` | climate scoring |
| `plantTempF` | `{min,max}` | monthly mean temperature suitable for planting or sowing | in-season rule |
| `growTempF` | `{min,max}` | `min` compared to monthly average low; `max` to monthly average high | in-season rule, indoor climate |
| `frostTolerance` | enum | `none\|light\|hard` | frost alerts |
| `humidity` | enum | `low\|any\|high` | climate multiplier |
| `starts` | object[] | non-empty `[{method: seed\|transplant\|cutting, daysMin, daysMax}]`; first entry is the recommended method; days count to first harvest, first bloom, or establishment | time to grow, stage, in-season window |
| `productiveDays` | int | ≥ 0; how long it keeps producing or blooming after maturity; 0 for single-harvest crops | in-season window |
| `maturityKind` | enum | `harvest\|bloom\|establish\|foliage` | time-to-grow label, stage |
| `space` | object | `{sqFtPerPlant>0, containerOk, minContainerGal (required if containerOk, else null), indoorOk}` | space scoring, Indoor filter |
| `water` | object | `{need: low\|medium\|high, everyDaysOutdoor ≥1, everyDaysIndoor ≥1}` | watering model, care scoring |
| `care` | object | `{dailyMinutes, weeklyMinutes, tasks:[{type: fertilize\|prune\|harvest\|other, everyDays, note}]}` | card, maintenance level, care tasks |
| `tips` | string[] | 2–4 strings, each ≤140 characters | plant detail |
| `image` | object | `{asset, credit, license, sourceUrl}` | cards, detail, credit line |
| `source` | string | `"curated"` | importer readiness |

Consumers: [scoring and card mapping](04-recommendations#card-mapping), [watering model](05-garden-and-care#watering-model).

## Enumerations

| Enum | Values |
|---|---|
| category | `vegetable`, `herb`, `fruit`, `flower`, `shrub`, `houseplant` |
| purposes | `food`, `design` |
| lifecycle | `annual`, `biennial`, `perennial` |
| seasonTags | `cool-season`, `warm-season`, `year-round`, `evergreen`, `deciduous`, `perennial`, `winter-interest` |
| difficulty | `1`, `2`, `3` |
| sun | `shade`, `partial`, `full` |
| frostTolerance | `none`, `light`, `hard` |
| humidity | `low`, `any`, `high` |
| starts.method | `seed`, `transplant`, `cutting` |
| maturityKind | `harvest`, `bloom`, `establish`, `foliage` |
| water.need | `low`, `medium`, `high` |
| care.tasks.type | `fertilize`, `prune`, `harvest`, `other` |
| source | `curated` (importer: `perenual`) |

## Validation rules

Enforced by `test/catalog/plants_json_test.dart`:

- ids unique and kebab-case
- every enum value valid
- `min ≤ max` for every range
- `zones` present iff perennial
- `minContainerGal` present iff containerOk
- `starts` non-empty
- image asset file exists, and `image.credit` / `image.license` are not `"TBD"` (the 4 example records below use `"TBD"` placeholders that must be filled before they ship)
- every id from the seed list is present

## Derived values

**Maintenance level** (from `care.weeklyMinutes`):

| Level | Rule |
|---|---|
| Low | `weeklyMinutes ≤ 15` |
| Medium | ≤ 40 |
| High | otherwise |

**Time-to-grow label** by `maturityKind`, using `starts[0]`:

| maturityKind | Label |
|---|---|
| harvest | "Harvest in {min}–{max} days" |
| bloom | "Blooms in {min}–{max} days" |
| establish | "Settles in over ~{ceil(max/30)} months" |
| foliage | "Grows year-round" |

**Zone numeric value:** "8a" = 8.0, "8b" = 8.5. A range "5a"–"8b" covers [5.0, 8.5].

## Seed list

60 ids, grouped by category.

| Category | Count | Ids |
|---|---|---|
| vegetable | 19 | cherry-tomato, bell-pepper, jalapeno, okra, eggplant, cucumber, zucchini, bush-bean, sweet-potato, lettuce, spinach, kale, collard-greens, swiss-chard, radish, snap-pea, carrot, broccoli, microgreens |
| herb | 11 | sweet-basil, mint, rosemary, thyme, oregano, parsley, cilantro, dill, chives, sage, green-onion |
| fruit | 5 | strawberry, rabbiteye-blueberry, meyer-lemon, fig, satsuma |
| flower | 11 | marigold, zinnia, sunflower, nasturtium, petunia, pansy, snapdragon, cosmos, english-lavender, purple-coneflower, black-eyed-susan |
| shrub | 8 | boxwood, azalea, gardenia, bigleaf-hydrangea, camellia, knock-out-rose, dwarf-yaupon-holly, indian-hawthorn |
| houseplant | 6 | pothos, snake-plant, peace-lily, spider-plant, zz-plant, aloe-vera |

## Full example records

These four records are the unit-test fixtures for [04](04-recommendations#fixture-and-worked-example) and [05](05-garden-and-care#tests); values must match exactly. Image credit/license are placeholders until the photo is chosen.

### kale

```json
{
  "id": "kale",
  "commonName": "Kale",
  "scientificName": "Brassica oleracea var. sabellica",
  "category": "vegetable",
  "purposes": ["food"],
  "lifecycle": "biennial",
  "seasonTags": ["cool-season"],
  "difficulty": 1,
  "sun": ["partial", "full"],
  "zones": null,
  "plantTempF": {"min": 40, "max": 80},
  "growTempF": {"min": 20, "max": 85},
  "frostTolerance": "hard",
  "humidity": "any",
  "starts": [
    {"method": "transplant", "daysMin": 50, "daysMax": 65},
    {"method": "seed", "daysMin": 55, "daysMax": 75}
  ],
  "productiveDays": 60,
  "maturityKind": "harvest",
  "space": {"sqFtPerPlant": 2, "containerOk": true, "minContainerGal": 3, "indoorOk": false},
  "water": {"need": "medium", "everyDaysOutdoor": 3, "everyDaysIndoor": 3},
  "care": {
    "dailyMinutes": 2,
    "weeklyMinutes": 10,
    "tasks": [
      {"type": "harvest", "everyDays": 7, "note": "Pick the outer leaves; leave the center growing"},
      {"type": "fertilize", "everyDays": 21, "note": "Side-dress with a balanced fertilizer"}
    ]
  },
  "tips": [
    "Light frost sweetens the leaves, so fall and winter crops taste best.",
    "Check leaf undersides for cabbage worms and pick them off."
  ],
  "image": {"asset": "assets/plants/images/kale.webp", "credit": "TBD", "license": "TBD", "sourceUrl": null},
  "source": "curated"
}
```

### cherry-tomato

```json
{
  "id": "cherry-tomato",
  "commonName": "Cherry Tomato",
  "scientificName": "Solanum lycopersicum var. cerasiforme",
  "category": "vegetable",
  "purposes": ["food"],
  "lifecycle": "annual",
  "seasonTags": ["warm-season"],
  "difficulty": 2,
  "sun": ["full"],
  "zones": null,
  "plantTempF": {"min": 60, "max": 85},
  "growTempF": {"min": 50, "max": 95},
  "frostTolerance": "none",
  "humidity": "any",
  "starts": [
    {"method": "transplant", "daysMin": 55, "daysMax": 70},
    {"method": "seed", "daysMin": 85, "daysMax": 100}
  ],
  "productiveDays": 45,
  "maturityKind": "harvest",
  "space": {"sqFtPerPlant": 4, "containerOk": true, "minContainerGal": 5, "indoorOk": false},
  "water": {"need": "medium", "everyDaysOutdoor": 2, "everyDaysIndoor": 2},
  "care": {
    "dailyMinutes": 3,
    "weeklyMinutes": 30,
    "tasks": [
      {"type": "prune", "everyDays": 7, "note": "Tie to the stake and pinch suckers below the first flower cluster"},
      {"type": "fertilize", "everyDays": 14, "note": "Tomato fertilizer once fruit sets"}
    ]
  },
  "tips": [
    "Water at the soil, not the leaves, to slow leaf disease.",
    "Pick fruit as soon as it colors so heavy rain doesn't split it."
  ],
  "image": {"asset": "assets/plants/images/cherry-tomato.webp", "credit": "TBD", "license": "TBD", "sourceUrl": null},
  "source": "curated"
}
```

### sweet-basil

```json
{
  "id": "sweet-basil",
  "commonName": "Sweet Basil",
  "scientificName": "Ocimum basilicum",
  "category": "herb",
  "purposes": ["food"],
  "lifecycle": "annual",
  "seasonTags": ["warm-season"],
  "difficulty": 1,
  "sun": ["partial", "full"],
  "zones": null,
  "plantTempF": {"min": 65, "max": 90},
  "growTempF": {"min": 50, "max": 100},
  "frostTolerance": "none",
  "humidity": "any",
  "starts": [
    {"method": "transplant", "daysMin": 30, "daysMax": 40},
    {"method": "seed", "daysMin": 50, "daysMax": 70}
  ],
  "productiveDays": 60,
  "maturityKind": "harvest",
  "space": {"sqFtPerPlant": 1, "containerOk": true, "minContainerGal": 1, "indoorOk": true},
  "water": {"need": "medium", "everyDaysOutdoor": 2, "everyDaysIndoor": 3},
  "care": {
    "dailyMinutes": 2,
    "weeklyMinutes": 10,
    "tasks": [
      {"type": "harvest", "everyDays": 7, "note": "Pinch tops just above a leaf pair to keep it bushy"},
      {"type": "fertilize", "everyDays": 28, "note": "Light liquid feed"}
    ]
  },
  "tips": [
    "Pinch off flower buds to keep the leaves coming.",
    "Bring pots indoors before nights turn cold."
  ],
  "image": {"asset": "assets/plants/images/sweet-basil.webp", "credit": "TBD", "license": "TBD", "sourceUrl": null},
  "source": "curated"
}
```

### english-lavender

```json
{
  "id": "english-lavender",
  "commonName": "English Lavender",
  "scientificName": "Lavandula angustifolia",
  "category": "flower",
  "purposes": ["design"],
  "lifecycle": "perennial",
  "seasonTags": ["perennial", "evergreen"],
  "difficulty": 2,
  "sun": ["full"],
  "zones": {"min": "5a", "max": "8b"},
  "plantTempF": {"min": 50, "max": 75},
  "growTempF": {"min": 10, "max": 90},
  "frostTolerance": "hard",
  "humidity": "low",
  "starts": [
    {"method": "transplant", "daysMin": 60, "daysMax": 90}
  ],
  "productiveDays": 45,
  "maturityKind": "bloom",
  "space": {"sqFtPerPlant": 3, "containerOk": true, "minContainerGal": 3, "indoorOk": false},
  "water": {"need": "low", "everyDaysOutdoor": 7, "everyDaysIndoor": 10},
  "care": {
    "dailyMinutes": 0,
    "weeklyMinutes": 5,
    "tasks": [
      {"type": "prune", "everyDays": 90, "note": "Trim spent flower stalks; never cut into bare wood"}
    ]
  },
  "tips": [
    "Use a gravelly, fast-draining mix — humid Gulf summers cause root rot.",
    "Let the soil dry out between waterings."
  ],
  "image": {"asset": "assets/plants/images/english-lavender.webp", "credit": "TBD", "license": "TBD", "sourceUrl": null},
  "source": "curated"
}
```

## Authoring workflow

Every record is researched and written by hand and bundled in `plants.json`. The app never fetches plant data at runtime, because no plant API carries the scoring fields ([Plant data APIs](#plant-data-apis)).

Where each field comes from:

| Field(s) | Source |
|---|---|
| `zones`, `sun`, `lifecycle`, mature size → `space.sqFtPerPlant` | Missouri Botanical Garden Plant Finder |
| `plantTempF`, `seasonTags` (Gulf South planting windows) | LSU AgCenter vegetable planting guide |
| `starts` (`daysMin`/`daysMax` per method) | Seed-company product pages (days to maturity) |
| `growTempF`, `frostTolerance`, `humidity`, `water`, `space.containerOk`/`minContainerGal`/`indoorOk` | NC State Extension Gardener Plant Toolbox (tolerances, culture), cross-checked with MoBot |
| `difficulty`, `care` (minutes and tasks), `productiveDays`, `tips` | Team judgment from the sources above; reviewed by the area B SME |
| `image` | Wikimedia Commons photo with `credit` and `license` filled in, or a team-made illustration (`credit: "Geaux Farm"`) |

Steps for each record:

1. Copy the closest reference record (`kale`, `cherry-tomato`, `sweet-basil`, `english-lavender`) and replace the values from the sources above. Don't author derived values ([Derived values](#derived-values)).
2. Add `assets/plants/images/{id}.webp` (800×600, ≤80 KB).
3. Cite the sources for each record in the PR description.
4. Run `test/catalog/plants_json_test.dart` ([Validation rules](#validation-rules)). Every curated record must derive `scorable: true`.
5. Land records in batches of about 10 per PR.

Schedule: freeze the schema on Day 2 ([Day-2 contract freeze](10-team-and-timeline#day-2-contract-freeze)). Author 30 records by Day 6 and all 60 by Day 12.

## Plant data APIs

Evaluated on 2026-10-20 as a possible replacement for hand authoring. None of them covers the scoring fields, so the catalog stays curated. A team member may look up these APIs by hand to cross-check a record, but the app and the tests never call them, and API keys stay out of the repo.

| `plants.json` field | Perenual | Trefle | Verdantly | Permapeople |
|---|---|---|---|---|
| `sun` | `sunlight` | `light` 0–10 | `sunlightRequirement` | "Light requirement" |
| `zones` | `hardiness` min/max, whole zones only (no a/b) | minimum temperature only | `minGrowingZone`/`maxGrowingZone` | "USDA Hardiness zone" text |
| `plantTempF` | — | — | soil temp + weeks from frost (soil, not air) | sow months |
| `growTempF` | — | min/max °F | `preferredTemperature` text | — |
| `humidity` | — | `atmospheric_humidity` 0–10 | — | — |
| `starts` days | — | single `days_to_harvest` | `daysToHarvestMin/Max` (growing guides) | — |
| `water.everyDays*` | `watering_general_benchmark` (e.g. "5-7 days") | 0–10 scale | text | text |
| `space` | height only; `indoor` flag | spread, row spacing | spacing, mature width | "Spacing" |
| `care` minutes, `tips`, `productiveDays` | — (`maintenance` Low/Medium/High) | — | tips text, harvest dates | — |
| Image with license | yes | yes | URL only | yes |
| Free tier | 100 requests/day, species ids 1–3000 only | free with token | 25 requests/month | free, non-commercial only |
| Data license | per-image CC licenses | CC BY 4.0 | not stated | CC BY-SA 4.0 (share-alike would apply to `plants.json`) |

- Verdantly's growing guides fit vegetables and herbs best: they give zone-specific days to harvest and frost-relative timing. Its docs list only 40 plant types, with no shrubs, houseplants, or most of our flowers.
- Perenual is the most useful cross-check for shrubs, perennials, and houseplants (zones, sun, watering interval, indoor).
- OpenFarm shut down in April 2025.

## API importer readiness

- Imported records use `source: "perenual"` and ids `perenual-{id}`.
- Scoring-required fields: `sun`, `plantTempF`, `growTempF`, `starts`, `water`, `space`, and `zones` for perennials. A record missing any of them gets `scorable: false`. It appears in search and plant detail with a "Not enough data to score" badge but is never in recommendations.
- `scorable` is computed at load, not authored.
- Perenual has nothing that maps to `plantTempF`, `growTempF`, `starts`, or `space.sqFtPerPlant` ([Plant data APIs](#plant-data-apis)), so every Perenual import would be `scorable: false` and never recommended. Before an importer is built, it needs a rule for filling those fields. That rule changes this schema, so it is a contract change that needs area B SME review.
