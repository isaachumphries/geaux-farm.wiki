# Weather

**Status:** planning · **Updated:** 2026-10-07 · **Owner area:** A — Climate & Weather

How Geaux Farm fetches, caches, and displays local weather from Open-Meteo, and how it turns the forecast into garden alerts. Code lives in `lib/features/weather/`.

Related docs: [Master plan](00-master-plan) · [Layout plan](01-layout-plan) · [Onboarding](02-onboarding) · [Recommendations](04-recommendations) · [Garden and care](05-garden-and-care) · [Architecture](09-architecture) · [Team and timeline](10-team-and-timeline)

## Requests

Forecast (verified live on 2026-10-07):

```
GET https://api.open-meteo.com/v1/forecast?latitude={lat}&longitude={lon}&current=temperature_2m,relative_humidity_2m,cloud_cover,precipitation,weather_code,uv_index,is_day&daily=weather_code,temperature_2m_max,temperature_2m_min,precipitation_sum,precipitation_probability_max,uv_index_max,sunshine_duration,daylight_duration,et0_fao_evapotranspiration,sunrise,sunset&timezone=auto&past_days=7&forecast_days=7&temperature_unit=fahrenheit&precipitation_unit=inch
```

- `past_days=7&forecast_days=7` returns 14 daily rows. Past rows feed the watering deficit ([05](05-garden-and-care#watering-model)).
- Geocoding is owned by [02](02-onboarding); the archive request is owned by [04](04-recommendations#climate-profile).
- HTTP timeout 15 s.

## Caching and refresh

- Daily rows are upserted into Drift `weather_days`, keyed by date ([09](09-architecture#drift-schema)). `current` is stored as JSON in `weather_current`. Rows older than 30 days are pruned.

|Trigger|Condition|
|---|---|
|App start / resume|Last fetch is > 60 min old|
|Pull-to-refresh|Home and WX-01|

- Each refresh triggers the care recompute ([05](05-garden-and-care#notifications)).

|Situation|UI|
|---|---|
|Fetch fails, cached data exists|Show cached data with "Updated {relative time} ago"|
|Same, and cached data > 3 h old|Also show `AlertBanner offline` "Showing saved weather"|
|Fetch fails, no cache|"Weather unavailable — check your connection" + Retry; watering uses the fallback rate|

## Weather UI

**`WeatherMini` (Home):** condition icon, current temp, "H {max} / L {min}", today's rain chance, today's UV max. Tapping opens WX-01.

**`WX-01 Weather`**, top to bottom:

1. Current block: temp, condition, humidity %, cloud cover %, UV now.
2. Garden alerts ([below](#garden-alerts)).
3. 7-day strip: icon, high/low, rain chance.
4. Sunrise / sunset / daylight hours.
5. "Your climate":
   - `fl_chart` monthly chart: avg high and low lines, precip bars (data from [04](04-recommendations#climate-profile)).
   - Zone with source: "USDA" or "Estimated from 5 years of local data".
   - Frost line.
   - Humidity label (rule in [02](02-onboarding)).
6. Attribution footer.

Frame details: [01](01-layout-plan).

## Condition icons

|WMO code|Label|Material Symbols Rounded|
|---|---|---|
|0|Clear|`clear_day` (night: `clear_night`, when `is_day = 0`)|
|1–2|Partly cloudy|`partly_cloudy_day`|
|3|Overcast|`cloud`|
|45, 48|Fog|`foggy`|
|51–57|Drizzle|`rainy_light`|
|61–67, 80–82|Rain|`rainy`|
|71–77, 85–86|Snow|`weather_snowy`|
|95–99|Thunderstorm|`thunderstorm`|

Confirm each name exists in Material Symbols Rounded. If one doesn't, use the closest existing weather icon.

## Garden alerts

Evaluated over today..today+2, only when the user has active outdoor plantings. Alerts show at the top of HM-02 and WX-01.

|Alert|Condition|Banner copy|
|---|---|---|
|Frost|Day min ≤ the planting's threshold: `frostTolerance` none ≤34°F, light ≤28°F, hard ≤20°F|"Frost {weekday}: cover or bring in {names}"|
|Heat|Max ≥ 95°F|"Heat {weekday}: water early and shade young plants"|
|Heavy rain|Precip ≥ 1.0 in|"Heavy rain {weekday}: check drainage — your watering schedule already accounts for it"|
|High UV|Today's `uv_index_max` ≥ 8 and any outdoor planting is "Sprouting"|"High UV today: shade new seedlings at midday"|

Frost also schedules a local notification at 18:00 the evening before the frost day, on channel `weather_alerts` "Weather alerts", max 3 pending (pending-count budget in [05](05-garden-and-care#notifications)).

## Attribution and terms

- WX-01 footer: "Weather data by Open-Meteo.com (CC BY 4.0)" linking `https://open-meteo.com/`.
- Repeated in Settings → About, along with "Hardiness zones: phzmapi.org / USDA".
- Open-Meteo's free API is for non-commercial use. Confirm current limits at open-meteo.com/en/terms before any public release.

## Units

Internal values are °F and inches. Metric display is a Settings toggle.

|Quantity|Conversion|Display rounding|
|---|---|---|
|Temperature|°C = (°F − 32) × 5/9|Integer|
|Rain|mm = in × 25.4|1 decimal|

## Tests

`test/weather/`:

- WMO mapping boundaries.
- Frost thresholds per tolerance (34/28/20, inclusive).
- Heat, rain, and UV boundaries.
- The 60-minute staleness rule.
- Unit conversions.
