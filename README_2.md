# android-sun-and-moon-app

An astronomy, weather and geophysics app for **Android only** (no iOS support).

**APK downloads** (all builds arm64-v8a): [Google Drive folder](https://drive.google.com/drive/folders/1ugfMK5OrZvX2FVgObIyZA65FLIzv0U8C)

## Contents
- [Current focus](#current-focus)
- [Release history](#release-history)
- [Development log, Dec 2026](#development-log-dec-2026)
- [Implementation plans](#implementation-plans)
- [Feature ideas (backlog)](#feature-ideas-backlog)
- [Early development, Nov–Dec 2025](#early-development-novdec-2025)

**Status line legend:** each entry starts with its checks: analyzer result · tests · debug APK build · phone testing · commit state.

---

## Current focus
**Dec 2026:** reviewing the integration of real-world, up-to-date light-pollution data into the map (see the [Sky Darkness plan](#sky-darkness-refurbishment-viirs-2025-data-own-skyglow-model-light-domes-tonight-planner)).

## Release history

| Version | Date | Notes |
|---|---|---|
| 1.0.0 | 2 Dec 2026 | Light quality, golden/blue hour (`V010000.apk`) |
| 1.1.0 | 3 Dec 2026 | Light-pollution map, map orientation lock (`V010100.apk`) |
| 1.2.0 | 5 Dec 2026 | Dependency upgrades, zoom sliders (`V010200.apk`) |
| 1.2.1 | 5 Dec 2026 | Unused `de440.eph` removed from the build |
| 2.0.0 | 6 Dec 2026 | DE442s ephemeris, all solar-system planets |
| 2.1.1 | 6 Dec 2026 | Not uploaded (redundant); next upload is 2.2.0 |
| 2.2.0 | 7 Dec 2026 | Released 17:00 (no bug fixes) |
| 2.0.1 | 8 Dec 2026 | Bug-fix release scheduled (as written in the 8 Dec log) |
| 2.3.1 | 8 Dec 2026 | Identified bug-fix list |
| 3.0.0 | 8 Dec 2026 | Path map along a great-circle route (requested) |
| 4.1.0 | 11 Dec 2026 | Review fixes |

---

# Development log, Dec 2026
Newest first; entries within a day are also newest first.

## 14 Dec 2026

### Layout: tab bar, compact header, Weather sections, collapsible cards
*No logic, data or network changes · `flutter analyze` clean · 485 tests pass (3 new) · debug APK builds · uncommitted*

**1. Tab bar**
- The six dots are now tappable labels: Weather · Sun · Moon · Planets · Geo · Telemetry. Swiping still works.
- Shorter titles: SUN, MOON, PLANETS & NIGHT SKY, GEOPHYSICS.
- Telemetry is now the last tab.
- In flight mode, the flight card also appears at the top of Weather.

**2. Compact header**
- On every tab the five position and air cards collapse to one line: lat, lon · altitude (left), pressure · temperature (right), source tags below.
- Tap to expand; a chevron folds it back. The choice is saved.
- Long-press opens the position card (Plus Code, copy), which used to open on a tap of lat/lon.
- The motion bar, saved-city banner and all warnings always show.

**3. Weather tab in four sections:** sticky chips jump to Now · Rain · Air & body · Accuracy.
- **Now & forecast:** now, next 48 h, 7-day, refresh.
- **Rain:** rain map, precipitation outlook, 24 h chart, 24 h stats, lightning, snow.
- **Air & body:** UV, air quality, air moisture, heat stress, evaporation.
- **Forecast accuracy:** station check, pressure trend, forecast check, method note.
- One fixed card order whether or not rain data has arrived; rain cards appear in place once it loads.

**4. Collapsible cards:** these start folded to a one-line summary and open on a tap of the title: spectral events table, air mass, refraction, 24 h stats, space weather, cosmic radiation.
- They start open when relevant: refraction during ducting, space weather when any storm level is above 0, cosmic radiation while flying.
- Open/closed state is remembered until the app closes.

**Phone checks** (these need the native physics library, so they can't run on the PC): each tab opens on a tap; the header folds/unfolds and a long-press opens the position card; each chip jumps to its section, including far-down ones; folded cards open; in flight mode the flight card is at the top of Weather.

**Note:** the main dashboard state file is 263 lines (it was 258; the limit is 250). The header setting could move out to get it back under.

### Airport bias correction, skill-weighted blend, WeatherNext 3, PARDIG rain check
*Analyzer clean · 482 tests pass (18 new) · debug APK builds · not run on phone · uncommitted*

**1. Airport bias correction**
- Finds the nearest airport within 100 km and compares its last 24 h of reports with the forecast for that spot. Recent hours count more.
- Applies the error to temperature, dew point, humidity and wind. The correction weakens with distance and height difference, and fades over ~12 h.
- Wind is corrected only within 25 km and when model wind averages ≥ 5 km/h (in near-calm air the ratio hit its cap).
- Every screen gets the corrected values, including the sun/moon physics that uses air temperature. Raw model values are kept.
- Never applied to a saved city. Switch: "Correct with the nearest airport" (on by default).
- New **STATION CHECK** card (Weather tab): the airport, the forecast error, model vs corrected temperature, and the switch.

**2. Skill-weighted blend**
- ECMWF, GFS, ICON and WeatherNext 3 are scored on 48 h temperature error at the airport; better models get more weight.
- The 7-day model details add "blend high° / low°" once there are enough airport reports.

**3. WeatherNext 3**
- Fourth model in the 7-day comparison.
- The 48 h strip shows its 10–90 % temperature range under each hour (centred on the app's own temperature), plus a one-line summary of the widest range and heaviest likely rain.

**4. Rain map vs PARDIG (observed rain)**
- Downloads the newest complete PARDIG frame (~1.2 MB) and compares it with the model's rain for the same time: how far the rain is out of place and how much too wet or dry.
- Forecast frames, arrival time and hourly chances are shifted and scaled to match. Frames are ~4 h old, so about half the correction remains by "now", and it keeps fading.
- Card line, e.g. "Checked against observed rain at 10:30: model 35 km too far SW, 20 % too wet; it had 74 % of the observed rain".
- New map switches: "Observed HH:MM (PARDIG)" and "Model as is".
- The rain map now asks for 6 past hours instead of 1; Open-Meteo call count is unchanged.

**How it was checked**
- **PARDIG:** the decoder handled a real frame; tests recovered a known 1.5-cell shift and ×0.5 intensity.
- **Airport and models (live, Zurich LSZH):** forecast 0.3 °C too cold; ranking ICON 0.6 °C, WeatherNext 3 0.7, GFS 0.8, ECMWF 1.0 °C.
- **Network failures:** aviationweather.gov returned one 502, then worked on retry. Such a failure counts as a failed check and retries after 15 min.

**Data use**
- **Station check:** 3–4 small requests every 3 h, only while the Weather tab is open.
- **WeatherNext 3:** one extra small request per 7-day update.
- **PARDIG:** at most ~1.2 MB every 3 h, Wi-Fi only. On mobile data, a "Use mobile data" button allows a single download.
- New permission `ACCESS_NETWORK_STATE` (to tell Wi-Fi from mobile data). The app has its own small native PARDIG decoder that includes the official zstd library (BSD-licensed).

**Phone checks:** STATION CHECK card and corrected temperature; range numbers fit under each hour; PARDIG line on the rain-map card on Wi-Fi; "Observed (PARDIG)" map switch. The PARDIG decoder has only run on the PC.

### Rain-map motion fixes, five forecast bugs, three upgrades
*Analyzer clean · 464 tests pass (12 new) · debug APK builds · not tried on phone · uncommitted*

**Was rain pushed the wrong way?** Partly, but not by a sign error: wind direction, motion matching, animation step and image orientation are all consistent. Causes:
- **Motion search tied to the wind:** rain motion was searched only within ±40 km/h of the ~3 km wind. Rain moving otherwise (a retreating front, rain held by hills, showers steered by low-level wind) got the wind's motion. Measured: the rain overall moved roughly the right way but in lurches, while the fading copies of each hour and the ragged edges slid the wrong way (likely what was noticed).
- **Ragged edges** drifted with the whole map's average motion. Around a low, where one side moves against that average, edges crawled backwards over the rain.

**Fixed**
- **Motion search:** now up to ±150 km/h in any direction; the wind only breaks ties.
  - Each hour is also matched back onto the previous one; where the two directions disagree, the neighbours' motion is used.
  - Compares rain shape, not strength, so a shower growing in place isn't read as spreading.
  - Test: rain moving west against a westerly wind is followed correctly, a steady 5 km per 10 min with no jump at the hour.
- **Ragged edges:** move with the rain under them and carry smoothly from one hour into the next.
- **Uneven hourly motion** (found in testing): the 50 km grid cut off weak rain before smoothing, so rain at a steady 30 km/h stepped 28, 38, 17 km per hour. The cut-off now happens after smoothing; steps are even.
- **Snow 10× too small, app-wide:** Open-Meteo's 7 cm of snow = 10 mm of water, but the code read 1 mm. The map now draws snow colours, and the Weather tab's snow type, hourly icons and stats count snow correctly. Shared constant: `lib/core/weather/snow_ratio.dart`.
- **Overcast shown as rain:** thick cloud with no precipitation drew as rain and gave "Rain over you now". Rain now needs ≥ 0.1 mm/h.
- **Smaller:** east–west distances account for latitude; a missing wind value takes the neighbours' wind instead of calm.

**Upgrades (using already-fetched data).** Between model hours the map fills in a model forecast and can't predict past its last hour (7 h ahead), so the gains were in joining hours (fixes above) plus:
- **Chance of rain per hour:** six chips, from the share of rain within 30 km through each hour.
- **Compare with the last fetch:** the previous download is kept in `rain_map_prev.json`; the card shows how well the two agree on where it rains within 150 km.
  - When Open-Meteo serves the same run for hours, the card says so instead of a fake 100 %.
  - When the runs differ, the older one also counts in the hourly chance at ⅓ weight.
- **Building / weakening:** a card line about rain within 100 km over the next 3 h, with a 10 %-per-hour threshold. Doesn't change the animation.

Heavier nowcasting (stochastic radar extrapolation, machine-learning nowcasts) needs radar data and trained models, so it adds nothing here.

**Changed from the plan after testing:** weaker pull towards the wind (the planned value slowed estimated motion by ~18 %); building/weakening measured as a share of the rain (an absolute measure hid clear growth).

**Speed** (PC, synthetic field with rain everywhere): map frames ~2.1 s (was ~1.5 s); card summary 0.4 s, ~1 s with a previous fetch. Both run in the background.

**Phone checks:** rain moves smoothly without hourly jump-backs and edges move with it; grey overcast with no rain shows as cloud only; chance chips, building/weakening and comparison lines appear once a second fetch exists (≥ 30 min after the first).

**Files**
- New: `lib/features/rain_map/logic/` `flow_search`, `noise_phase`, `rain_chance`, `run_compare`, `growth_decay`; `rain_map/presentation/rain_chance_strip.dart`; tests `test/features/rain_map/rain_motion_test.dart`.
- Changed: the other rain-map files, the three Weather/forecast snow files, and the snow tests (their data assumed the old wrong ratio).

## 13 Dec 2026

### Moon colour on the LUNAR ASTROMETRY tab
*Analyzer clean · 452 tests pass · debug APK builds (new colour function in the native library) · not tried on phone · uncommitted*

The Moon drawing now takes the colour the Moon has from the shown position, with a switch to turn it off.

**How the colour is computed.** No Moon-colour method existed, so one was added to the existing sunlight model behind the golden-hour colour (`photography.cpp`):
- **Light source:** sunlight, slightly reddened because the lunar surface reflects more red than blue (colour index B−V 0.92 for the Moon vs 0.65 for the Sun).
- **Atmosphere:** the light passes through local air along the Moon's line of sight, using the golden-hour air data: pressure, temperature, haze and ozone.
- **Position:** uses the Moon's altitude for the shown position, so saved cities and set coordinates work.
- **Total lunar eclipse:** light is also filtered through Earth's atmosphere at the limb → copper red. Partial eclipses keep the normal colour (the bright part dominates).

**Results** (C++ compiled on the PC, clear air). More haze makes it warmer.

| Moon | Colour | Colour temperature |
|---|---|---|
| 60° up | warm white (255, 216, 174) | 4,190 K (moonlight is usually quoted near 4,100 K) |
| 15° up | cream | 3,520 K |
| 5° up | orange | 2,550 K |
| 0.5° up | deep red-orange | 1,320 K |
| Total eclipse, 40° up | copper red (255, 119, 0) | — |

**On the tab**
- Applied to the lit surface of the Moon drawing and the fallback phase icon; calendar icons stay grey.
- Switch row "Moon colour as seen from here" with a colour dot and detail line, e.g. "#FFD8AE · 4189 K · 60.0° up". It notes when the Moon is below the horizon (drawn in its horizon colour) or in total eclipse.
- On by default; remembered after a restart.

**Limits**
- **Daytime Moon:** blue sky in front makes it look paler than modelled; the model gives the colour of the moonlight itself.
- **Eclipse darkness** depends on clouds along Earth's limb, so only colour is modelled, not darkness.
- **Grazing height:** totality uses light grazing Earth at 8 km, a typical chosen value (higher → orange, lower → deeper red), not a measured one.

**Phone checks:** warmer as the Moon gets lower; the switch toggles and survives a restart; picking a saved city changes the colour.

**Files**
- C++: `android/app/src/main/cpp/photography.cpp` (new `moon_colour`).
- Native bridge (`lib/core/physics/`): `physics_ffi_types`, `physics_engine`, `physics_engine_bindings`, `physics_engine_moon`.
- New Moon files (`lib/features/moon/`): `models/moon_colour.dart` (the colour and when to recompute), `state/moon_colour_runtime.dart`, `data/moon_display_store.dart` (saved switch), `logic/moon_colour_logic.dart`, `presentation/moon_colour_row.dart`.
- Drawing (optional colour): `presentation/moon_disc/moon_disc_painter.dart`, `presentation/moon_glyph_painter.dart`, and widgets `moon_disc/moon_disc_view.dart`, `moon_phase_glyph.dart`.
- Wiring: `moon_page.dart`, `dashboard/state/dashboard_state.dart` (one new field replacing a leftover comment), `dashboard/presentation/dashboard_screen.dart`, `moon/moon.dart`.
- Test: `test/features/moon/moon_colour_test.dart`.

### Full code analysis, bug fixes, dead code and lint cleanup
*`flutter analyze` 0 issues (was 106) · 448 tests pass (2 new) · debug APK builds · not tried on phone · uncommitted*

**Analysis findings**
- **C++:** no bugs. All 16 functions Dart calls match their C++ definitions argument by argument; every result buffer is big enough. Five C++ functions are never called from Dart (`eph_state`, `eph_apparent_vector`, `eph_icrs_to_date`, `eph_close`, test hook `photography_sky_probe`); ~30 lines total, kept.
- **Dart:** no unused files; all controllers, timers and subscriptions disposed; no `print` writes the location to the log.

**Display bugs fixed**
- **Rain-map controls:** the time / play / Rain / Cloud row was ~1 dp too wide on a 360 dp phone and with larger fonts. The time text now shrinks with "…".
- **48 h strip:** fixed height overflowed at font scale ≥ ~1.3×; the height now grows with font size.
- **Flight-lock label:** said "locked on above 275 km/h"; the real rule is above 450 km/h, or above 275 km/h when higher than 2,500 m. Card and button tooltip updated; card text wraps.

**Logic bugs fixed**
- **Forecast check:** if the airport request failed after a move, it could use an airport near the old position, hundreds of km away. Airports > 150 km away are now ignored (new test).
- **Airport request near ±180° longitude:** the search box could cross ±180° (bad request); now clamped.
- **Rain map near ±180°:** a position just across the date line from the map centre fell off the grid; fixed (new test).
- **Aurora card:** a damaged saved space-weather copy or an unexpected feed format could stop updates until restart; now an ordinary failed fetch, retried later.

**Unused code deleted (12 items):** `_moonRefraction` and the line that set it; `kFlightLockMs`; `checkMono`; `styleJson()` and `styleUrl` plus the import only they used; `isAnyBusy`; `asCached()`; `hasRadiance`; `farMcd` and `ringEdgesKm`; `ovalEdge`; `inEuAqi` and `inUsAqi`; `layeredAvailable`; `computedAt`.
Kept 4 tiny unused items because they document data: `Pchip.xMin`/`xMax`, `isAboveHorizon`, `superiorFold`, `kO3FirstNm`.

**Lint cleanup (no behaviour change)**
- `withOpacity` → `withValues(alpha:)` (21 places); `Switch.activeColor` → `activeThumbColor` (3); `print` → `debugPrint` (17).
- Missing braces and `const` added where asked; 3 unneeded `!` removed; a few single-line fixes.
- The two moon files keep short formula names (`T`, `D`, `M`, `JDE`…) to match the astronomy book; they now carry a comment and an ignore line for that rule.

Files with Windows line endings kept them. All files stay ≤ ~250 lines.

**Phone checks:** rain-map panel and 48 h strip at the largest system font (no yellow-and-black overflow stripes); the flight card's "locked on" text.

### Change inventory (branch `feature-first-refactor`, all uncommitted)

**Latest round: the six additions**
- New files:
  - `lib/features/rain_map/` (whole new feature): `data/rain_map_service.dart`; `models/rain_map_grid.dart`; `logic/` `field_grid`, `rain_score`, `motion_field`, `advection`, `edge_noise`, `rain_palette`, `rain_map_frames`, `rain_arrival`, `rain_map_policy`, `rain_map_logic` (part); `state/` `rain_map_runtime`, `rain_map_player`; `presentation/` `rain_map_layer`, `rain_map_controls`, `rain_map_card`, `rain_map_section` (part); `rain_map.dart` (barrel).
  - `lib/features/forecast/`: `data/` `json_file_store`, `model_spread_service`, `climate_normal_service`; `models/` `daily_forecast_day` (split from `daily_forecast`), `model_spread`, `climate_normal_data`; `logic/` `model_confidence`, `climate_normal`, `hourly_outlook`, `snow_outlook`; `presentation/` `forecast_day_row`, `hourly_strip_card`, `snow_card`, `hourly_snow_section` (part).
  - `lib/features/pressure_trend/`: `data/metar_service.dart`; `models/` `metar_report`, `forecast_check_result`; `logic/` `forecast_check`, `forecast_check_sources`, `forecast_check_logic` (part); `presentation/forecast_check_card.dart`.
  - Tests: `test/features/forecast/hourly_snow_test.dart`, `confidence_normal_test.dart`; `test/features/pressure_trend/forecast_check_test.dart`; `test/features/rain_map/rain_map_test.dart`.
- Changed files:
  - `weather/data/wx_variables.dart`: hourly request asks for 1 past day + 3 days (was 0 + 2).
  - `trip_pack/data/trip_pack_service.dart`: trip packs keep no past day (`pastDays: 0`).
  - `forecast/data/forecast_service.dart`: adds `past_days=1` and hourly freezing level.
  - `forecast/models/daily_forecast.dart`: adds yesterday and the freezing-level series; save format v2 (still reads v1).
  - `forecast/presentation/forecast_card.dart`: confidence chips, yesterday/normal line, rows moved into `ForecastDayRow`.
  - `forecast/presentation/forecast_section.dart`: passes model and normal data to the card.
  - `forecast/logic/forecast_logic.dart`: fetches models with the forecast, adds the climate-normal check, calls the forecast-check and rain-map ticks.
  - `forecast/forecast.dart`, `pressure_trend/pressure_trend.dart`: barrels export the new files.
  - `weather/state/weather_runtime.dart`: fields for models and climate normal.
  - `pressure_trend/state/pressure_trend_runtime.dart`: fields for airport reports and the check result.
  - `street_map/presentation/street_map_page.dart`, `widgets/street_map_view.dart`: optional `initialZoom`, `title`, `extraLayers`, `extraPanel`.
  - `dashboard/presentation/dashboard_screen.dart`: new imports (isolate, hourly_mean_curve, rain_map) and 4 new parts.
  - `dashboard/state/dashboard_state.dart`: the `_rmRt` field.
  - `weather/presentation/weather_page.dart`: new cards and their order.
  - Tests `test/features/weather/weather_test.dart`, `test/features/trip_pack/trip_pack_test.dart`: updated for the new day counts.

**Previous round: gold highlights, spectral chips, 7-day forecast, extra weather values**
- New: `lib/core/ui/everyday_style.dart`; `forecast/` `forecast_service`, `daily_forecast`, `forecast_policy`, `wmo_weather`, `today_sun`, `forecast_logic`, `forecast_card`, `forecast_section`, barrel; `weather/logic/air_comfort.dart`, `weather/logic/night_outlook.dart`; `weather/presentation/widgets/wx_now_card.dart`, `weather/presentation/wx_now_section.dart`; tests `test/features/forecast/forecast_test.dart`, `test/features/weather/night_outlook_test.dart`.
- Changed: `core/ui/info_line.dart` (`labelColor`, `captionColor`); `dashboard_cards.dart` (`highlight` option); `shared_header.dart` (gold temperature and pressure); `uv_meter_card.dart` / `uv_meter_content.dart` (gold UV number); `air_quality_card.dart` (gold labels); `precip_outlook_card.dart` (gold values); `air_moisture_card.dart` (gold values, new Comfort row); `sun_controls_section.dart` (chip row moved, not deleted); `spectral_events_table.dart` (chips on the table); `telemetry_panel.dart` ("Paused…" status); `telemetry_controller_test.dart` (paused start, one new test); wiring in `weather_page.dart`, `weather_runtime.dart`, `dashboard_lifecycle_logic.dart`, `dashboard_screen.dart`, `weather.dart`.

**Earlier rounds this session**
- **Telemetry tab:** `lib/features/telemetry/` plus native `TelemetryChannel.kt`, `TelemetryGnss.kt`, `TelemetrySensors.kt`, `TelemetrySystem.kt`, `MainActivity.kt`.
- **Speed never rejected (Kalman filter loosened, raw GPS always on), motion bar:**
  - `flight/` `ground_motion`, `motion_bar_text` (new), `flight_track_logic`, `flight_info`, `flight_banner`, `flight_card`, `flight.dart`;
  - `location/` `fix_gate`, `fix_quality_logic`, `position_stream_logic`, `dead_reckoning_logic`, `coast_predictor`, `vertical_speed` (new), `location_runtime`, `radio_map_store`, `location.dart`;
  - `RadioScanner.kt`.
- **Other files changed:** `aq_source_logic`, `sea_source_logic`, `upper_source_logic`, `site_switch_logic`, `route_daylight`, `sky_route_daylight`; `trip_pack_assembly`, `trip_pack_store`; `atmosphere_logic`, `sky_source_logic`, `storm_source_logic`, `uv_source_logic`, `wx_hourly_data`; `pressure_tendency`, `pressure_trend_logic`; `dashboard_scaffold`, `dashboard_constants`, `sun_page`; `pubspec.yaml`; tests in `test/features/flight/` and `test/features/telemetry/`, plus `fix_quality_test`, `pressure_trend_test`, `route_daylight_test`, `wx_keep_test`.

**Deleted**
- The duplicate debug APK in `build/app/outputs/apk/debug/` after `cmp` confirmed it identical (each build).
- A temporary probe test, created and removed straight away.
- No app logic was deleted.

## 12 Dec 2026

### Six Weather-tab features
*Analyzer: only the 106 old notes · 446 tests pass · debug APK builds · not seen on phone (map look and live airport fallback untested on a device) · uncommitted*

**New Weather-tab order:** Now → Next 48 hours → 7-day forecast → Rain & cloud map → existing cards. Mountains & snow sits under the precipitation card; Forecast check under the pressure-trend card.

1. **Next 48 hours:** a sideways strip with temperature, rain chance and amount, snow, wind and a weather icon per hour. Reuses data already downloaded, now requested 3 days ahead plus the past day at no extra cost. No wind arrow: hourly data has speed only, no direction. Icons with a small dot were derived from cloud and rain where the model gave no weather code.
2. **Rain & cloud map:** your methods, with three changes:
   - The rain score uses total precipitation instead of rain + showers, so snow bands show. Cloud is its own grey layer, so thin high cloud never looks like rain.
   - Motion starts from the ~3 km wind (700 hPa, the steering level), then is corrected by optical flow matching each model hour against the next.
   - Padding: the model gives a new picture every hour, so each pixel only traces back 1 h → ~150 km padding instead of 600+ km. Sharp within ~350 km, fading out to 500 km.
   - The Weather-tab card gives the nearest rain, its motion and arrival time. **Open map** animates it over the street map for the next 6 h, with time slider, play, Rain/Cloud switches and colour legend. The 37 frames build in ~1.6 s on the PC in debug mode, in the background.
   - **Cost:** 317 grid points per refresh, at most hourly and only on the Weather tab → up to ~317 Open-Meteo calls per hour of use (free limit 10,000/day). Refresh button at most every 30 min.
3. **Forecast confidence:** each 7-day row gets a High / Med / Low chip from ECMWF, GFS and ICON agreement. Tap a day for each model's high and rain.
4. **Forecast check:** compares the actual 3 h pressure change with the forecast change (changes, not absolutes, because phone barometers are often 1–3 hPa off). Source: your barometer → nearest airport report within 150 km → the estimate.
   - **Your hypsometric question:** the formula is accurate. Tests match the standard-atmosphere table within 0.5 hPa at 500, 1,000 and 2,000 m; GPS height error adds ~±1–2 hPa. But a pressure computed from the forecast can never disagree with the forecast, so without a barometer the airport is the real check; the formula-only fallback gives "estimated local pressure" with no verdict. Airport reports come from aviationweather.gov; the app sends only a box around your position.
5. **Yesterday and normal:** the Today line reads e.g. "High 9° · 3° warmer than yesterday · 5° above normal for 13 Dec"; later days get a small ± against normal. The normal is the 1991–2020 average for the place, fetched as 30 small requests about weekly or after a 50 km move.
6. **Mountains & snow:** freezing level now and its 24 h range, snow line, how far above/below them you are, new snow and snow depth. Warns "Snow possible at your height" when it applies.

**Changes from the plan**
- The hourly strip and snow card live in `forecast` rather than `weather`, because the weather feature never imports other features.
- Map edge noise is 0.6 instead of 0.35 (0.35 shifts edges by at most ~0.09 on the rain score, too little to see).

APK: `build\app\outputs\flutter-apk\app-debug.apk` (identical second copy deleted).

### Telemetry check, two edits, 7-day forecast, extra values
*Analyzer: same 106 old notes · 414 tests pass · debug APK builds · uncommitted*

**Telemetry paused on start:** works. Nothing reads sensors until Resume, so opening the app causes no lag spike. Fixed one wrong label: before the first Pause it said "Live · 5 Hz" while nothing ran; now "Paused · tap Resume to start the live feed". Telemetry tests updated for the paused start, plus a new test that nothing listens until Resume.

**Edits**
1. **Colour chips** now sit at the top of the spectral dispersion table, above the colour list, working as before. With no colour selected: "Tap a colour above to compute its sunrise and sunset."
2. **Golden yellow** applies only to: header temperature and pressure; the UV number; precipitation headline, NOW, CHANCE, Starts and Stops; temperature, feels like, humidity and dew point; the new values below. Air-quality numbers and the UV risk word keep their colours; their labels are gold (your choice).

**Additions**
- **7-day forecast (Weather tab):** per day: weather in words, low/high, rain chance and amount, wind and gusts with direction, max UV.
  - Auto-updates after a 50 km move or when 6 h old.
  - Update button once per 30 min; shows "Again in N min" while locked.
  - A failed update retries after 5 min at the earliest.
  - The last forecast is kept offline and shown within 50 km of where it was fetched.
  - No auto-update in flight mode (at cruise the 50 km rule would fetch every few minutes); the button still works.
- **Now card (top of Weather):** wind with Beaufort name, cloud cover in words, visibility; cloud base above ground and above sea level; tonight's low and when, plus frost and fog risk until 09:00.
- **Comfort:** a new air-moisture row on how humid it feels, from dry to oppressive, based on dew point.
- **Today row:** sunrise and sunset from the app's terrain-aware times, day length and its change since yesterday. Polar day/night labelled.

**Tests:** `test/features/forecast/forecast_test.dart`, `test/features/weather/night_outlook_test.dart` cover the 50 km / 6 h / 30 min rules, forecast parsing, weather words, frost and fog, cloud base and comfort levels.

**Limitation:** "tonight" ends at 09:00 on the phone's clock; for a saved city in another time zone that cut-off can be a few hours off.

APK: `build\app\outputs\flutter-apk\app-debug.apk` (identical copy in `build\app\outputs\apk\debug` deleted).

### Telemetry: working Pause and update-rate option
*Analyzer: usual 106 issues · 395 tests pass · debug APK builds · not tried on phone · uncommitted*

**Why Pause didn't work:** it only stopped the panel asking for redraws. Data kept arriving, and the dashboard redraws at least once a second (clock tick, every GPS fix), showing the latest numbers.

**Pause now**
- Stops the feed itself; sensor, GPS and Wi-Fi listeners switch off.
- Freezes the app's own lines under the location section too.
- Shows "Paused: feed stopped, values from HH:mm:ss"; Copy all copies the frozen values.
- Stays paused across tab swipes; only Resume restarts it. The dashboard now owns the telemetry controller so the setting survives page rebuilds.

**Update rate (0.2, 0.5, 1, 2 or 5 Hz)**
- Chips under the Pause / Copy all row. The phone measures at that rate, not just redraws: each sensor samples at that interval and one batch is sent per interval.
- Changing it restarts the feed; while paused it applies on Resume.
- Saved across restarts; default 5 Hz.

**Limits**
- **Sensor rate:** Android treats it as a hint, so a sensor may report faster; only the latest value per interval is sent.
- **GNSS satellite data:** ~1 Hz at any setting (set by the receiver hardware). Below 1 Hz, the phone's GPS fix request is slowed to match.
- **Wi-Fi and cell towers:** scanned at most every 5 s (Android throttles Wi-Fi scans).

**Phone checks**
1. Pause: numbers stop, including timestamps and app lines; Resume: they move again.
2. At 0.2 Hz, values change every 5 s and per-sensor Hz figures drop towards 0.2.
3. The chosen rate is still selected after a restart.

### Telemetry tab and always-on motion bar
*Analyzer: 106-issue baseline · 376 tests pass (29 new) · debug APK builds · not tried on phone · uncommitted*

**Motion bar (top of every tab, flight mode on or off)**
- **Ground:** grey bar with activity (STILL / ON FOOT / VEHICLE), km/h, track with compass direction, metres above sea level. Standing still: "0 km/h · track --".
- **Flight mode:** the green bar as before, now with km/h and knots, feet and metres, and "locked on".
- **Not live:** an estimated position adds its source (e.g. COASTING) so it isn't mistaken for live data.
- **Saved city shown:** starts with "PHONE" and shows the phone's own movement and altitude, not the city's.
- **Climb rate:** shown only when clearly climbing or descending (m/s on ground, ft/min in flight). GPS heights jump by metres per fix, so it averages the last 10 s and stays hidden unless the change clearly exceeds that noise (otherwise it would flicker while standing still).

**Telemetry tab (between Weather and Sun at the time)**
- **Flight card:** at the top in flight mode; moved unchanged from the Sun tab.
- **Sensors:** every phone sensor with raw Android values, accuracy, timestamp and measured rate. Each has a grey plain-value note (g-force, tilt, compass heading, °/s, field strength, height from pressure, light level, dew point), and a folded "Spec" section with Android's details.
- **No health sensors:** heart rate, heartbeat, off-body detection and similar vendor sensors are filtered out on the Android side and again in the app; never listened to or listed as missing.
- **Not on this phone:** standard sensors the phone lacks, each with what that costs you.
- **GNSS:** per satellite (signal strength, elevation, azimuth, used in fix, frequency band), receiver clock and raw measurements.
- **Raw location fixes:** one per source (GPS chip and "passive" fixes other apps requested), plus the app's own check of its last fix and detected motion.
- **Battery and power, clocks, device, Wi-Fi and cell towers:** radio data shown on the phone only, never sent.
- **Notes for what the phone can't report:** e.g. no raw GNSS measurements, no battery current, Wi-Fi scanning off, no SIM.
- **Copy all** puts every value on the clipboard as text; **Pause** freezes the numbers.
- **Battery cost:** listens to sensors and GPS only while the tab is on screen and the app is in front.

**Files:** `lib/features/telemetry/`, 4 Kotlin `Telemetry*.kt` files in the Android app, `lib/features/flight/logic/motion_bar_text.dart`, `lib/features/location/logic/vertical_speed.dart`.

**Phone checks:** values update on the Telemetry tab; battery use returns to normal after swiping away; flight card above raw data in flight mode; no climb rate while standing still.

## 11 Dec 2026

### v4.1.0: review fixes
*Analyzer unchanged at 106 old issues · 347 tests pass (8 new, written for these bugs) · debug APK builds · not tried on phone · uncommitted*

Everything from the review was fixed except the backup item (S4), which you declined.

**Blockers fixed**
- **False "seek shelter" pressure warnings:** a quick height change the satellites missed (a lift, indoor stairs, a drive uphill with the app closed, climbing in a plane before flight mode) read as a storm.
  - A sudden jump is now treated as a height change and removed: > 2 hPa within 15 min, or a rate > 6 hPa/h. Real weather is never that fast; a test confirms a genuine 4 hPa fall in 3 h still shows "storm risk".
  - After reopening the app, the first pressure reading waits up to 2 min for a fresh satellite fix.
- **Offline weather stuck on old data:** with the app open, rain, storm, sky, UV, air-quality and upper-air cards kept any forecast within 100 km even after it expired, and never switched to a nearer trip-pack point. A trip-pack point is now kept only within its own radius, and expired data is replaced by saved copies. Exception: sea data past its end still feeds the tide prediction, so it's kept.

**Should-fix items**
- **S1, coasting from an old state:** after pausing, or returning from a saved city, the app could "drive on" from a pre-pause speed. Vehicle tracking now resets in both cases.
- **S2, coasting into a garage:** road coasting now needs > 29 km/h, so a car slowing into an underground car park or a stopping train no longer drifts on. Aircraft unaffected.
- **S3, night departures:** leaving at 02:00 showed "10 h after dusk, leave by yesterday". Now: "It is already dark at B when you leave: you arrive in the dark at any speed (light there again Fri 06:12)".
- **S5, freeze while saving a trip pack:** reading, merging and writing forecast data now runs in the background. Helpers moved to `lib/features/trip_pack/data/trip_pack_assembly.dart`.

**Smaller fixes**
- Starting step tracking twice could leave compass and step sensors running (battery drain); earlier runs are now stopped first.
- A trip-pack read in progress while a new pack was saved could hide the new pack until restart; fixed.
- The hotspot filter drops only phones' default hotspot names, so places like "Galaxy Hotel" or "Pixel Cafe" can still be learned.
- The Wi-Fi/cell map is saved in the background when the app pauses.
- Route daylight no longer breaks on an empty stop list; stops past D get letters too.
- The live "standing still: averaged" line is no longer warning-amber.
- The flight-lock message still saying "275 km/h" now matches the new rule.

**Not changed (S4):** Android's default backup still copies saved fixes, pins and the Wi-Fi/cell map to your Google Drive backup, so the app's text saying the Wi-Fi/cell map stays on the phone is not quite true.

**Phone checks**
1. Ride a lift 10+ floors: the pressure card stays "steady".
2. Pause, drive somewhere, reopen indoors: no "COASTING" line.
3. Set a 02:00 departure: the "already dark" message appears.
4. Offline with a trip pack, set the pin 60 km further along the route: rain and storm show the nearer point.

### Offline-traveller additions
*Analyzer unchanged at 106 (all old) · 325 tests pass · debug APK built (`build/app/outputs/flutter-apk/app-debug.apk`) · not tried on phone; trip-pack download never run against the real Open-Meteo servers · uncommitted*

**1. Trip pack** (sky screen route card)
- **Saves** forecasts along routes A–D: up to 60 points, ≥ 25 km apart, every stop included. Weather, rain, storms, heat and wind for 7 days; UV for 5 days; sea data at up to 30 coast points (31 days back, 7 ahead).
- **Download:** a checkbox adds terrain tiles with a size estimate. Pause/resume supported; a new pack replaces the old one in one step.
- **Offline use:** when no saved forecast is near you or it no longer covers the current hour, the rain, storm, heat, UV and tide cards switch to the nearest trip point automatically. Weather code doesn't depend on the trip pack; the link is made at app start in `lib/main.dart`.
- **Air physics:** trip data is accepted at any age if you're within the point's radius and it covers the current hour.
- **Labels** say where and when, e.g. "trip forecast (downloaded 2 d ago), point 9 km away" instead of "saved copy".

**2. Barometer storm warning** (Weather page, above the lightning card)
- Reading every 5 min while open, plus one at pause and resume; the last 36 h are kept on the phone.
- The 3 h trend is corrected for height changes and the twice-daily pressure cycle. Classes from "steady" to "falling very fast, seek shelter". Also a 24 h change, a chart, and a Zambretti forecast at latitudes above 30°.
- Height comes only from real satellite fixes: dead reckoning derives height from this same barometer, which would cancel the weather trend.

**3. Daylight vs distance** (route card)
- Light at each stop on arrival, plus the km where the sun sets and where civil dusk falls.
- Arriving after dusk triggers a warning with the average speed needed or the time to leave by.
- Uses the dark-sky block's departure time and speed; works without night-light data.

**4. Offline fallbacks and emergency position card**
- **UV:** with no UV data, the card shows clear-sky UV now and today's peak, using an assumed ozone level.
- **Tides:** past the saved data, predicted from a fit to it, labelled "PREDICTED".
- **Position card** (tap latitude or longitude in the header): decimal degrees, DMS, Plus Code, height above sea level, source and accuracy, and distance/direction from the nearest saved route stop or city. One button copies it all for a text message.

**Worth knowing**
- One test failed at first because the expected Plus Code was wrong; worked out by hand, the encoder was right, so the test was fixed.
- `dashboard_state.dart` grew from 255 to 256 lines (one field for barometer history). Everything else touched stays under 250.

**Phone checks**
1. Save a trip pack online, switch to airplane mode, set a pin > 100 km along the route: cards show "trip forecast…".
2. Leave the app open ~1.5 h for the pressure trend; walking up stairs shouldn't change it.
3. Pick a slow speed so the route ends after dusk: the amber or red warning appears.
4. Tap latitude, copy the card, paste it into a message.

### Sky screen opens without GPS
*Analyzer: no new issues · 298 tests pass · APK builds · not tested on phone (step detector, compass, satellite status untested on hardware) · uncommitted*

The saved map, routes A–D, dark sky along route ("Now" or a set departure) and the path view now work offline or underground.

**What was wrong:** the sky screen and street-map buttons did nothing until the app had a GPS fix and weather. Startup waited up to 20 s for a fix, then for one that might never come; with location off or permission denied it never got a position.

**Now:** the app uses its best estimate immediately and keeps trying for GPS in the background. The first real fix replaces it and weather is re-fetched for the real place. Estimates, best first:
1. **Dead reckoning:** after 20 s without GPS, if the last fix is < 30 min old, the position moves with your steps. Uses the step detector (asks once for "Physical activity", falls back to the accelerometer), the compass corrected to true north, and the barometer for floors. Uncertainty grows as you walk; stops after 3 km or 45 min.
   - **In a vehicle** (last speed > 3 m/s, e.g. an underground train), no step counting: shows the last fix with uncertainty growing with speed × time.
2. **"I am here" pin:** long-press the sky map, then confirm. Accuracy comes from the zoom level. Lasts until a real fix (or 12 h); clearable from the header or map.
3. **Last stored fix:** saved to a file, so it survives reboots. Android's last known location is read from every provider, not just one. A fix from another time zone is skipped (the phone has travelled).
4. **Saved offline path or map:** only if it fits the current time zone.
5. **Time-zone city**, or **SIM country** if the zone is generic (UTC). Coarse (±500 km or more).
6. **Nothing:** you're asked to type coordinates. If skipped, the screen still opens and routes with typed stops work.

**Where you'll see it**
- An amber header line, e.g. "LAST FIX · ±20 m · 2 h old · GPS: no satellites (indoors / underground?)".
- The sky map's position line shows source and uncertainty.
- A "My location" route stop says where its position comes from, and suggests typing the stop for coarse sources.

**GPS itself**
- Satellite counts show while there's no fix, to tell "underground" from "weak signal".
- If the usual provider fails, or doesn't deliver while satellites are in use, the app switches to Android's own GPS provider.

**Limits**
- Dead reckoning follows the direction the phone points; in a pocket or bag it can be wrong, though the shown uncertainty allows ≥ 15° heading error.
- Online without GPS, weather is fetched for the estimated place and refreshed at the first real fix (same as the existing last-known-position behaviour).
- The time-zone/country table was built once during development from the IANA tz database by `tools/tz/gen_tz_coordinates.py`; the app never downloads it.
- No test yet for opening the sky screen with no weather data, because that code is private to the dashboard; covered by the analyzer only.

**Phone checks**
- Airplane mode, cold start indoors: "LAST FIX" appears at once; the sky screen opens with saved map, routes and dark sky along route.
- Location off: same, with a stored-fix or time-zone label.
- Walking indoors with GPS lost: "DEAD RECKONING" appears and the position moves with your steps.
- Long-press the map: sets the pin.
- Going outside: the live fix takes over.

**Files:** `lib/features/location/`, Android side `android/app/src/main/kotlin/com/arse/precision_sun_tracker/LocationFallbackChannel.kt`, tests `test/features/location/`.

## 9 Dec 2026

### Lightning model rewrite: p = T × (0.4 + 0.6 × I), capped at 95 %
*Analyzer: no new issues · 284 tests pass · debug APK built · uncommitted*

**Your reported cases now give**

| Case | Old | New |
|---|---|---|
| Dry tropical morning (CAPE 2000, LI −3, no rain or ascent, 5 % rain chance) | ~39 % | < 1 %, reason "no rain signal (5 %, no showers)" |
| Active convection (80 % rain chance, 3 mm showers, thunder code 95, deep cloud, 20 m/s shear) | — | 95 % (max) |
| Same, without the thunder code (as ECMWF often reports it) | — | ~86 % |
| Stable frontal rain (CAPE 50, LI +3, 90 % rain chance) | — | 3 % |

**What changed**
- **New forecast variables:** the storm request also fetches showers, precipitation probability, weather code, mid cloud and 500 hPa wind; still one request of 10 variables. High cloud and 10 m wind come from the air and sky requests that run alongside. Vertical velocity now uses 700 and 500 hPa only (850 hPa dropped).
- **No hourly smoothing:** showers, rain chance and weather code are read for their own hour (the weather code is a category, so averaging makes no sense).
- **Trigger T:**
  - Rain chance is the anchor, scaled by showers (full effect at 1.5 mm).
  - Thunder codes add 0.35, heavy-shower codes 0.15; neither is required.
  - Mid or high cloud is needed: clear sky at those levels cuts T to 15 %.
  - With no upward motion and no showers, the lift factor is 0.07 instead of 0.5; any showers raise it to ≥ 0.5.
- **Intensity I:**
  - The CAPE scale varies with latitude: tropical curve within 20° of the equator (1,500 J/kg → 0.20, 2,800 → 0.95), the old curve beyond 35°, a blend in between.
  - CIN and lifted index still count.
  - Wind shear adds up to +30 % from 25 m/s.
- **Hard caps:** 5 % when rain chance < 15 %, no showers and weather code < 80; 3 % in stable air (CAPE < 150 J/kg and LI ≥ +1).
- **The card:** the headline says what holds the chance down, including any cap. Below it, T and I are listed with each part and the arithmetic.

**Limits**
- Shear comes from wind speeds only, so it misses directional turning with height and can understate shear; the card says so.
- Still an index, not checked against real lightning records.
- If a model omits precipitation probability, the rain part falls back to showers alone and the 5 % cap can't apply.

**Files:** `lib/features/weather/logic/lightning_model.dart`, new `lightning_factors.dart`, new `lib/features/weather/presentation/widgets/lightning_ingredients.dart`; tests `test/features/weather/lightning_test.dart` and new `lightning_assessor_test.dart`.

### Lightning chance, first version (14:30)
*Analyzer: 107 issues, nothing new · 85 tests pass · debug APK builds · not tried on phone · uncommitted*

On the Weather tab, under the precipitation card.

**Fetching**
- New 6-variable request: CAPE, CIN, lifted index (LI), vertical velocity at 850, 700 and 500 hPa.
- Only while the Weather tab is showing, the app is open and flight mode is off (same as rain).
- Every 3 h or after a 10 km move: CIN and LI come only from GFS (updated every 6 h) and change little over short distances, so a 90 min cadence like rain would mostly repeat.
- Combined with rain when both are due: one 16-variable request (~1.6 Open-Meteo calls instead of 2). Rain alone still costs 1 call.
- The Weather refresh button includes it (at most once per 15 min). Offline, the saved copy within 100 km is used. Each saved city keeps its own copy.

**Calculation** (`lib/features/weather/logic/lightning_model.dart`), the standard "ingredients" approach (unstable air, nothing holding it down, something lifting it), three factors each 0–1:
- **Instability I** from CAPE and LI: CAPE 500 J/kg → 0.5, 1000 → 0.8; LI −2 → 0.5, −4 → 0.84.
- **Cap C** from CIN: 100 J/kg halves the chance; 200 cuts it to a fifth.
- **Lift L:** strongest upward motion of the three levels; never below 0.3, since daytime heating can start storms the model can't see.
- **Chance = I × C × L**, capped at 95 %.

**Live data checks:** positive vertical velocity means rising air (lines up with the rainy hour at Darwin); CIN comes back positive; Melbourne then: stable, ~0 %; Darwin: ~45–90 % hour to hour depending on lift.

**Card** (`lib/features/weather/presentation/widgets/lightning_card.dart`)
- Chance now, in % with class colour, and what's holding it down, e.g. "capped (CIN 180 J/kg)" or "stable (LI +6.1)".
- CAPE, CIN, LI and upward motion, one line each with detail on the right.
- A 24 h bar strip with lines at 15 % and 40 %.
- The peak and its time, hours ≥ 15 % and ≥ 40 %, and the first time it reaches 40 %.
- A 24 h "chance of any" figure (an upper limit, since neighbouring hours aren't independent).
- Time of the CAPE maximum.

**Caveat:** a rule of thumb, not a forecast checked against lightning detection. Thresholds are standard forecasting ones but percentages aren't calibrated (the card says so). Where storms happen almost daily, as at Darwin, hourly values run high.

### UV on the Weather tab, tab order, planet selection (14:20)
*Analyzer: 107 issues (one fewer, none new) · 77 tests pass · debug APK builds · layouts not checked on phone · uncommitted*

**1. UV on the Weather tab**
- The UV card is at the top of Weather with rain cards below; unchanged, including its flight-mode and eclipse notes. Now in `lib/features/uv/presentation/uv_section.dart`.
- UV and rain cards each keep their own refresh button.
- In flight mode, Weather still shows UV, then the "rain paused" message.
- The Solar tab now starts with the azimuth/altitude row.

**2. Tab order:** Weather → Solar → Lunar → Solar System (Solar System kept last since your order listed only three tabs).
- Set in one place, `lib/features/dashboard/state/dashboard_constants.dart`; pages, titles, dots and rain polling follow it.
- With Weather first, rain is fetched at launch together with air in one request (before, only on swiping to Weather). It still stops refreshing when you leave the tab.

**3. Planet selection** (`lib/features/solar_system/presentation/widgets/planet_select_menu.dart`, `planet_panel.dart`)
- **Menu:** tap "PLANETS ▾" to tick planets on/off; stays open while ticking; All and None. The bar shows a coloured dot per selected planet and a count (e.g. 3/7).
- **Saved** across restarts; all seven shown the first time.
- **Compact panel:** selected planets share one card, ordered from the Sun, one line per value with detail on the right, e.g. `RISE 05:12:33  ESE 112.3°`, `ELONG 45.12°  angular distance from Sun`, `DIST 1.2345 AU  light-time 10.32 min`. Lines shrink slightly rather than wrap.
- **Same data:** every value and its precision unchanged; the Yallop table still covers all planets.
- Each planet takes ~9 short lines, so 3–4 fit without scrolling; all 7 need scrolling.

### UV from CAMS (Open-Meteo Air Quality API)
*Analyzer: same 108 issues (incl. 4 old warnings) · 75 tests pass (`test/core`, `test/features`) · debug APK builds · not tried on phone · uncommitted*

Both UV kinds now come from the Air Quality API, which runs on CAMS (Copernicus Atmosphere Monitoring Service), instead of the Forecast API: cloud-affected `uv_index` and clear-sky `uv_index_clear_sky`.

**Why it showed 8.2:** Forecast-API UV comes only from GFS (other models return nothing). For Melbourne that day GFS gave a clear-sky peak of 9.3 at 14:00, ~45 min after solar noon, and its values are averages over the preceding hour. CAMS gave 12.25 at 13:00 (12.45 the next day), matching the 12.3 you saw and solar noon.

**What changed**
- **Separate UV request:** 2 variables, at most every 3 h or after a 10 km move (~8 extra light calls/day while open). If air and UV are both due: 2 requests to the 2 APIs.
- **Curve fitting:** CAMS values are hourly snapshots, not averages, so the curve passes through the points (`lib/core/math/pchip.dart` gained an exact integral for the daily dose).
- **Follows CAMS:** gauge, readout, day chart, dose figures, ozone estimate.
- **Readout:** "MODEL 13:00" for CAMS, or "HOURLY BAR (13–14h)" for the GFS average.
- **Fallback:** without CAMS data for now (offline or failed), old GFS values are used; the footer says so and notes GFS tends to read low.
- **Footer:** names the UV source and last update, plus the attribution CAMS requires.
- **Saved cities:** each keeps its own UV copy in memory and on disk.

**Files:** source choice in `lib/features/weather/models/wx_snapshot.dart`; request handling in `lib/features/weather/logic/uv_source_logic.dart`; tests in new `test/features/weather/cams_uv_test.dart` and `weather_test.dart`.

**Phone check:** add Melbourne as a city; clear-sky UV ~12 around 13:00 local; footer shows the CAMS line; logcat shows one "2 vars [uv]" request not repeating for 3 h.

Neither model is a measurement; CAMS can differ from readings under patchy cloud because it uses forecast clouds on a ~45 km grid.

### Cities: view the app from up to 3 saved coordinates
*Analyzer: nothing new · 67 unit tests pass (12 new) · debug APK builds · not run on phone; switching (GPS, weather, rise/set following the city) untested, unit tests cover only coordinate parsing, saved list, city clock and weather timing*

A city button right of the flight-mode button.

**Using it**
- Dropdown: "My location (live GPS)", saved cities with coordinates and height (tick on the active one), "Add coordinates…" ("N of 3 used", greyed out at 3), "Edit or remove…".
- **Coordinate entry**
  - Accepts decimal (`35.6812`, `-0.1278`, `35,6812`), hemisphere letters (`35.68 N`, `W 0.1278`) and DMS (`35°40'52"N`, `35 40 52 N`).
  - Pasting `35.68, 139.77` into latitude fills both boxes.
  - "Use my live position" pre-fills the fields.
  - Unit letters like `52s` aren't accepted, because lowercase `s` would read as South.
- **Height:** left blank, it's looked up once online and saved. Offline it uses 0 m and looks it up next time the city is selected online.
- A new city is selected immediately. Editing the selected city applies at once and discards its old weather.

**While a city is selected**
- Everything is computed as if you stood there: sun, moon, rise/set, UV, rain, terrain, eclipses, green flash, sky darkness, street map. Lat/lon/altitude boxes show the city.
- Header strip: city name; its local time and UTC offset from the weather answer (estimated from longitude, marked "≈", before the first answer); how far your clock is from it; distance and compass direction from you; a "Live" button. Event times stay in the phone's time zone.
- The flight button is greyed out and the barometer ignored (both belong to your real position).
- GPS keeps running every 10 s / 50 m in the background, so switching back is instant.

**Update rates**

| | Live | City |
|---|---|---|
| Live sun/moon readouts | every 1 s | every 5 s |
| Weather auto-refresh | 1.5 h or 2.5 km moved | 3 h, no distance trigger |
| Manual weather refresh | 15 min cooldown | same |
| Sunrise/sunset recalculation | moves, weather change, new day | city selected, weather change, new day |

**Saving and weather**
- The city list persists; the app always starts on live position.
- Each city's weather has its own file (never overwrites the live copy). Switching reuses still-fresh weather; deleting a city deletes its weather.
- An answer arriving after you switched is kept for its place but not applied.
- With location permission denied, you can still pick a city and run entirely from it.

**Files**
- New feature `lib/features/sites/`: model, storage, height lookup, coordinate parser, city clock, switching and editing logic, menu, editor dialog, manage sheet, header strip.
- Weather: `wx_hourly_data.dart` keeps the answer's time zone; `wx_service.dart` and `wx_fetch_coordinator.dart` keep a separate saved copy and request per place; `wx_refresh_policy.dart` adds the 3 h city refresh; `weather_polling_logic.dart` and `atmosphere_logic.dart` use them.
- Location and flight: `position_stream_logic.dart`, `location_startup_logic.dart`, `barometer_logic.dart`, `flight_air_logic.dart`, `flight_mode_button.dart`.
- Dashboard: `dashboard_scaffold.dart`, `shared_header.dart`, `dashboard_lifecycle_logic.dart`, `dashboard_state.dart`, `dashboard_screen.dart`.
- Tests: `test/features/sites/sites_test.dart`; `weather_test.dart` updated for the new save signature.

**Phone checks**
1. Add a far-away city (e.g. Tokyo): the strip shows UTC+9 once weather arrives.
2. Switch back to live: no new weather request.
3. Try a 4th city: refused.
4. Delete the selected city: app returns to live.
5. Restart: back on live, cities still listed.

### UV and rain charts: time scrubber, ticks and forecast figures
*Analyzer: nothing new · 55 unit tests pass (12 new) · debug APK builds · not run on phone*

**Scrubber (both charts)**
- Tap or drag to pick a time (snaps to 5 min). Double-tap or the "Now" chip returns to now.
- Covers 24 h from the start of the current hour; a dashed line marks midnight, labelled with day and date.
- The UV chart previously showed today midnight to midnight; in the evening it now shows tomorrow's UV.
- The big UV gauge stays live; only the readout follows the scrubber.
- Dragging on a chart doesn't swipe the page; swiping elsewhere still does.

**UV readout at the chosen time**
- The three requested values, to 1 dp: **Reading** (what the gauge would show: PCHIP value, forced to 0 with the Sun below the horizon); **PCHIP** (smooth-curve value); **Hourly bar** (Open-Meteo's hourly average, labelled e.g. "09–10h").
- Also: clear-sky value, share of UV getting through cloud, rising/falling rate per hour, Sun altitude.

**Rain readout at the chosen time**
- What's falling and how hard, e.g. "Heavy showers (downpour)".
- Rate in mm/h, that hour's total and its rain chance.
- Amount between now and then (or since, for earlier times).
- Wet-bulb temperature (or snowfall rate when snowing) and whether it points to rain, sleet or snow.

**Ticks**
- Time axis: small tick hourly; labelled tick and faint grid line every 3 h.
- Value axes: round steps (1, 2, 2.5 or 5 × a power of 10).
- Rain chart: chance scale on the right at 0/25/50/75/100 %.
- UV chart: faint coloured lines at colour-band changes.

**Extra figures**
- **UV, for today (or tomorrow once today's UV is over):** the day's sunburn dose in SED against clear sky, and how much is still to come; share of the clear-sky dose through cloud; exact peak time and value vs solar noon and the Sun's highest altitude; when UV is at 3+, 6+ and 8+ and for how long; curve width at half peak and the dose-centred time.
- **Rain, over 24 h:** total and its rain/showers/snow split; time spent wet, number of wet spells, longest dry window; peak rate and average rate while raining; expected wet hours; chance of any rain as a range from "hours fully linked" to "hours independent"; when wet-bulb crosses 0 °C (rain/snow changeover).
- **Geography:** forecast point's distance and direction from you, its coordinates, the height its values are for vs yours, and how far you've moved since the request.

The UV peak is often not exactly at solar noon even under clear sky: when the hours either side have equal averages, the smooth curve peaks ~20 min either side of noon. That's curve behaviour, not a bug; the "peak vs solar noon" line shows it.

**Files**
- Shared: `lib/core/math/nice_ticks.dart`, `lib/core/ui/chart_time_axis.dart`, `lib/core/ui/time_scrub_area.dart`.
- UV: `lib/features/uv/logic/uv_day_analysis.dart`, `lib/features/uv/models/uv_day_summary.dart`, chart/readout/stats parts under `lib/features/uv/presentation/`; updated `uv_curve_painter.dart`, `uv_meter_content.dart`, `wx_snapshot.dart`.
- Rain: `lib/features/weather/logic/precip_period_logic.dart`, `models/precip_period_stats.dart`, `presentation/widgets/precip_scrub_readout.dart`, `precip_stats_card.dart`; updated `precip_chart.dart`, `precip_chart_painter.dart`, `weather_page.dart`.
- Tests: `test/core/math/nice_ticks_test.dart`, `test/features/uv/uv_day_analysis_test.dart`, `test/features/weather/precip_period_test.dart`.

**Phone check:** readout rows fit narrow screens; tick labels don't crowd.

### Held-forecast fallback when air requests fail
*Analyzer: nothing new · 44 unit tests pass (incl. a new one) · debug APK builds · not tested on device*

When air requests fail, the app keeps using the forecast it has for refraction and rise/set times instead of jumping to the standard atmosphere.

**When it's used:** at the point the app used to go offline (3 failed requests in a row, or the first failure if it never had live data), and only if the forecast is ≤ 6 h old, was made within 25 km, and still has temperature and pressure for the current time. Memory is tried first, then the saved copy, so a cold start with no connection uses a recent saved forecast.

**While held**
- Physics updates from the forecast every 15 min, as when online.
- Requests retry in the background, backing off to every 5 min; the first good answer replaces the held forecast.
- If the forecast passes 6 h old or you move > 25 km, the app falls back to the standard atmosphere with the normal offline indicators.

**What you'll see**
- An amber wifi-off icon in the app bar, tooltip e.g. "using the forecast from 14:05 (2.3 h old)" (orange for the standard atmosphere).
- Status line "Offline: held forecast from HH:MM (N h old)", replacing "No wavelength selected" and "No sunrise or sunset today" while held.
- Temperature and pressure source labels: "held forecast (offline)".
- The UV card shows its "saved HH:MM" note.

**Files:** `wx_refresh_policy.dart` (6 h / 25 km limits, `canHold`); `weather_runtime.dart` (`airHeld` flag); `atmosphere_logic.dart` (`_holdAirForecast`, `_goOffline` moved from the old offline path, expiry check, status label); indicators in `dashboard_scaffold.dart`, `sunset_solver_logic.dart`, `shared_header.dart`, `barometer_logic.dart`, `sun_page.dart`; tests in `weather_test.dart`.

**Phone check:** airplane mode after one fetch: amber icon after ~45 s, rise/set times don't jump. Airplane mode off: icon clears at the next retry.

### Weather page and new request schedule
*Analyzer: no new errors or warnings · 43 core and feature unit tests pass · debug APK builds · not run on phone · everything since the snapshot commit uncommitted*

**Open-Meteo traffic**
- **Two requests of exactly 10 variables each** (1 call each):
  - **Air:** the existing 10 variables, now an hourly forecast instead of "current" values. Feeds the physics (refraction, rise/set), UV meter and sky readouts on every page.
  - **Rain:** dew point, apparent temperature, wet-bulb, vapour pressure deficit, precipitation probability, precipitation, rain, showers, snowfall, snow depth. Temperature and humidity aren't requested twice; the Weather page reads them from air.
- **Thresholds (both):** auto-update at 1.5 h old; 15 min manual-refresh cooldown (both refresh buttons show the wait in minutes); update after a 2.5 km move.
- **Only when needed:** air only while the app is open; rain only while the Weather page is on screen (swiping back within 1.5 h costs nothing). If both are due they go as one request; an in-progress request is joined, not resent.
- **Between fetches** hourly values are PCHIP-interpolated, so temperature, pressure and the UV curve change smoothly; physics refreshes every 15 min with no network call.
- **Height changes no longer trigger requests:** temperature and pressure are adjusted locally (6.5 K/km lapse rate, hypsometric equation).
- **Result:** air requests drop from up to ~96/day to ~16, plus moves and manual refreshes.
- **Unchanged:** flight mode keeps 2 min requests (a 2.5 km rule would fire every ~11 s at cruise) and makes no rain requests; green-flash sea-air requests unchanged.

**Weather page (4th swipe page)**
- **Precipitation:** a headline (e.g. "Light showers now · 1.2 mm/h (70 %) — easing by 15:00" or "Dry for the next 12 h"); rate now and chance with light/moderate/heavy/violent class; the model's rain/showers/snow split; wet-bulb rain/snow check and freezing-rain warning; expected totals for 1, 3, 6 and 12 h; start/stop times.
- **Next 24 h chart:** hourly total bars (snow in its own colour); a PCHIP histospline line whose area under each hour equals that hour's total exactly and never goes negative; chance of precipitation.
- **Air moisture:** temperature, feels-like, humidity, dew point and distance from saturation, wet-bulb with heat-stress warnings, vapour pressure deficit, snow depth and its 12 h change.
- **Offline:** shows the saved forecast from within 100 km, labelled as saved.

**Things to know**
- The Sun page refresh button now waits 15 min between presses (was 15 s).
- If Open-Meteo omits a rain variable, that row shows "--"; only precipitation is required.
- Each request logs "Open-Meteo: N vars [air, rain]". Expect one air request at start-up, one rain request on first opening Weather, then nothing until 1.5 h passes or you move 2.5 km.

**Files** (new unless marked)
- Core math: `lib/core/math/hourly_point_curve.dart`; `hourly_mean_curve.dart` (changed: window totals).
- Weather data/models: `wx_variables.dart`; `wx_service.dart` (changed); `wx_hourly_data.dart`; `precipitation_assessment.dart`; `wx_snapshot.dart` (changed).
- Weather logic: `wx_refresh_policy.dart`, `wx_fetch_coordinator.dart`, `air_height_correction.dart`, `precipitation_assessment_logic.dart`; `weather_polling_logic.dart`, `atmosphere_logic.dart` (changed).
- State: `weather/state/weather_runtime.dart`.
- Page and widgets: `weather_page.dart`, `widgets/wx_refresh_bar.dart`, `precip_outlook_card.dart`, `precip_chart.dart`, `air_moisture_card.dart`, `painters/precip_chart_painter.dart`.
- Changed wiring: `weather/weather.dart`, `dashboard_screen.dart`, `dashboard_scaffold.dart`, `dashboard_state.dart`, `dashboard_constants.dart`, `dashboard_lifecycle_logic.dart`, `uv/presentation/widgets/uv_meter_content.dart`.
- Tests: `test/core/math/hourly_curves_test.dart`, `test/features/weather/weather_test.dart`, `test/features/uv/uv_science_test.dart` (changed).

### Moon orientation, libration and magnitude
*Debug APK builds with the new native function · not run on phone*

**Moon tab**
- **Lunar metrics card:** apparent magnitude V and absolute magnitude H (+0.21). V needs no internet (Sun–Moon–observer geometry from the bundled ephemeris), so it always shows; only H shows if the new native part is missing.
- **New "Lunar orientation" card:**
  - bright limb angle χ, and where the lit edge points in your sky (e.g. "lit edge 35° left of straight up");
  - parallactic angle q;
  - axis position angle P, for your location and for Earth's centre;
  - libration: optical, physical, total from Earth's centre, and total from where you stand (adds up to ~1° daily wobble);
  - sub-solar point (lat/lon), colongitude, and the lunar sunrise/sunset lines.

**The drawing** (replaces the old phase icon)
- Maria and bright craters placed using libration and P. Edge maria (Marginis, Smythii, Australe, Humboldtianum, Orientale) appear only when libration tips them toward you.
- The dark side is drawn from the sub-solar point.
- Rotated by the parallactic angle to match how the Moon hangs in your sky; tap for celestial north up.
- Markers: bright limb (▲), P, celestial north, zenith, sub-solar point, the Moon's (0°, 0°) point, lunar equator and prime meridian.

**Calculation and checks**
- **Libration, P, sub-solar point:** standard formulas (Meeus, *Astronomical Algorithms* ch. 53) with the app's DE442s positions. Desktop test: reproduces the book's worked example exactly (l = −1.23°, b = +4.20°, P = 15.08°), and agrees with the independent IAU 2009 lunar rotation model within 0.03° over 2024–2027.
- **Bright limb χ:** matches the drawing's lit side within 0.005°.
- **Magnitude:** USGS ROLO lunar model (Kieffer & Stone 2005, 553.8 nm band) instead of a simple phase rule; accounts for libration and which side is lit, so first quarter is slightly brighter than last quarter.
  - Full moon ~−12.6, half moon ~−10.3, within 0.15 of the classical Allen phase formula.
  - Covers phases up to 97°; thinner crescents continue with Allen's formula from there.
  - No eclipse dimming (the page says so).

**Files** (new unless marked)
- Native: `android/app/src/main/cpp/moon_orientation.cpp`; `CMakeLists.txt` (changed).
- Core FFI: `lib/core/physics/physics_engine_moon.dart`; `physics_engine.dart`, `physics_engine_bindings.dart`, `physics_ffi_types.dart` (changed).
- Models/data: `lib/features/moon/models/moon_orientation.dart`, `models/lunar_surface_feature.dart`, `data/lunar_surface_features.dart`.
- Logic: `logic/moon_disc_projection.dart`, `logic/moon_orientation_format.dart`.
- Drawing and card: `presentation/moon_disc/` `moon_disc_view`, `moon_disc_painter`, `moon_disc_markers`, `moon_disc_legend`; `presentation/moon_orientation_card.dart`.
- Changed wiring: `moon_page.dart`, `moon/moon.dart`, `dashboard/state/dashboard_state.dart`, `sun/logic/solar_state_logic.dart`.
- Tests: `test/features/moon/moon_disc_projection_test.dart`.

## 8 Dec 2026

1. Scheduled bug fixes across the whole project before the v2.0.1 release (identified bugs listed below).
2. All OSM and updated light-pollution additions pushed back to make room for the number of bug fixes.
3. **Fix requests**
   - **Live position and air data (00:00):** latitude, longitude, altitude and pressure (hPa) should use the device's own measurements where possible and update constantly. Only query data when the move is large enough to change other weather variables (distance left to the developer), while keeping the 15 s refresh interval. The user's position must always update on the map, showing live movement (if the problem persists after fixing point 1).
   - **Path map, v3.0.0 (02:00):** let the user choose two lat/lon pairs. The first is entered manually or taken from the current location; the second is entered manually. Calculate the great-circle distance between them (mindful of the EGM2008 grid; otherwise a precise estimate). This is a **Path**. For every point along it, download a 500 km radius, and add a vertical slider to move along the path. Outcome: a map view along an intended path with a 500 km radius.
4. **Fixed (04:00):** user acceptance test found that GPS latitude, longitude, altitude and pressure didn't update constantly and the map position didn't update either (with the pasted text as further context). Added the OSM map.
5. **Completed** OSM (OpenStreetMap) map integration (reminder: get all types of country borders).
6. **Declined** truncating pre-2020 entries of `DE442.bsp` to reduce data bloat and storage.

### Identified bug fixes (v2.3.1)

#### 1. Functional and logic bugs

**1.1 Moonrise/moonset bisection bracket mismatch** (`main.dart`: `_calculateLunarEvents`, `_refineMoonEvent`)
- The hourly scan looks for sign changes of `lunarData[0] == 0.0` (apparent centre altitude 0°), then calls `_refineMoonEvent(tUTC - 1.1/24, tUTC + 0.1/24, ...)`, leaving only 6 min (0.1 h) after `tUTC`.
- `_refineMoonEvent` solves `currentAlt == targetAlt`, where `targetAlt` is `-(sd + dip)` (normal), `-dip` with refraction stripped (Geometric), or `-(34'/60 + sd)` with refraction stripped (Almanac).
- In Geometric mode, true altitude reaches `-dip` after apparent altitude reaches 0° (by ~0.57° of refraction). At mid-to-high latitudes or on shallow lunar paths, the Moon needs > 6 min to climb 0.57°, so the root falls outside `[tUTC - 1.1h, tUTC + 0.1h]` and bisection silently converges to the `tUTC + 0.1h` endpoint.
- The conditions `prevAlt < 0 && currAlt >= 0` and `prevAlt > 0 && currAlt <= 0` miss a moonset if `currAlt == 0.0` exactly on the hour (`prevAlt == 0.0` next iteration).
- **Fix:** evaluate the exact `currentAlt - targetAlt` in the hourly scan (or reuse `findRiseSet` from `planet_events.dart` with `Body.moon`) and bisect over `[tPrev, tCurr]` on any sign change.

**1.2 Solar solver: wrong calendar day near the Date Line; Newton–Raphson failures** (`main.dart`: `_runSunsetSolver`, `_solveEvent`)
- **Wrong date:** `utcNoon = DateTime.utc(now.year, now.month, now.day, 12, 0)` plus `(-lon / 15) * 60` minutes. Where the time-zone offset differs sharply from `lon / 15` near the Date Line (UTC+13/+14 at negative longitudes such as Samoa or Kiribati, or UTC+12 at −179°), this lands on tomorrow's local date.
- **Overshoot and truncation:** `_solveEvent` ignores `isRising`, starts at mean 6 AM / 6 PM (`jdNoon ± 0.25`) and returns null if any step leaves `[jdStart - 0.25, jdStart + 0.25]`.
  - At high latitudes in summer/winter, twilight (−12°, −18°) or sunrise/sunset occurs near solar midnight/noon where d(alt)/dt → 0; Newton–Raphson overshoots the window and returns null even when a crossing exists.
  - `jdNoon` is mean solar noon, but the equation of time shifts true transit by up to ±16 min. On short polar-winter days both events can fall on the same side of mean noon, so one is missed.
- **Fix:** anchor the day to local midnight `[DateTime(now.year, now.month, now.day), +1 day]` and replace Newton–Raphson with a coarse scan + bisection (as in `planet_events.dart`).

**1.3 Daily events never update across local midnight** (`main.dart`: `_clockTimer`, `_runSunsetSolver`)
- `_runSunsetSolver()` runs only at startup, on significant weather change (`_lastAtmKey`) or UI toggles. Left open across midnight while offline or with steady weather, sunrise/sunset, twilight, golden/blue hour and moonrise/moonset stay on yesterday's values.
- **Fix:** store the local date when the solver runs and re-run it in `_clockTimer` when the calendar day changes.

**1.4 Golden/blue hour updates dropped while the solver is busy** (`main.dart`: `_updateGoldenBlue`)
- `if (_lightBusy || ...) return;` exits if an isolate solve (~1 s) is running. Aerosol/ozone slider changes (`onChangeEnd`), Match Almanac toggles or new weather during `_lightBusy == true` are dropped, leaving stale boundaries.
- **Fix:** track a dirty/pending flag (or request generation counter) and re-run in `finally` if inputs changed.

**1.5 `MoonPhases.cycleInfo` fallback passes a JD instead of lunation index k** (`moon_phases.dart`, line 295)
- `nextNew ?? _make(0, ln.jdUtc + synodic, distKmAtTt)`: `_make(q, k, ...)` expects k (~330), not a Julian Date (~2,461,000). If triggered, it computes a new moon ~200,000 years ahead.
- **Fix:** use `((ln.jdUtc - _k0Jd) / synodic).roundToDouble() + 1.0`.

**1.6 Out-of-bounds read in the EGM2008 geoid lookup** (`physics_common.cpp`: `calculate_geoid_offset`, lines 176–201)
- Grid is 4321 rows (0..4320) × 8641 columns (0..8640).
  - At `lat == -90.0`, `r0 = 4320` and `r1 = 4321`, reading past EOF.
  - `if (lon < 0.0) lon += 360.0;` wraps only once, doesn't wrap `lon >= 360.0`, and doesn't clamp `c1 = 8641` (reads into the next row or past EOF).
  - `fread(&val, sizeof(float), 1, file)` ignores the return value.
- **Fix:** normalise lon with `fmod` into [0, 360), clamp `r0`, `r1` to [0, 4320], wrap/clamp `c0`, `c1` to [0, 8640].

**1.7 Unclamped `asin`/`acos` inputs risk NaN**
- Locations: `main.dart` `_solveEvent` (`math.asin(sinAlt)`) and `_calcTopocentricPosition` (`math.asin(sinAltGeo)`, `cosAz`/`sinAz` divided by `cosAltGeo`); `physics_lunar.cpp` `asin(proj_zen / topo_dist)` (line 77) and `acos(dot / (mag_me * mag_ms))` (line 117).
- Near the zenith (e.g. tropical latitudes such as Singapore around the equinoxes) or near full/new phase, rounding can give ±1.0000000000000002 → NaN; in `_calcTopocentricPosition`, `cosAltGeo == 0` gives `0.0 / 0.0` = NaN azimuth.
- **Fix:** clamp all `asin`/`acos` inputs to [−1, 1] and guard `cosAltGeo < 1e-12`.

#### 2. Concurrency and numerical stability

**2.1 Data race on `g_humidity` and `g_lapse`** (`physics_common.cpp`: `set_refraction_atmosphere`, `calculate_refraction`)
- `physics_set_atmosphere` writes plain `double` globals on the main isolate while `photographyBoundariesIsolate` and `SolarSystemPage`'s `Isolate.run` read them in `calculate_refraction`.
- **Fix:** make them `std::atomic<double>` with relaxed loads/stores.

**2.2 Refraction fixed-point solver can oscillate under strong inversions** (`physics_common.cpp`: `calculate_refraction`, lines 162–167)
- `set_refraction_atmosphere` allows `g_lapse` down to −0.04 K/m (−40 K/km). For `geo_alt_deg < 0` (dipped horizon) under a strong inversion, |dR/da| grows and the undamped iteration `a_new = g + bending_deg(pr, a)` may not converge within 40 steps.
- **Fix:** relaxation damping (`0.5 * (a + a_new)`) or fall back to bisection when the residual stops shrinking.

**2.3 `get_gast` can return negative angles near 0°** (`physics_common.cpp`, line 270)
- `gmst` is normalised to [0, 360), but `fmod(gmst + eq_eq, 360.0)` isn't checked for < 0; with `gmst` in [0, 0.005°) and `eq_eq < 0` the result is slightly negative.
- **Fix:** `if (gast < 0) gast += 360.0;`.

#### 3. Minor bugs, edge cases and inconsistencies
1. **OSM population tag parsing inflates numbers** (`sky_brightness.dart`, `PlaceService._parse`): `replaceAll(RegExp(r'[^0-9]'), '')` joins unrelated digits, e.g. "12,345 (2020)" → 123452020. Extract the leading numeric token (e.g. `RegExp(r'^[\d,.\s]+')`) before stripping separators.
2. **Offline map coverage fails over open ocean** (`offline_map.dart`, `OfflineMapService.load` / `OfflineMapData.coversRange`): empty (204/404) tiles write 0-byte files skipped by `load()`. If every tile at a zoom (e.g. zoom 14 over water) has no coastline/borders/places, `zooms.containsKey(z)` is false, `coversRange` returns false and `SkyBrightnessScreen` repeatedly falls back to online Overpass requests.
3. **Placeholder OSM User-Agent** (`sky_brightness.dart`): `kHttpUserAgent` is `'PrecisionSunApp/1.0 (Android; Flutter; contact: you@example.com)'`. Nominatim and Overpass require a real contact and may throttle or block placeholders.
4. **Apparent vs geometric solar altitude in the daylight check** (`sky_brightness.dart`, `main.dart`): `SkyBrightnessModel.compute` checks `sunAltDeg > -0.833` (geometric-centre convention) but receives `_currentAltitude` (apparent topocentric, incl. ~0.57° refraction). At apparent −0.833° the Sun is already ~0.5° below the geometric horizon.
5. **Misleading boundary clamp warning** (`main.dart` vs `photography.cpp`): `photography_boundaries` sets `clamped = 1` if `top > 29.5°`, `blueStart` hits −2° or `blueEnd` hits −9°, but `main.dart` always shows "A boundary reached the edge of the model range (-9°)".
6. **Lifecycle and UI polish** (`main.dart`, `uv_meter.dart`):
   - `_pageController` isn't disposed in `DashboardScreen.dispose()`.
   - `_initSequence` calls `setState` after `await` without `if (!mounted) return;`.
   - `_locationData` is fetched once at startup and never refreshed when the device moves.
   - `uv_meter.dart`: `_CurvePainter` centres '24' at `x = w`, clipping half the label; doc comments say 10.5 s polling while `main.dart` uses 15 s.
7. **Dead/legacy code and misleading comments:**
   - `physics_engine.cpp`: unused legacy file (not in `CMakeLists.txt`) with the old broken refraction formula; safe to remove.
   - `physics_common.h`: declares unused `to_rectangular` / `to_spherical`; duplicates `get_nutation` / `get_gast` prototypes.
   - `physics_lunar.cpp`: `jd_apparent` computed and unused. Note: the Meeus fallback omits ~1.3 s light-time, which DE442s includes.
   - `planet_events.dart`: the `horizonRefractionDeg` comment says the −1° fade-out hits at dip > ~1° (~2 km), but `g = -dip - R(g)` already drops below −1.0° at dip ≈ 0.35°–0.4° (~150–200 m elevation).
   - `ephemeris.cpp`: `fseek(..., (long)((addr1 - 1) * 8), ...)` uses 32-bit `long` on 32-bit Android (armeabi-v7a). Fine for the ~31 MB `de442s.bsp`, but would overflow on kernels > 2 GB (`fseeko` is safer).

## 7 Dec 2026
1. Reviewing OSM (OpenStreetMap) integration into the map (reminder: get all types of country borders).
2. Reviewing truncation of pre-2020 entries of `DE442.bsp` to reduce data bloat and storage.
3. **v2.2.0 released** (17:00), no bug fixes.

## 6 Dec 2026
1. Reviewing a switch from `de440.eph` to `de442s.bsp` for more consistent solar-system precision and accuracy and less storage (00:00:00).
2. Change approved, pipeline recoded, APK built (06:50:00).
3. Bug fix: removed redundant code (`jd_apparent`).
4. Added positions and directions of all solar-system planets relative to the observer (**v2.0.0** APK uploaded).
5. Reviewed, then added, Yallop planet-visibility equations (07:40:00).
6. Changed the default app icon (10:25:00).
7. Removed the deprecated, unused `EOP.txt` once used for GMST (10:28:00).
8. **v2.1.1** (from 11:30:00) set to release at 20:00:00. *v2.1.1 will not be uploaded (redundant); the next upload is v2.2.0.*
9. Reviewing Open-Meteo 10-variable API calls every 15 s or on user refresh (rate-limited to once every 10 s), to refine the physics and related calculations (e.g. `surface_pressure`, temperature, air quality, marine data, UV index) (10:52).
10. Reviewing a UV index tab.
11. Items 9 and 10 implemented (18:08); Open-Meteo call interval increased from 10.5 s to 15 s.

## 5 Dec 2026
1. Upgraded dependencies to the most recent compatible versions.
2. Changed zoom buttons to zoom sliders (1–500 km).
3. **v1.2.0** APK uploaded to Drive (`V010200.apk`).
4. Removed the deprecated, unused `de440.eph` (the `de440.bsp` equivalent) from the APK build (**v1.2.1** APK uploaded).

## 4 Dec 2026: light-pollution metrics
1. Added country borders (land, maritime, etc.).
2. Added supermoon, micromoon, moon phase, moon age and moon calendar.
3. Cities changed from hard-coded to network-fetched.

## 3 Dec 2026
1. Added a map showing light pollution and sky radiance distribution.
2. Added map orientation lock and a lock-to-north button.
3. Fixed Gradle build errors.
4. **v1.1.0** APK uploaded to Drive (`V010100.apk`).

## 2 Dec 2026
1. Added light quality (via aerosol optical depth and ozone column).
2. Added golden-hour and blue-hour observation times.
3. **v1.0.0** APK uploaded to Drive (`V010000.apk`).

## 1 Dec 2026
1. Fixed inaccurate/incorrect variables and an algorithm calculating the wrong TT (live Moon) and Sun positions.
2. The algorithm now uses all 60 terms of the Meeus algorithm.
3. Fixed lunar rise/set not being found or showing times from the following/previous day.
4. Fixed wrong function calls.

---

# Implementation plans
Plans logged under 9 Dec 2026 (the live probes are dated 10 Dec 2026). Plans, not completed work.

## Sky Darkness refurbishment: VIIRS 2025 data, own skyglow model, light domes, tonight planner

### Context
The Sky Darkness screen (`lib/features/sky_brightness/`, opened via `_openSkyBrightness`) has no real light-pollution data:
- `AtlasProvider` expects `assets/lp/atlas.bin`, which was never built or bundled (there is no `tools/` folder).
- So every value comes from `WalkerCityProvider`: Walker's law over ~130 hard-coded cities, ±1 Bortle class at best.

**User wants:** accurate post-2022 data (2025 preferred, like lightpollutionmap.info); an own distribution (propagation) algorithm on the raw data; recommended improvements; helpful features.

**Decisions made with the user**
- **Data:** NASA Black Marble VJ146A4 2025 annual composite (NOAA-20), the source lightpollutionmap.info uses for 2020 onward. CC0 (verified: the LAADS archive has the 2025 folder for VJ146A4 and VNP46A4). Download needs a free Earthdata token from the user; only the build tool uses it, never the app.
- **Delivery:** bundled in the APK at 30″ (~0.9 km), lit pixels only (sparse), est. 20–35 MB (current assets ~190 MB). Fully offline and worldwide; sky brightness computed on the phone by the propagation model.
- **New features:** light domes & sources; tonight planner with Milky Way. Not included: find darker skies, the 2015 trend.
- **Calibration reference:** Falchi et al. 2016 World Atlas (GFZ, open access, CC BY-NC 4.0, 2.9 GB GeoTIFF, 30″, mcd/m²), used only to fit kernel constants, never bundled.

### Phase 1: build tool `tools/lp/` (Python, run locally with the user's token)
- **Setup:** `requirements.txt` (numpy, scipy, h5py, rasterio, requests, fsspec/aiohttp); venv at `tools/lp/.venv`; work dir defaults to `%LOCALAPPDATA%\lp_build` (outside the repo); `.gitignore` gets `tools/lp/.venv/`.
- **Token:** from env `EARTHDATA_TOKEN` or file `%USERPROFILE%\.earthdata_token`. Never printed, logged or written to the repo; sent as an `Authorization: Bearer` header (the LAADS-documented method).
- **`bm_fetch.py`:**
  - lists tiles of `allData/5200/VJ146A4/2025/001` (10°×10°, 2400² at 15″) via the LAADS `.json` listing;
  - reads only needed HDF5 datasets by HTTP range (h5py + fsspec), falling back to download-then-delete;
  - on the first file, prints dataset names and attributes to confirm `…/Data Fields/AllAngle_Composite_Snow_Free` with its scale, fill and `_Quality`/`_Num`;
  - masks fill and poor-quality pixels and averages 2×2 → 30″;
  - stores a compressed `.npz` per tile; resumable (skips finished tiles); runs in the background with progress output.
- **`calibrate.py`:**
  - Inputs: the World Atlas GeoTIFF (windowed reads); VNP46A4/2014 (the WA used VIIRS 2014) for ~10 regional tiles: Western Europe lowlands, US East/Midwest, US West desert, SE Australia, Kanto, the Indo-Gangetic plain, the Pampas, South Africa, and one Alpine/Andean tile for elevation; Copernicus DEM GLO-90 (AWS open-data COGs, no login) aggregated to 30″.
  - Kernel: K(d) = C·(d²+d0²)^(−α/2)·e^(−d/D) for d ≤ 250 km, d0 = 0.5 km, with an observer elevation factor e^(−h/H).
  - Fit: grid search over (α, D) with FFT convolutions on local km grids; C in closed form in log space; H by regression on elevation.
  - Output: `kernel.json` with C, α, D, d0, H, rMax and RMS (mag) vs WA, plus a fit report.
- **`build_lpr.py`:**
  - writes `assets/lp/radiance_2025.lpr` with a noise threshold of ~0.5 nW/cm²/sr (tunable; the tool reports the size);
  - writes `test/fixtures/lp_golden.json`: ~40 worldwide points (city centres, suburbs, dark sites) with expected mcd/m² from a full-resolution FFT convolution;
  - self-check: a Python copy of the Dart multi-level sum must match the FFT result to < 0.05 mag.
- **`README.md`:** steps, attribution, how to rebuild for future years.
- **LPR1 format:** magic `LPR1`, a uint32 length, then a JSON header with: year, product, threshold, latN/latS (75/−65); levels (30″ in 1° blocks, 4′ in 8° blocks, 16′ in 32° blocks); quantisation (level 0 log-uint8 radiance; coarse levels log-uint16 of radiance×area sum); kernel and calibration; per-level block index (offset, length; 0 = empty), followed by zlib blocks.

### Phase 2: on-device data and skyglow model (pure Dart, host-testable)
- **`data/light_pollution/`:**
  - `lpr_atlas.dart`: header parse, block index, lazy zlib decode (`dart:io` `ZLibCodec`), small LRU, `radiance(level, lat, lon)` and cell iteration.
  - `lpr_codec.dart`: quantisation LUTs and block decode; tests write a tiny synthetic LPR.
  - `radiance_provider.dart`: `LightPollutionProvider` named "NASA Black Marble VIIRS 2025 · skyglow model".
  - `skyglow_worker.dart`: a persistent isolate that receives the asset bytes once (`TransferableTypedData`) and answers raster requests.
- **`logic/skyglow/`:**
  - `skyglow_kernel.dart`: evaluates the kernel and elevation factor; constants from the asset header.
  - `skyglow_model.dart` (own distribution algorithm): artificial zenith brightness = Σ L·A·K(d) over three levels: 30″ cells within 10 km; 4′ cells 10–60 km; 16′ cells 60–250 km. Levels partition by parent-cell centre (nothing counted twice); ~1,000 kernel evaluations per point. Returns total mcd/m² plus breakdowns by distance ring (< 2, 2–10, 10–50, 50–250 km) and 36 azimuth sectors.
  - `light_domes.dart`: horizon glow per sector from the per-source zenith term × a horizon-enhancement factor growing with distance; reports relative dome strength and top domes (sector peak, distance-weighted centroid).
  - **Naming domes:** `NearbyPlace` (online) when available; else a new `nearestBuiltInCity()` exposed from `walker_city_provider.dart`; else "lights at 45 km".
- **`LightPollutionService`:** order radiance atlas → old atlas → Walker (no logic deleted); adds `skyglowAt(lat, lon, hM)` returning a `SkyglowResult` (new model in `models/`); point queries stay synchronous on the main isolate, cached until the observer moves > 50 m.

### Phase 3: model improvements (`logic/sky_brightness_model.dart`, new `logic/natural_sky.dart`)
- **Clouds:** currently overcast multiplies artificial light by 3.5 everywhere. New: art = near·(1+3c) + far·(1−0.7c), near = sources within 10 km. Clouds brighten local light but block distant domes (Kyba 2011, Jechow 2017), so remote sites get darker under cloud. The old signature stays the default path.
- **Observer elevation:** the fitted e^(−h/H) uses GPS `altM` (score card). The map assumes low ground; the notes say so.
- **Natural sky (tonight only):** airglow scaled by solar activity from an embedded monthly table of smoothed F10.7 (`data/solar_cycle_f107.dart`, built from SWPC `predicted-solar-cycle.json` and observed indices); solar maximum is ~0.3 mag brighter. Plus a Milky Way zenith term from galactic latitude. The static Bortle keeps 22.0 to stay comparable to the atlases.
- **Score card:** rename "BORTLE (location)" → "BORTLE (clear, no moon)"; add an SQM-equivalent reading; source line with year and model accuracy ("±0.xx mag vs World Atlas"); caveat that VIIRS misses much of white LEDs' blue light, so the real sky can be brighter.

### Phase 4: map
- The light-pollution layer becomes a 128×128 image raster computed in `skyglow_worker`, drawn with `drawImageRect`, replacing the 44×44 colour rectangles (cloud cells unchanged).
- Continuous mag/arcsec² colour scale, similar to lightpollutionmap.
- New layer chip "Light sources (VIIRS 2025)" shows raw radiance.
- Rim ticks on the map disc show light-dome strength by direction.
- Changes in `sky_places_layers_logic._rebuildLayers`, `sky_map_painter(_base_layers)`, `sky_map_controls` and the legend.

### Phase 5: new card "LIGHT DOMES & SOURCES"
- Files: `presentation/widgets/sky_domes_card.dart`, `painters/light_dome_painter.dart`.
- A polar plot of horizon glow by azimuth with N/E/S/W and the Sun's and Moon's azimuths.
- Top 3 domes, e.g. "Melbourne · 38 km · SW 226° · 41 %".
- A distance-ring bar of where skyglow comes from (immediate surroundings / town / region / far).
- Tips: the darkest direction for observing or photography; "local lights dominate: shielding or moving 2 km helps" when the < 2 km share is large.

### Phase 6: new card "TONIGHT" (planner and Milky Way)
- **`SkyContext` callbacks** (optional; provided by the dashboard in `sky_context_logic.dart`): `bodiesAt(DateTime)` → sun alt, moon alt/az, phase angle and illumination (via existing `_calcTopocentricPosition` and `_physics.getLunarData`); `cloudAt(DateTime)` → the air group's hourly `cloud_cover` (`WxHourlyData.point`).
- **`logic/night_planner.dart`:** 10 min samples from now until after the next sunrise; zenith V and score for each via `SkyBrightnessModel`. Outputs: astronomical-night window, moon-up periods, best dark window (longest stretch near the night's darkest value), cloud notes. Recomputed every 10 min.
- **`logic/milky_way.dart`:** galactic centre RA 266.405°, Dec −28.936°, positioned with `SolarTime.gmstDeg` from the `sun_clock` barrel. "Core visible" = altitude ≥ 10°, sun ≤ −18° and predicted V ≥ 20.3 ("good" ≥ 21.0). Outputs tonight's windows with peak altitude and direction; with no window, a 365-night season scan finds the next visible date.
- **Files:** models `night_plan.dart`, `milky_way_outlook.dart`; widget `sky_night_card.dart` with a timeline using `core/ui/hourly_strip_painter.dart` (bars coloured by Bortle).

### Phase 7: notes, attribution, cleanup
- Rewrite `_buildNotes`: method, data credit ("NASA Black Marble VJ146A4 2025, CC0"), calibration credit (Falchi et al. 2016), limitations.
- Add the `assets/lp/` entry to `pubspec.yaml`.
- All files ≤ 250 lines, organised by feature (separate model, logic and widget files), using part + extension like the existing screen. Nothing committed.

### Verification
- **Tool:** calibration RMS vs WA reported (target ≤ 0.35 mag); multi-level sum matches FFT to < 0.05 mag; asset size reported.
- **Dart tests** (`test/features/sky_brightness/`): kernel and elevation; LPR codec round trip on a synthetic file; golden: real asset vs `lp_golden.json` within 0.08 mag; cloud near/far monotonicity (remote sites darken under cloud, cities brighten); natural sky vs F10.7; domes: a synthetic source gives the right bearing; Milky Way: galactic centre near the zenith at Melbourne at a June midnight and below the horizon on December evenings; planner best window with a set moon.
- **Commands:** `flutter analyze` (no new issues beyond 107), `flutter test test/core test/features`, `flutter build apk --debug`; report the APK size change.
- **Sanity checks vs lightpollutionmap.info:** Melbourne CBD ≈ 17–17.5 mag/arcsec², outer suburbs ≈ 19–20, Grampians/Wilsons Prom ≈ 21.5+.
- **On a device:** map raster and domes card render smoothly while walking; the tonight card fills in; works offline.

### What the user needs to do first
Create a free Earthdata login, generate a LAADS DAAC token, and either set the user env var `EARTHDATA_TOKEN` (then restart VS Code) or save it to `C:\Users\Lenovo\.earthdata_token`.

The downloads (5–20 GB, a few hours) run in the background while Phases 2–7 are built against a small synthetic test file.

## Cut API use: green-flash re-request rule, sky-brightness cloud grid every 30 min

### Context
The call estimate showed two heavy Open-Meteo users:
- **Green flash** (`SeaAirService.fetch`, 5 calls each time) re-requests ~every 60 min on every tab, even with sunset many hours away: about half a normal hour's calls.
- **Sky-brightness cloud grid** (81 locations = 81 calls) refreshes every 10 min: ~490 calls/h while that screen is open.

**User asked for:** green flash re-requests on the current rules (about hourly, plus a new event, a 10 km move or a 5° azimuth change) only while the Solar tab is open or the event is within 4 h, otherwise at most once per 3 h. Cloud grid every 30 min, staying 9×9.

### 1. Green flash
New pure policy `lib/features/green_flash/logic/sea_air_refresh_policy.dart`, exported from the `green_flash.dart` barrel:

```dart
class SeaAirRefreshPolicy {
  static const Duration eagerAge = Duration(minutes: 60);   // Solar tab open or event near
  static const Duration lazyAge  = Duration(hours: 3);      // otherwise
  static const Duration nearEvent = Duration(hours: 4);
  static bool eager({required bool solarTabOpen, required DateTime eventUtc, required DateTime now})
      => solarTabOpen || eventUtc.difference(now.toUtc()) <= nearEvent;
  /// [old] is for this event and place (event ±30 min, ≤10 km, azimuth ±5° when given).
  static bool matches(SeaAirForecast old, DateTime eventUtc, double lat, double lon, {double? azDeg});
  /// No data → due. Eager: older than 60 min or not matching → due.
  /// Lazy: due only when older than 3 h (a mismatch alone waits).
  static bool isDue(SeaAirForecast? old, {required DateTime now, required DateTime eventUtc,
      required double lat, required double lon, double? azDeg, required bool eager});
}
```

Same thresholds as the current stale expression in `_updateGreenFlash`; the distance check uses `Geodesy.sphericalM`.

**`green_flash_logic.dart`** (`_updateGreenFlash`, lines 157–178):
- Replace the stale expression with `refetch || SeaAirRefreshPolicy.isDue(old, now: DateTime.now(), eventUtc: evUtc, lat: ev.lat, lon: ev.lon, azDeg: ev.az, eager: SeaAirRefreshPolicy.eager(solarTabOpen: _appActive && _currentPage == _pgSun, eventUtc: evUtc, now: DateTime.now()))`.
- When no request is made: `sea = matches(old, …) ? old : null`, so old data for another event or place is never rated as current (only possible off the Solar tab, where the card isn't visible).
- `_gfSea` keeps the old copy, so the offline fallback still works.
- New `_gfOnSolarShown()`: if `SeaAirRefreshPolicy.isDue(_gfSea, …` with eventUtc from `_gfEventJd`, observer lat/lon, `eager: true)`, call `_updateGreenFlash(force: true)`; does nothing while `_gfEventJd` or the location is null. This fetches as soon as the tab opens, which the 30 min key throttle could otherwise block.
- File stays ≤ 250 lines (now 237, net ~+10); if over, move `_gfOnSolarShown` into a part file `green_flash/logic/green_flash_fetch_logic.dart`.

**`weather_page.dart`** (`_onPageShown`): add `if (page == _pgSun) _gfOnSolarShown();`.

The manual refresh button (`refetch: true`) still fetches immediately.

### 2. Sky-brightness cloud grid every 30 min
- **`cloud_service.dart`:** `static const Duration refreshAge = Duration(minutes: 30)` and `static const Duration retryGap = Duration(minutes: 10)`; new public `Future<CloudSnapshot?> saved(double lat, double lon) => _readCache(lat, lon);`.
- **`sky_screen_lifecycle_logic.dart`:**
  - Remove the 10 min `_cloudTimer`.
  - `_onTick` (every second) calls a new `_maybeRefreshCloudForAge()`: refresh when there's no grid or it's ≥ 30 min old, with ≥ 10 min between tries (a failed/offline fetch waits 10 min, as today).
  - `_init`: first load the saved grid (`saved()`, set while `_loadingCloud` is true so the tick doesn't race it); fetch only if it's missing or ≥ 30 min old, so reopening the screen doesn't cost 81 calls. The 100 km move rule (`_maybeRefreshCloudForMove`) is unchanged.
  - Update the comment "10 min cloud refresh" → 30 min.
- **`sky_brightness_state.dart`:** remove the `_cloudTimer` field and its cancel; add `DateTime? _lastCloudAgeTry`; on resume, use `CloudService.refreshAge` or rely on the existing `_onTick()` call there.

### Expected effect (walking, app open)
- Off the Solar tab, event > 4 h away: green flash 5 → ~1.7 calls/h; a typical hour ≈ 8 → ≈ 4.7 calls.
- On the Solar tab or near the event: unchanged.
- Sky-brightness screen: ~490 → ~160 calls/h; reopening within 30 min costs nothing.

### Verification
- New test `test/features/green_flash/sea_air_refresh_policy_test.dart`: null → due; eager: 61 min → due, 59 min → not due, mismatched event or a 12 km move → due; lazy: 2 h old → not due even when mismatched, 3 h 1 min → due; `eager()`: event in 3 h 59 min → true, 4 h 1 min → false, or true when `solarTabOpen`.
- Commands: `flutter analyze` (nothing beyond the 107 baseline), `flutter test test/core test/features`, `flutter build apk --debug`.
- On a device (logcat): off the Solar tab with sunset > 4 h away, no SeaAir requests for 3 h; opening the Solar tab fetches at once if data is > 60 min old; the sky-brightness screen shows one grid fetch on open, none on reopening within 30 min, then one every 30 min.
- Constraints: nothing committed; files ≤ 250 lines.

## Physics and geophysics additions (A all, B minus solar panels, C aurora)

### Context
Picked by the user from the suggestion list, with extra detail inside each option where useful:
- **A (all):** magnetic declination (WMM), air mass and extinction, solid-earth tide, local gravity, shadow and sundial tools.
- **B (all except solar-panel output):** refraction and ducting from real weather, astronomical observing score, sunset colour forecast, rainbow and halo predictor, heat stress (WBGT).
- **C (only):** aurora and geomagnetic activity.

**Placement (user's choice):** a new 5th tab, GEOPHYSICS, after Solar System, holding magnetic field, gravity, earth tide and aurora/space weather. Elsewhere:
- **Solar tab:** sun clock/shadow, air mass, refraction and ducting, sunset colour, rainbow/halo.
- **Weather tab:** heat stress.
- **Solar System tab:** observing score, plus planet magnitudes in the planet panel.
- **Lunar tab:** moon air mass and magnitude as seen.

### Exploration findings
- **Already done (reuse, don't duplicate):** refraction already uses real T/P/humidity/lapse (`_applyAirForecast` → `_physics.setAtmosphere`); the green-flash feature already covers sea-surface mirage and ducting. So "refraction from real weather" here means showing its effect: how far real refraction moves sunrise/sunset vs the standard atmosphere, plus a refractivity/ducting profile from pressure-level data.
- **Missing everywhere:** equation of time, airmass, planet magnitudes, gravity, tides, magnetic field, aurora, WBGT. Wet-bulb danger rows already exist in `AirMoistureCard`.
- **Ephemeris** (`lib/core/ephemeris`): synchronous after init, cheap, Android-only. `HorizontalPosition` has `decDeg`, `hourAngleDeg`, `geoDistanceKm`, `trueAltDeg`, `azimuthDeg`. So all new physics must be pure Dart taking positions as parameters (host-testable).
- **Weather plumbing:** `weather_polling_logic.dart` is 246 lines and `atmosphere_logic.dart` 249, so a new group mustn't grow them (refactor below). Air (10 variables) already has T2m, surface pressure, RH, T80m, cloud total/low/high and visibility.
- **Live probes (2026-12-10):**
  - The Forecast API returns `cloud_cover_mid`, `wind_speed_10m`, `wind_speed_250hPa`, `shortwave_radiation`, `temperature_`/`relative_humidity_925hPa`/`850hPa`.
  - The Air Quality API returns `aerosol_optical_depth`, `dust`.
  - Multi-coordinate requests (`latitude=a,b,c`) return a JSON list.
  - Working SWPC feeds (the old `products/solar-wind/*` paths now 404):

| Feed | What it gives |
|---|---|
| `products/noaa-planetary-k-index-forecast.json` | list of `{time_tag,kp,observed,noaa_scale}`; observed plus 3-day predicted |
| `json/planetary_k_index_1m.json` | `{time_tag,kp_index,estimated_kp,kp}` |
| `products/noaa-scales.json` | R/S/G scales now, plus probabilities for the next days |
| `products/summary/solar-wind-speed.json` | `[{proton_speed}]` |
| `products/summary/solar-wind-mag-field.json` | `[{bt,bz_gsm}]` |
| `json/geospace/geospace_dst_1_hour.json` | 6 KB, Dst |
| `json/ovation_aurora_latest.json` | 918 KB, `coordinates:[[lon0..359, lat−90..90, prob]]` |

- **WMM2025** coefficients and test values: official NOAA zip https://www.ncei.noaa.gov/sites/default/files/2024-12/WMM2025COF.zip (public domain), embedded as a Dart const table.

### 0. Shared plumbing
- **New tab:** `dashboard_constants.dart` adds `_pgGeo = 4` and 'GEOPHYSICS' to `_pageTitles`; `dashboard_scaffold._buildPage` adds `case _pgGeo → _buildGeophysicsPage()`. Dots and PageView already loop over `_pageTitles`.
- **New `WxGroup.sky`** (Forecast API, 10 variables = 1 call): `cloud_cover_mid`, `wind_speed_10m`, `wind_speed_250hPa`, `shortwave_radiation`, `temperature_925hPa`, `relative_humidity_925hPa`, `temperature_850hPa`, `relative_humidity_850hPa`, `showers`, `precipitation_probability`.
  - Required: `cloud_cover_mid`.
  - Level heights from the hypsometric equation using surface pressure and T from air (no geopotential needed).
  - Wanted whenever the app is in front and not in flight mode (feeds 4 tabs).
  - Due at 3 h old or a 10 km move (`skyAutoAge`, `skyMoveKm`): convective/upper-air fields are smooth and hourly data is PCHIP-interpolated.
  - Due together with air → merged: 20 variables = 2 calls.
  - Cache `wx_sky_cache[_tag].json`. Also update the `of`/`required`/`_cacheFile`/endpoint switches, the sites `_PlaceWx` typedef, park/restore and `_parkLateAnswer`.
- **UV group** (Air Quality API): add `aerosol_optical_depth`, `dust` → 4 variables, still 1 call; required unchanged. Feeds extinction, sunset colour and observing transparency.
- **Refactor to keep polling files ≤ 250 lines:** new dashboard part `weather/logic/wx_extra_groups_logic.dart` (extension `_WxExtraGroups`) with `_addExtraGroupsIfDue(groups, now, at, {manual, rainPage})` (storm + sky), `_extraNextDue(now)`, `_extraFails`, `_applyExtraAnswers(groups, r, loc)`. `storm_source_logic.dart` keeps its storm functions; the new part calls them. `weather_polling_logic.dart` / `atmosphere_logic.dart` replace storm-specific lines with these calls (net ≤ 0 lines).
- New `sky_source_logic.dart` mirrors storm: `_skyWanted`, `_applySkyAnswer`, keeping the nearby copy or falling back to the cache.
- `weather_runtime.dart`: add `sky`, `skyFromCache`, `skyFails`.
- **Shared card styling:** new public `lib/core/ui/info_line.dart` with `InfoLine(label, value, {sub})` (the planet panel's one-line FittedBox style) and `CardShell(title, {trailing, child})` (dark `0xFF1E293B` card, white10 border, letter-spaced header).
- **Shared painter helper:** new `lib/core/ui/hourly_strip_painter.dart`, a generic 24 h bar strip (values 0–1, colour callback, threshold ticks, `paintTimeAxis`). Generalises `LightningStripPainter`, which stays and delegates only if trivial.

### A. Offline physics (pure Dart, no network)

**A1. Magnetic field** (`lib/features/geomagnetic/`)
- `data/wmm2025_coefficients.dart`: const g/h/ġ/ḣ, n,m ≤ 12, epoch 2025.0, from the official COF.
- `logic/wmm_model.dart`: NOAA WMM technical-report algorithm (geodetic → geocentric spherical, Schmidt semi-normalised associated Legendre functions, time-adjusted coefficients). Returns X, Y, Z, H, F, D (declination), I (inclination) and annual change (ΔD/yr, ΔI/yr, ΔF/yr).
- `logic/geomagnetic_coords.dart`: centred-dipole pole from g10, g11, h11; observer's geomagnetic lat/lon; bearing and distance to the geomagnetic pole; approximate magnetic local time from the subsolar point.
- `models/magnetic_field.dart`.
- `presentation/widgets/magnetic_field_card.dart`: D as "11.6° E: magnetic north is 11.6° east of true north" with compass ↔ true conversion rules; sun and moon azimuth as compass bearings (az − D); I, H, F (nT), X/Y/Z; annual drift; geomagnetic latitude; "compass unreliable" warning when H < 6000 nT (WMM caution zone; blackout below 2000); validity note 2025.0–2030.0.

**A2. Local gravity and Earth figure** (`lib/features/gravity/`)
- `logic/normal_gravity.dart`: Somigliana normal gravity on the WGS84 ellipsoid; second-order free-air height correction (NIMA TR8350.2) using ellipsoid height; centrifugal acceleration ω²R cosφ; geocentric radius and latitude; rotation speed ω·R·cosφ; Coriolis parameter 2Ω sinφ; 1 m pendulum period.
- `gravity_card.dart`: g (m/s², 6 dp); difference from standard 9.80665 in mGal and %; latitude part vs height part; "a 70.000 kg mass on a 45°-calibrated scale reads …"; today's tidal Δg range (from A3); geoid undulation N and orthometric height (existing `_geoidUndulation`); distance to Earth's centre, ground speed from rotation, Coriolis f.

**A3. Solid-earth tide** (`lib/features/earth_tide/`)
- `logic/solid_tide_model.dart`: IERS 2010 step 1, degree 2 and 3, in-phase, Moon and Sun separately. Radial displacement with h₂ = 0.6078, l₂ = 0.0847, h₃ = 0.292, l₃ = 0.015; north/east displacement too. Gravity change Δg with gravimetric factor δ = 1.16 (µGal). Inputs per body: geocentric Dec, hour angle and distance (all in `HorizontalPosition`).
- `logic/tide_series.dart`: 48 h at 10 min steps from a position callback (eph or the existing Meeus fallback); next high and low, today's range; Moon vs Sun share; spring/neap indicator from Sun–Moon elongation.
- `earth_tide_card.dart` + `painters/tide_curve_painter.dart`: "Ground is +18.4 cm (up) now, rising"; N/E mm; Δg µGal; 48 h curve with now, highs and lows; Moon/Sun contributions; note that ocean tides aren't modelled.
- Recomputed every 10 min while the Geophysics tab is visible.

**A4. Air mass and extinction** (`lib/features/extinction/`)
- `logic/air_mass.dart`: Kasten–Young 1989 on apparent altitude, pressure-scaled to station pressure; null below −1°.
- `logic/extinction_model.dart`: V-band k = Rayleigh 0.1451 · p/1013.25 + ozone 0.016 + aerosol 1.086 · AOD₅₅₀ (from CAMS, else the Light Quality slider's `_aod550`). Also Δm = kX, transmitted %, per-component split, and blue (450 nm) vs red (650 nm) transmission for reddening.
- `logic/planet_magnitude.dart`: Mallama & Hilton 2018 V magnitudes. Phase angle from r, Δ and elongation; Saturn uses ring tilt from the geocentric ecliptic position (Meeus ch. 45 pole). Also illuminated fraction.
- **UI:** Solar tab `air_mass_card.dart` (Sun's X, dimming, transmitted %, component bars, reddening); Lunar tab LUNAR METRICS gains "Air mass" and "Mag seen (V)" (existing `MoonOrientation.apparentMagnitude` + kX); planet panel gets a new `_pair` row: MAG "−2.1 → −1.6 seen" and PHASE "93 % lit, α 21°". Solar System gets AOD/pressure via new optional `SolarSystemPage` params.

**A5. Sun clock, shadows, analemma** (`lib/features/sun_clock/`)
- `logic/solar_time.dart`: Meeus low-precision Sun (≈0.01°): equation of time, apparent and mean solar time, clock − solar time; equinoxes and solstices (Meeus ch. 27 with periodic terms, ~1 min accuracy); day length and change from yesterday; analemma points (sun alt/az at the same clock time daily for a year).
- `logic/shadow.dart`: shadow length and direction for an object height, and the length ratio; today's times when your shadow is shorter than your height (the high-UV "shadow rule", linked to the UV card).
- `sun_clock_card.dart`: EoT "+11 m 32 s (sundial fast)"; solar noon (existing `_lastJdNoon`) and solar time now; next equinox/solstice with countdown; day length ±; shadow now for a selectable height (1 m / 1.7 m / 10 m); shadow direction and compass bearing (with D from A1); shortest shadow today; the "shadow shorter than you" window.
- `painters/analemma_painter.dart`: a year analemma at the current clock hour with today marked, plus a small EoT-over-the-year curve.

### B. Weather-driven physics (sky group + air + UV aerosols)

**B1. Refraction and ducting** (`lib/features/refraction/`, Solar tab)
- `logic/refractivity.dart`: N = 77.6 P/T + 3.73e5 e/T² (ITU-R P.453) at three heights: surface (air T2m/RH/P), 925 and 850 hPa (sky), with hypsometric level heights. dN/dh per layer classed as sub-refractive (> 0), normal (0 to −79), super-refractive (−79 to −157) or ducting (≤ −157 N/km). k-factor, radio horizon and optical horizon for the eye height (green-flash eye choices). Near-surface 2 m → 80 m lapse class (existing `WxSnapshot.lapseKPerM`): super-adiabatic → inferior mirage; inversion → looming / superior mirage.
- `logic/refraction_shift.dart`: horizon refraction with real T/P vs the standard 34.5′ (existing `calculateRefraction` when available, else Bennett with a T/P factor); sunrise/sunset shift Δt = Δr / (dh/dt), dh/dt = 15°/h · cosφ cosδ sinH.
- `refraction_card.dart`: real refraction now; rise/set shift ("today's sunset is 38 s later than the almanac"); dN/dh profile table and class; next 24 h ducting hours on the hourly strip; mirage tendency; a pointer to the green-flash card for the sea-surface ray trace.

**B2. Astronomical observing score** (`lib/features/observing/`, top of Solar System tab)
- `logic/observing_model.dart`, hourly factors 0–1:
  - Cloud: 1 − weighted max(low, mid, high·0.6).
  - Transparency: AOD plus RH at 850 hPa.
  - Seeing (estimated arcsec and a 1–5 class): from the 250 hPa jet speed (main term), 10 m wind and the 925→850 lapse.
  - Darkness: sun < −18 gives 1, scaled through twilight, minus moon altitude × illumination.
  - Dew risk: T − Td, Td from Magnus with T and RH from air.
- `logic/observing_assessor.dart`: tonight dusk to dawn (sun/moon hourly from eph, ≈30 native calls); best 2 h window, hours ≥ 60, limiting factor.
- `observing_card.dart`: score now / tonight's best; hourly strip; factor lines (cloud, transparency, seeing "≈1.8″ (jet 140 km/h)", darkness, dew); caveat that seeing is a proxy.
- Dashboard part `observing_logic.dart` computes it when sky/air/uv change or every 10 min, passing it into `SolarSystemPage(observing: …)`.

**B3. Sunset/sunrise colour** (`lib/features/sunset_colour/`, Solar tab)
- `data/sunset_sky_service.dart`: one multi-coordinate Forecast request for `cloud_cover_low,mid,high` at 50, 150 and 300 km along the next event's azimuth (≈3 calls), points from `Geodesy.direct`. Only while the Solar tab is visible and the next sunrise/sunset is within 12 h; refreshed at 3 h old, after a 10 km move or when the event changes; held in memory.
- `logic/sunset_colour_model.dart`, heuristic 0–100 score:
  - Canvas: high/mid cloud overhead, best at 30–70 %.
  - Horizon gap: clear low/mid cloud toward the sun (the light path).
  - Low-cloud block at the observer.
  - Aerosol: moderate AOD 0.05–0.3 best; heavy haze mutes; dust tints.
  - Humidity penalty.
  - Output: label (Vivid / Good / Some colour / Muted / Grey) and reason text. Peak-colour window from the event to civil twilight (existing twilight ranges).
- `sunset_colour_card.dart`: next event, score, factor lines, a mini cross-section (observer → 300 km) of cloud layers, best viewing times.

**B4. Rainbow and halo** (`lib/features/sky_optics/`, Solar tab)
- `logic/optics_geometry.dart`:
  - Rainbows: primary 42° and secondary 51° around the antisolar point; top of bow = 42 − sun altitude; today's visible windows (sun altitude < 42° / < 51°); direction.
  - Halos: 22° and 46° halos; sun dogs at 22° plus the altitude-dependent offset (visible with sun < 60°); circumzenithal arc (sun 5–32°); circumhorizontal arc (sun > 58°); upper tangent arc.
  - Moonbow and moon halo: same geometry with the Moon (illumination > 50 %).
- `logic/optics_outlook.dart`, next 24 h likelihood: rainbow = geometry × shower/precipitation probability × sun visible (shortwave vs clear-sky estimate, low cloud); halo = cirrus (high 20–90 %) × low/mid not blocking.
- `rainbow_halo_card.dart` + `painters/sky_optics_painter.dart`: a small sky dome with the sun, antisolar point and arcs; lines like "Rainbow: possible 16:40–19:10 toward ESE, top 18°"; halo/sun-dog/CZA lines; best times.

**B5. Heat stress** (`lib/features/heat_stress/`, Weather tab after the air-moisture card)
- `logic/wbgt_model.dart`: outdoor WBGT = 0.7 Tnw + 0.2 Tg + 0.1 Ta.
  - Inputs: T and RH (air), 10 m wind scaled to 2 m, shortwave radiation (sky), sun zenith.
  - Tg: Dimiceli et al. 2011 explicit globe temperature, direct/diffuse split from shortwave vs clear-sky.
  - Tnw: Stull wet-bulb plus the Hunter–Minyard radiation/wind adjustment.
  - Sun and shade (S = 0) values.
- `logic/thermal_indices.dart`: NWS heat index (Rothfusz + adjustments), humidex, wind chill (Environment Canada, when T ≤ 10 °C and wind > 4.8 km/h).
- `heat_stress_card.dart`: WBGT sun and shade with flag category (< 27.8 green, 27.8–29.4 yellow, 29.4–31.1 red, 31.1–32.2 very high, > 32.2 black) and activity guidance; 24 h strip and peak time; heat index, humidex, wind chill; note that it's a model estimate.

### C. Aurora and space weather (`lib/features/aurora/`, Geophysics tab)
- **`data/swpc_service.dart`:** small feeds (Kp forecast, 1-min Kp, scales, wind speed, mag field, Dst) fetched in parallel; headers use `kHttpUserAgent`, 10 s timeout. OVATION fetched separately and parsed in `Isolate.run` (`data/ovation_parser.dart`), keeping only the observer's cell and cells within ~1200 km poleward. Disk cache `space_weather_cache.json` (written via tmp file then renamed) shows the last data with its age offline.
- **When:** only while the Geophysics tab is visible, the app is in front and flight mode is off; small feeds every 15 min (they update each minute); OVATION every 30 min; manual refresh with a 5 min cooldown; backoff like the weather requests. Dashboard part `aurora_polling_logic.dart`.
- **`logic/aurora_assessor.dart`:**
  - Overhead probability: the OVATION cell.
  - On the horizon: max over cells visible from here (aurora at ~110–300 km is visible up to ~1000 km away, using each cell's elevation angle).
  - Kp needed here, from geomagnetic latitude (A1) via the oval-edge relation.
  - Direction to look: bearing to the geomagnetic pole (south in the southern hemisphere).
  - "Can you see it now" = aurora × darkness (sun < −12°) × clear sky (air cloud cover) × moon penalty.
  - Best hours tonight from the Kp forecast.
- **`aurora_card.dart`:** chance overhead and on the horizon, direction, Kp now (1-min estimate), Kp needed here, visibility factors.
- **`space_weather_card.dart` + `painters/kp_forecast_painter.dart`:** G/S/R scales now and next 3 days' probabilities; Kp 3-day bar chart with a "your threshold" line; solar wind speed, Bt, Bz (south = favourable), Dst; impacts in plain words: GPS accuracy degradation at G3+ (matters for this app's position) and HF radio blackout from R.

### Geophysics tab
- Dashboard part `lib/features/geophysics/presentation/geophysics_page.dart`, `_buildGeophysicsPage()`. Card order: aurora, space weather, magnetic field, earth tide, gravity.
- `logic/geophysics_logic.dart` (part): recomputes magnetic and gravity values on a > 1 km move or site change; recomputes the tide every 10 min; starts/stops aurora polling in `_onPageShown`.

### Constraints and order of work
- Files ≤ ~250 lines; models, logic, data and widgets in separate files; a barrel per feature; dashboard hooks via part + extension; no existing logic removed; nothing committed.
- Order: plumbing → A1–A5 → B1–B5 → C, running `flutter analyze` and the tests after each step.

### Verification
- **Unit tests** (`test/features/<feature>/…`):
  - WMM: all official WMM2025_TestValues points; D and I within 0.01°, F within 1 nT.
  - Gravity: equator 9.7803253359, pole 9.8321849378; free-air gradient ≈ −0.3086 mGal/m.
  - Tide: Moon at the zenith at mean distance → radial ≈ +0.6078 × 0.358 m ≈ +21.8 cm, and ≈ −11 cm at 90°; Δg ≈ −110 µGal at the sub-lunar point.
  - Solar time: EoT on 2026-02-11 ≈ −14.2 min and 2026-11-03 ≈ +16.4 min; 2026 March equinox and June solstice within 2 min of published times; analemma closes after a year.
  - Air mass: X(90°) = 1, X(0°) ≈ 38.1; Δm = kX.
  - Planet magnitudes: Venus ≈ −4.4 near greatest elongation; Jupiter ≈ −2.9 at opposition; Saturn's rings brighten it.
  - Refractivity: standard atmosphere ≈ −40 N/km (normal); a strong moist inversion → ducting.
  - Optics: rainbow top = 42 − sun altitude; window ends at sun altitude 42°.
  - WBGT: shade ≤ sun; rises with T, RH and radiation, falls with wind; spot-checked against published values to ~±1 °C.
  - Heat index: matches NWS table points.
  - Observing and sunset colour: monotonic in each factor.
  - Aurora: OVATION fixture parse; visible-cell maximum; hemisphere direction; Kp threshold.
  - Plumbing: sky + air due together → 2 calls / 20 variables, sky alone → 10; uv group has 4 variables; forecast groups stay disjoint; sky policy 3 h / 10 km.
- **Commands:** `flutter analyze` (no new issues beyond 107), `flutter test test/core test/features`, `flutter build apk --debug`.
- **On a device:** 5 dots and a GEOPHYSICS tab; Melbourne declination ≈ +11.7° E; earth-tide curve swings ~±20–30 cm; aurora card fills (look south) and logcat shows SWPC requests only while that tab is open; the Solar tab shows the new cards; one merged air + sky request at start-up.

---

# Feature ideas (backlog)
Logged 9 Dec 2026. Ideas that build on the app's precise Sun/Moon positions, ray-traced refraction, live weather, maps and paths, roughly in order of fit.

**Big wins for a precision app**
- **Terrain-aware sunrise and sunset:** the horizon is currently flat sea level plus dip. With elevation data (free Copernicus or SRTM tiles, cached offline like map tiles), trace the real skyline in every direction and show when the Sun actually clears the mountain. In valleys or near hills that's often 10–40 min different, and few apps do it well.
- **Time slider ("what will it look like at…"):** scrub to any date and time to see Sun and Moon positions, light quality, sky darkness and the map's direction lines. The solvers already take any Julian Date, so it's mostly UI work.
- **Line-up planner for photographers:** pick a landmark on the street map; the app finds dates and times when the Sun or Moon rises or sets behind it from where you stand (geodesy distance/bearing + event azimuths + Moon altitude). The most-loved feature in apps like PhotoPills.

**Sky events**
- **Eclipses:** local circumstances for solar and lunar eclipses (contact times, coverage, Sun's altitude). DE442s makes accuracy excellent. Total solar eclipse on 2 August 2027 (Spain, North Africa, Middle East) makes this timely.
- **Milky Way and dark-sky planner:** when the galactic core is up during astronomical darkness with no Moon and low cloud, combined with the light-pollution level, as one "best night this week" score.
- **Meteor showers:** a calendar with each shower's peak, the radiant's altitude tonight and moonlight interference.
- **Satellite and ISS passes:** free CelesTrak orbit data and SGP4; the app can tell when a pass is sunlit and visible against a dark sky, which the sky model already supports.

**Unique to the refraction model**
- **Green flash and mirage chance:** the near-ground temperature gradient already feeds the ray tracer. Strong inversions over the sea make green flashes and distorted "Omega" sunsets more likely, so show a simple likelihood rating. Almost no app offers this.
- **Sunrise and sunset along a trip:** using the A-to-B path and an expected speed or arrival time, show where you'll be at sunset and when it happens there. Useful for drives, ferries and flights.

**Convenience**
- **Alerts:** e.g. "golden hour starts in 20 min", "moonrise in 10 min", "clear dark sky tonight". Needs careful background handling to avoid battery drain.
- **Home-screen widget:** next sunrise/sunset, Moon phase, UV index.
- **Calendar export:** the week's golden hours, moonrises or eclipses into the phone's calendar.
- **Year view:** day length through the year, the Sun's path diagram and the analemma (the Sun's yearly "figure of eight") for your location.

**Top three picks:** terrain-aware sunrise/sunset, the time slider and the line-up planner; together they'd make the app clearly stand out from general sky apps.

---

# Early development, Nov–Dec 2025

## Full 5-file progression at a glance
- **text/plain #1 → #2:** dead-code cleanup; restored live Solar Alt/Az cards to the UI.
- **text/plain #2 → `backup3.txt`:** added Almanac/Geometric modes, hardened `_solveEvent`, added millisecond precision, added Alt/Temp cards, introduced initial lunar physics calls.
- **`backup3.txt` → `backup4.txt`:** refactored into a 2-page PageView (SOLAR ASTROMETRY / LUNAR ASTROMETRY), added Moon UI + compass directions, upgraded Moon math to 60/28/39-term ELP-2000-82, passed real Sun RA/Dec, and stubbed `_calculateLunarEvents` / `_refineMoonEvent`.
- **`backup4.txt` → `backup5.txt`:** fixed compile/logic bugs in `_calcGeocentricMoonPosition` (`jdTT` → `jd`), `_refineMoonEvent` (`midUTC`/`mid`, variable shadowing, Almanac overrides, Geometric toggle) and `_calculateLunarEvents` (closing brace, Almanac overrides), leaving only the moonrise/moonset horizon-crossing loop unfinished.

## 20 Dec 2025
Transformed the app from a Sun-only dashboard with stubbed Moon state into a two-page Solar/Lunar astrometry app with a full ELP-2000-82 lunar model.

### Phase 1: `backup3.txt` → `backup4.txt`

**Significant additions**
- **Two-page swipeable UI (PageView):**
  - Activated `_pageController` and `_currentPage` (declared but unused in `backup3.txt`).
  - Extracted LATITUDE, LONGITUDE, ALTITUDE, PRESSURE, TEMP into a persistent `_buildSharedHeader()`.
  - Added animated page indicator dots (`_buildDot`).
  - Split the body into `_buildSunPage()` (page 0) and a new `_buildMoonPage()` (page 1).
- **Lunar page UI (`_buildMoonPage`):**
  - Moon azimuth/altitude cards with 16-point compass directions.
  - Illumination card (percentage, `LinearProgressIndicator`, phase angle).
  - Lunar Metrics card (`_buildMetricRow`): lunar distance and atmospheric refraction ("N/A (Below Horizon)" when altitude < −2.0°).
  - Moonrise/moonset card (`_buildTimeColumn`) wired to new `DateTime? _moonRiseTime` and `_moonSetTime`.
- **Compass helper:** `_getCardinalDirection(double? azimuth)`; `_buildSmallCard` gained an optional `subValue` to show the bearing in cyan.
- **Real Sun coordinates for lunar physics:** `_calcHighPrecisionSunPosition` now returns `'ra': raDeg`; `_calcRealTimeSolarState` passes the actual `sunRA`, `sunDec`, `sunDist` into `_physics.getLunarData(...)` instead of hard-coded 0.0 placeholders.
- **High-precision lunar ephemeris (`_calcGeocentricMoonPosition`):**
  - Moved out of `_solveEvent` (in `backup3.txt` it was mistakenly nested just before `return t;`, breaking class-level visibility).
  - Upgraded from a basic 6/4/4-term Meeus truncation to a 60/28/39-term ELP-2000-82 (Meeus ch. 47) model.
  - Added T², T³, T⁴ secular terms, Earth eccentricity scaling (E) and a `_normalize(double v)` angle-wrapping helper.
- **Lunar rise/set framework (incomplete/stubbed):**
  - Added `_calculateLunarEvents()` (called at the end of `_runSunsetSolver()`) and `_refineMoonEvent(jdMin, jdMax, findingRise)`.
  - Added an `if (mounted)` guard and `moonData.length >= 6` check (replacing `moonData[0] != 0.0`) in `_calcRealTimeSolarState`.
  - Added `_calcRealTimeSolarState()` to the offline fallback catch block in `_fetchAtmosphereData`.

**Regressions introduced**
- **Broken lunar event methods:**
  - `_calcGeocentricMoonPosition` referenced undefined `jdTT` instead of its parameter `jd`.
  - `_calculateLunarEvents` was missing a closing `}`, had placeholder comments instead of horizon-crossing detection (so `riseJD`/`setJD` were never assigned), and ignored the Almanac-mode `p`, `temp`, `alt` overrides when calling `_physics.getLunarData`.
  - `_refineMoonEvent` referenced undefined `mid` (instead of `midUTC`), shadowed `alt` with `double alt = data[0]`, and also ignored the Almanac overrides.
- **Removed UI text:** subtitles of the "Match Standard Almanac (Google)" and "Geometric Mode (No Atmosphere)" `SwitchListTile`s; titles shortened to "Match Almanac" and "Geometric Mode".

**Minor changes**
- AppBar title changed from static "Astrometry Data" to dynamic "SOLAR ASTROMETRY" / "LUNAR ASTROMETRY".
- Header pressure formatting `toStringAsFixed(2)` → `toStringAsFixed(1)`.
- SOLAR AZIMUTH and SOLAR ALTITUDE cards moved from the header into `_buildSunPage()`.

### Phase 2: `backup4.txt` → `backup5.txt`
Bug fixes and cleanup of the broken lunar methods only; no UI changes.

**Fixes**
- **`_calcGeocentricMoonPosition`:** undefined `jdTT` replaced with `jd` (`double T = (jd - 2451545.0) / 36525.0;`).
- **`_refineMoonEvent`:**
  - `midUTC` renamed to `mid` so `high = mid` / `low = mid` compile.
  - `double alt = data[0]` renamed to `double currentAlt = data[0]` (no shadowing).
  - Passes the Almanac-aware `alt`, `p`, `temp` into `_physics.getLunarData(...)` instead of raw `_locationData` / `_atmData` values.
  - Geometric mode support (`if (_showGeometric) { targetAlt = 0.0; }`).
- **`_calculateLunarEvents` (partial):** passes Almanac-aware `alt`, `p`, `temp`; missing closing `}` added.

**Still unfinished:** `_calculateLunarEvents` still has placeholder comments (`// ... rest of loop ...`, `// ... rest of loop (check rise/set) ...`) with no rise/set crossing detection or call to `_refineMoonEvent`, and `setState(...)` sits inside the `for` loop. So `_moonRiseTime` and `_moonSetTime` stay null (`--:--:--`).

**Minor changes**
- `_refineMoonEvent` iterations reduced from 25 back to 20 (matching its comment).
- Inlined temporaries (`dM`, `mM`, `mpM`, `fM`, `arg`) in the `sumL`, `sumB`, `sumR` loops of `_calcGeocentricMoonPosition`.
- Condensed comments there (added `// Fixes the 4-minute lag by accounting for Solar Evection and Variation`, removed some inline comments).

## 19 Dec 2025

### text/plain #1 → #2
**Significant changes**
- **Live solar position in the UI:** a second header row shows CURRENT ALT (`_currentAltitude`) and CURRENT AZ (`_currentAzimuth`) to 2 dp. In file #1 these were computed every second by `_clockTimer` but never rendered.
- **Removed the unused legacy solver** `_solveNewtonRaphsonSunset(...)`, superseded by `_solveEvent(...)`.

**Cleanup**
- Duplicates removed: second `_physics = PhysicsEngine();` in `initState()`; duplicate `@override` above `Widget build(BuildContext context)`.
- Unused UI helpers removed: `_buildDataCard(...)` and `_buildTimeColumn(...)` (the latter re-introduced in `backup4.txt` for moonrise/moonset).
- Reorganisation and comments:
  - `_fmt` and `_getColorFromLabel` moved into `// --- UI HELPERS ---`.
  - `_degToRad`, `_radToDeg`, `_calcJulianDate`, `_julianToDateTime`, `_calcTopocentricPosition`, `_calcHighPrecisionSunPosition` grouped under `// --- MATHEMATICAL HELPERS ---`.
  - Long comments stripped from `_runSunsetSolver`, `_calcJulianDate`, `_calcTopocentricPosition`, `_calcHighPrecisionSunPosition` and `build()`; notes added that `_currentAltitude`/`_currentAzimuth` were wired back into the UI.

### text/plain #2 → `backup3.txt`
**Significant additions**
- **Almanac and Geometric modes:**
  - `_useAlmanacMode` and `_showGeometric` booleans with two `SwitchListTile` toggles.
  - Almanac mode forces sea-level standard conditions (alt = 0.0, p = 1013.25, temp = 15.0).
  - Geometric mode (and deep twilight < −2.0°) bypasses C++ refraction and solves for the Sun's centre (0.0°) instead of the upper limb.
- **Upgraded `_solveEvent`:**
  - Max iterations 15 → 20; tolerance 0.0005 → 0.000005.
  - Offline defaults (1013.25 hPa, 15.0 °C); step `dt` clamped to [−0.2, 0.2]; roots constrained to `[jdStart - 0.25, jdStart + 0.25]` (null if out of bounds or near-zero derivative).
  - `_runSunsetSolver` null-checks results instead of force-unwrapping (`!`).
- **Initial lunar physics:**
  - Added `_moonAltitude`, `_moonAzimuth`, `_moonDistance`, `_moonPhase`, `_moonPhaseAngle`, `_moonRefraction`, plus unused PageController state (`_pageController`, `_currentPage`).
  - `_calcRealTimeSolarState` calls `_physics.getLunarData(...)` via a basic Meeus/ELP `_calcGeocentricMoonPosition` (accidentally nested inside `_solveEvent`, and passing 0.0, 0.0 placeholders for Sun RA/Dec).
- **Sub-second precision:** `_julianToDateTime` computes milliseconds.
- **Reactive weather refresh:** `_fetchAtmosphereData` re-runs `_runSunsetSolver()` on API success and offline fallback.
- **Expanded sensor header:** ALTITUDE (m) and TEMP (°C) cards.

**Minor changes**
- CURRENT AZ / CURRENT ALT renamed SOLAR AZIMUTH / SOLAR ALTITUDE, precision 2 → 4 dp.
- Lat/lon precision 5 → 6 dp; pressure 0 → 2 dp.
- AppBar title "MULTI-SPECTRAL ASTROMETRY" → "Astrometry Data".
- Status strings: "High Precision Multi-Spectral Solution" → "Multi-Spectral Solution Active"; "Offline Spectral Est." → "Offline Mode".

## 13 Dec 2025
Added sunrise/sunset for colour wavelengths, and an option to switch between almanac and ray-tracing modes.

## 10 Dec 2025
Added sunrise and sunset.

## 25 Nov 2025
Added permissions to read latitude, longitude, altitude, local pressure and local temperature.
