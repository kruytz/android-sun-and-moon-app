# android-sun-and-moon-app
this app is meant for android. there is no support for ios devices.
link to apk app install (all versions are arms64, v8a): https://drive.google.com/drive/folders/1ugfMK5OrZvX2FVgObIyZA65FLIzv0U8C



# DEC 2026:reviewing integration of real-world, updated, light pollution data into the map


---
# 9 DEC 2026:
The lightning chance is built and sits on the Weather tab, right under the precipitation card. Analysis shows nothing new (107 issues, as before), all 85 tests pass, and the debug APK builds. I haven't tried it on a phone yet.

**When the data is fetched**
- A new 6-variable request: CAPE, CIN, lifted index (LI), and vertical velocity at three heights (850, 700 and 500 hPa).
- **Only while the Weather tab is showing**, the app is open and flight mode is off, same as rain.
- **Every 3 h, or after you move 10 km.** CIN and LI come only from the GFS model, which updates every 6 h, and these values change little over short distances. Fetching every 90 min like rain would mostly return the same numbers.
- **Combined with rain when both are due:** one request of 16 variables, about 1.6 Open-Meteo calls instead of 2. Otherwise rain on its own still costs 1 call.
- The Weather tab's refresh button includes it (at most once per 15 min). If the app is offline it uses the copy saved within 100 km. Each saved city keeps its own copy.

**How the chance is calculated** ([lightning_model.dart](lib/features/weather/logic/lightning_model.dart))
It multiplies three factors, each from 0 to 1. This is the usual "ingredients" approach to thunderstorms: unstable air, nothing holding it down, and something lifting it.
- **Instability (I):** from CAPE and LI together. CAPE of 500 J/kg gives 0.5 and 1000 gives 0.8; LI of −2 gives 0.5 and −4 gives 0.84.
- **Cap (C):** how strongly CIN holds the air down. CIN of 100 J/kg halves the chance; 200 cuts it to a fifth.
- **Lift (L):** the strongest upward motion of the three heights. It never drops below 0.3, because daytime heating can start storms the model can't see.
- **Chance = I × C × L**, capped at 95 %.

I checked the data live first:
- Positive vertical velocity means rising air: at Darwin it lines up with the rainy hour.
- CIN comes back as a positive number.
- **Melbourne now:** stable air, so the chance is about 0 %.
- **Darwin:** roughly 45–90 % hour to hour, depending on lift.

**What the card shows** ([lightning_card.dart](lib/features/weather/presentation/widgets/lightning_card.dart))
- The chance now, in % with its class colour, and what is holding it down, e.g. "capped (CIN 180 J/kg)" or "stable (LI +6.1)".
- CAPE, CIN, LI and the upward motion, one line each with the detail on the right.
- A 24-hour bar strip with lines at 15 % and 40 %.
- The peak and its time, the hours at or above 15 % and 40 %, and when it first reaches 40 %.
- A 24-hour "chance of any" figure. This is an upper limit, since neighbouring hours aren't independent.
- The time of the CAPE maximum.

**Caveat:** this is a rule of thumb, not a forecast checked against real lightning detection. The thresholds are standard forecasting ones, but the percentages aren't calibrated, and the card says so. At places like Darwin, where storms happen almost daily, the hourly values are on the high side.

Nothing is committed. [1430]
---
All three edits are in. Analysis is clean (107 issues, one fewer than before, none new), all 77 tests pass, and the debug APK builds. I haven't checked the new layouts on a phone yet.

**1. UV on the Weather tab**
- The UV card is now at the top of the Weather tab, with the rain cards below it. The card itself is unchanged, including its notes for flight mode and eclipses. It now lives in [uv_section.dart](lib/features/uv/presentation/uv_section.dart).
- The UV card and the rain cards each keep their own refresh button.
- In flight mode the Weather tab still shows the UV card, followed by the "rain paused" message.
- The Solar tab now starts with the azimuth/altitude row.

**2. Tab order**
- The tabs are now **Weather → Solar → Lunar → Solar System**. I kept Solar System last because your order only listed three of the four tabs.
- The order is set in one place, [dashboard_constants.dart](lib/features/dashboard/state/dashboard_constants.dart), and the pages, titles, dots and rain polling all follow it.
- Because Weather is now the first tab, rain data is fetched at launch together with the air data, in one request. Before, it was only fetched when you swiped to Weather. It still stops refreshing when you leave the tab.

**3. Planet selection** ([planet_select_menu.dart](lib/features/solar_system/presentation/widgets/planet_select_menu.dart), [planet_panel.dart](lib/features/solar_system/presentation/widgets/planet_panel.dart))
- **Menu:** tap "PLANETS ▾" to tick planets on and off. The menu stays open while you tick, and has All and None. The bar shows a coloured dot for each selected planet and a count (e.g. 3/7).
- **Saved:** your selection is kept after a restart. All seven are shown the first time.
- **Compact panel:** the selected planets share one card, in order from the Sun. Each value is on one line with its detail on the right, for example `RISE 05:12:33  ESE 112.3°`, `ELONG 45.12°  angular distance from Sun`, `DIST 1.2345 AU  light-time 10.32 min`. Lines shrink slightly rather than wrap if space is tight.
- **Same data:** every value and its precision is unchanged, and the Yallop table below still covers all the planets.

Each planet takes about 9 short lines, so roughly 3 or 4 selected planets fit on screen without scrolling. With all 7 selected you'll still need to scroll.

Nothing is committed.
[1420 hr]
--
Both kinds of UV now come from Open-Meteo, and they come from a better model. The app now takes UV from the **Air Quality API**, which runs on CAMS (the Copernicus Atmosphere Monitoring Service), instead of from the Forecast API. That gives both the cloud-affected UV (`uv_index`) and the clear-sky UV (`uv_index_clear_sky`).

**Why it showed 8.2:** the Forecast API's UV comes from only one model, GFS; the other models return nothing. For Melbourne today GFS gave a clear-sky peak of only 9.3, at 14:00, which is about 45 minutes after solar noon. Its values are also averages over the preceding hour. CAMS gives a clear-sky peak of 12.25 at 13:00 (12.45 tomorrow). That matches the 12.3 you saw and the time of solar noon.

**What changed**
- **Separate UV request:** UV is fetched on its own, 2 variables, at most every 3 h or after you move 10 km. That's roughly 8 extra light calls a day while the app is open. If air and UV are both due, they go out as 2 requests to the 2 APIs.
- **Curve fitting:** CAMS values are snapshots at each hour, not hourly averages, so the curve is drawn through the hourly points ([pchip.dart](lib/core/math/pchip.dart) gained an exact integral for the daily dose).
- **What follows CAMS:** the gauge, the readout, the day chart, the dose figures and the ozone estimate.
- **Readout:** the bar reads "MODEL 13:00" when the value is from CAMS, or "HOURLY BAR (13–14h)" when it is the GFS average.
- **Fallback:** if CAMS has no data for now (offline, or the request failed), the old GFS values are used. The footer then says so and notes that GFS tends to read low.
- **Footer:** it names the UV source and when it was last updated, plus the attribution line CAMS requires.
- **Saved cities:** each city keeps its own copy of the UV data in memory and on disk.

The source choice is in [wx_snapshot.dart](lib/features/weather/models/wx_snapshot.dart), and the UV request handling is in [uv_source_logic.dart](lib/features/weather/logic/uv_source_logic.dart). New tests are in [cams_uv_test.dart](test/features/weather/cams_uv_test.dart), and a few were added to [weather_test.dart](test/features/weather/weather_test.dart).

**Checks:**
- `flutter analyze` shows no new issues (the same 108 as before, including 4 old warnings).
- All 75 tests in `test/core` and `test/features` pass.
- The debug APK builds.

I haven't tried it on a phone yet. To check it, add Melbourne as a city: the clear-sky UV should be about 12 around 13:00 local time. The footer should show the CAMS line, and logcat should show one "2 vars [uv]" request that doesn't repeat for 3 h.

Neither model is a measurement. CAMS can still differ from the reading you checked under patchy cloud, because it uses forecast clouds on a grid about 45 km wide.

Nothing is committed.
---
The cities feature is in: a city button to the right of the flight-mode button that lets you view the app from up to 3 saved coordinates. All 67 unit tests pass (12 new), the analyzer reports nothing new, and the debug APK builds. I haven't run it on a phone, so the actual switching (GPS, weather, sunrise/sunset following the city) is untested; the unit tests only cover the coordinate parsing, saved list, city clock and weather timing.

**Using it**
- The dropdown lists "My location (live GPS)", your saved cities with coordinates and height (a tick marks the active one), "Add coordinates…" (shows "N of 3 used" and is greyed out at 3) and "Edit or remove…".
- **Coordinate entry:**
  - accepts decimal (`35.6812`, `-0.1278`, `35,6812`), hemisphere letters (`35.68 N`, `W 0.1278`) and degrees-minutes-seconds (`35°40'52"N`, `35 40 52 N`);
  - pasting `35.68, 139.77` into the latitude box fills both boxes;
  - "Use my live position" pre-fills the fields;
  - unit letters like `52s` aren't accepted, because a lowercase `s` would be read as South.
- **Height:** leave it blank and it's looked up once online and saved with the city. Offline, it uses 0 m for now and looks it up the next time you select the city with a connection.
- A new city is selected straight away. Editing the selected city's coordinates applies the change at once and discards its old weather.

**While a city is selected**
- Everything is computed as if you stood there: sun, moon, sunrise/sunset, UV, rain, terrain, eclipses, green flash, sky darkness and the street map. The latitude, longitude and altitude boxes show the city.
- A strip in the header shows:
  - the city's name;
  - its local time and UTC offset, taken from the weather answer (or estimated from longitude, marked "≈", before the first answer);
  - how far your clock is from it;
  - its distance and compass direction from you;
  - a "Live" button.

  Event times stay in your phone's time zone.
- The flight button is greyed out and the barometer is ignored, because both belong to your real position.
- GPS keeps running every 10 s / 50 m in the background, so switching back to live is instant.

**Update rates for a city**
| | Live | City |
|---|---|---|
| Live sun/moon readouts | every 1 s | every 5 s |
| Weather auto-refresh | 1.5 h or 2.5 km moved | 3 h, no distance trigger |
| Manual weather refresh | 15 min cooldown | same |
| Sunrise/sunset recalculation | on moves, weather change, new day | on selecting the city, weather change, new day |

**Saving and weather**
- The city list is kept between sessions; the app always starts on your live position.
- Each city's weather is saved in its own file, so it never overwrites your live copy. Switching back and forth reuses weather that is still fresh, and deleting a city deletes its saved weather.
- An answer that arrives after you've switched to another place is kept for that place but not applied.
- If location permission is denied, you can still pick a city and the app runs entirely from it.

**Files**
- **New feature:** [lib/features/sites/](lib/features/sites/) (model, storage, height lookup, coordinate parser, city clock, switching and editing logic, menu, editor dialog, manage sheet, header strip).
- **Weather:**
  - [wx_hourly_data.dart](lib/features/weather/models/wx_hourly_data.dart) keeps the time zone from the answer;
  - [wx_service.dart](lib/features/weather/data/wx_service.dart) and [wx_fetch_coordinator.dart](lib/features/weather/logic/wx_fetch_coordinator.dart) keep a separate saved copy and request per place;
  - [wx_refresh_policy.dart](lib/features/weather/logic/wx_refresh_policy.dart) adds the 3 h city refresh;
  - [weather_polling_logic.dart](lib/features/weather/logic/weather_polling_logic.dart) and [atmosphere_logic.dart](lib/features/weather/logic/atmosphere_logic.dart) use them.
- **Location and flight:** [position_stream_logic.dart](lib/features/location/logic/position_stream_logic.dart), [location_startup_logic.dart](lib/features/location/logic/location_startup_logic.dart), [barometer_logic.dart](lib/features/location/logic/barometer_logic.dart), [flight_air_logic.dart](lib/features/flight/logic/flight_air_logic.dart), [flight_mode_button.dart](lib/features/flight/presentation/flight_mode_button.dart).
- **Dashboard:** [dashboard_scaffold.dart](lib/features/dashboard/presentation/dashboard_scaffold.dart), [shared_header.dart](lib/features/dashboard/presentation/widgets/shared_header.dart), [dashboard_lifecycle_logic.dart](lib/features/dashboard/logic/dashboard_lifecycle_logic.dart), [dashboard_state.dart](lib/features/dashboard/state/dashboard_state.dart), [dashboard_screen.dart](lib/features/dashboard/presentation/dashboard_screen.dart).
- **Tests:** [sites_test.dart](test/features/sites/sites_test.dart); [weather_test.dart](test/features/weather/weather_test.dart) updated for the new save signature.

To check on a phone:
1. Add a far-away city such as Tokyo; the header strip should show UTC+9 once the weather arrives.
2. Switch back to live; that shouldn't trigger a new weather request.
3. Try a 4th city; it should be refused.
4. Delete the selected city; the app should return to live.
5. Restart; you should be back on live with the cities still listed.
---
The UV and rain charts now each have a time scrubber, ticks at regular intervals, and a block of figures computed from the forecast. All 55 unit tests pass (12 of them new), the analyzer reports nothing new, and the debug APK builds. I haven't run it on a phone yet.

**How the scrubber works (both charts)**
- Tap or drag on the chart to pick a time; it snaps to 5 minutes. Double-tap or the "Now" chip goes back to the current time.
- It covers 24 hours from the start of the current hour. A dashed line marks midnight, labelled with the day and date.
- The UV chart used to show today from midnight to midnight. In the evening it now shows tomorrow's UV.
- The big UV gauge stays on the live value; only the readout follows the scrubber.
- Dragging on a chart doesn't swipe the page; swiping anywhere else still does.

**UV readout at the chosen time**
- The three values you asked for, to 1 decimal place:
  - **Reading:** what the gauge would show then. This is the PCHIP value, forced to 0 when the Sun is below the horizon.
  - **PCHIP:** the smooth curve's value.
  - **Hourly bar:** Open-Meteo's average for that hour, labelled with the hour, e.g. "09–10h".
- Also: the clear-sky value, the share of UV getting through cloud, whether UV is rising or falling (per hour), and the Sun's altitude.

**Rain readout at the chosen time**
- What's falling and how hard, e.g. "Heavy showers (downpour)".
- The rate in mm/h, that hour's total and its chance of rain.
- How much will fall between now and then (or has fallen since, for earlier times).
- The wet-bulb temperature (or the snowfall rate when snowing), and whether it points to rain, sleet or snow.

**Ticks**
- **Time axis:** a small tick every hour, a labelled tick and faint grid line every 3 hours.
- **Value axes:** round steps (1, 2, 2.5 or 5 × a power of 10).
- **Rain chart:** a chance-of-rain scale on the right at 0/25/50/75/100 %.
- **UV chart:** faint coloured lines where the colour bands change.

**Extra figures**
- **UV, for today (or tomorrow once today's UV is over):**
  - the day's sunburn dose in SED, against a clear sky, and how much is still to come;
  - the share of the clear-sky dose that gets through cloud;
  - the exact peak time and value, compared with solar noon and the Sun's highest altitude;
  - when UV is at 3+, 6+ and 8+, and for how long;
  - how wide the UV curve is at half its peak, and the time the dose is centred on.
- **Rain, over the 24 hours:**
  - the total, and how it splits into rain, showers and snow;
  - time spent wet, number of wet spells, and the longest dry window;
  - the peak rate and the average rate while it's raining;
  - the expected number of wet hours;
  - the chance of any rain, as a range from "hours fully linked" to "hours independent";
  - when the wet-bulb temperature crosses 0 °C, where snow and rain change over.
- **Geography:** the forecast point's distance and compass direction from you, its coordinates, the height the values are for compared with yours, and how far you've moved since the request.

The UV peak is often not exactly at solar noon, even under a clear sky. When the hours either side of noon have equal averages, the smooth curve peaks about 20 minutes either side of noon. That's how the curve behaves, not a bug, and the "peak vs solar noon" line will show it.

**Files**
- **Shared:**
  - [nice_ticks.dart](lib/core/math/nice_ticks.dart)
  - [chart_time_axis.dart](lib/core/ui/chart_time_axis.dart)
  - [time_scrub_area.dart](lib/core/ui/time_scrub_area.dart)
- **UV:**
  - [uv_day_analysis.dart](lib/features/uv/logic/uv_day_analysis.dart) and [uv_day_summary.dart](lib/features/uv/models/uv_day_summary.dart)
  - the chart, readout and stats parts under [lib/features/uv/presentation/](lib/features/uv/presentation/)
  - updated: [uv_curve_painter.dart](lib/features/uv/presentation/painters/uv_curve_painter.dart), [uv_meter_content.dart](lib/features/uv/presentation/widgets/uv_meter_content.dart), [wx_snapshot.dart](lib/features/weather/models/wx_snapshot.dart)
- **Rain:**
  - [precip_period_logic.dart](lib/features/weather/logic/precip_period_logic.dart) and [precip_period_stats.dart](lib/features/weather/models/precip_period_stats.dart)
  - [precip_scrub_readout.dart](lib/features/weather/presentation/widgets/precip_scrub_readout.dart) and [precip_stats_card.dart](lib/features/weather/presentation/widgets/precip_stats_card.dart)
  - updated: [precip_chart.dart](lib/features/weather/presentation/widgets/precip_chart.dart), [precip_chart_painter.dart](lib/features/weather/presentation/painters/precip_chart_painter.dart), [weather_page.dart](lib/features/weather/presentation/weather_page.dart)
- **Tests:**
  - [nice_ticks_test.dart](test/core/math/nice_ticks_test.dart)
  - [uv_day_analysis_test.dart](test/features/uv/uv_day_analysis_test.dart)
  - [precip_period_test.dart](test/features/weather/precip_period_test.dart)

On a phone, check that the readout rows fit on narrow screens and that the tick labels don't crowd each other.
---
I've added the fallback. When air requests fail, the app now keeps using the forecast it already has for refraction and rise/set times, instead of switching straight to the standard atmosphere. The analyzer shows nothing new, all 44 unit tests pass (including a new one for this), and the debug APK builds. I haven't tested it on a device yet.

**When it uses the held forecast**

The app switches to it at the same point it used to go offline: after 3 failed requests in a row, or on the first failure if it never had live data. It only uses a forecast that:
- is at most 6 hours old,
- was made within 25 km of where you are,
- still has temperature and pressure values for the current time.

It tries the forecast in memory first, then the saved copy on disk. That means a cold start with no connection now uses the saved forecast if it's recent enough, rather than the standard atmosphere.

**While it's held**
- The physics keeps updating from the forecast every 15 minutes, as it does when online.
- Requests keep retrying in the background, backing off up to every 5 minutes. The first good answer replaces the held forecast.
- If the forecast gets older than 6 hours, or you move more than 25 km away, the app falls back to the standard atmosphere and shows the normal offline indicators.

**What you'll see**
- An amber wifi-off icon in the app bar, with a tooltip like "using the forecast from 14:05 (2.3 h old)". It stays orange for the standard atmosphere.
- The status line reads "Offline: held forecast from HH:MM (N h old)". This replaces "No wavelength selected" and "No sunrise or sunset today" while it's held.
- The temperature and pressure source labels read "held forecast (offline)".
- The UV card shows its "saved HH:MM" note.

**Files changed**
- [wx_refresh_policy.dart](lib/features/weather/logic/wx_refresh_policy.dart): the 6 h / 25 km limits and the `canHold` check.
- [weather_runtime.dart](lib/features/weather/state/weather_runtime.dart): the `airHeld` flag.
- [atmosphere_logic.dart](lib/features/weather/logic/atmosphere_logic.dart): `_holdAirForecast` and `_goOffline` (the old offline path, moved), the expiry check, and the status label.
- Indicators: [dashboard_scaffold.dart](lib/features/dashboard/presentation/dashboard_scaffold.dart), [sunset_solver_logic.dart](lib/features/sun/logic/sunset_solver_logic.dart), [shared_header.dart](lib/features/dashboard/presentation/widgets/shared_header.dart), [barometer_logic.dart](lib/features/location/logic/barometer_logic.dart), [sun_page.dart](lib/features/sun/presentation/sun_page.dart).
- Tests: [weather_test.dart](test/features/weather/weather_test.dart).

To check it on a phone, turn on airplane mode after the app has fetched once. The amber icon should appear after about 45 seconds and the rise/set times shouldn't jump. Turning airplane mode off should clear the icon at the next retry.
---
The Weather page and the new request schedule are built. The debug APK builds, the analyzer shows no new errors or warnings, and all 43 core and feature unit tests pass, but I haven't run it on a phone yet.

**What changed in the Open-Meteo traffic**
- **Two requests of exactly 10 variables each**, so each counts as one Open-Meteo call:
  - **Air:** the existing 10 variables, now fetched as an hourly forecast instead of "current" values. It covers the app's physics (refraction, rise/set times), the UV meter and the sky readouts on every page.
  - **Rain:** dew point, apparent temperature, wet-bulb, vapour pressure deficit, precipitation probability, precipitation, rain, showers, snowfall and snow depth.
  - Temperature and humidity aren't requested a second time; the Weather page reads them from the air request.
- **Your thresholds, for both requests:**
  - an automatic update when the data is 1.5 hours old;
  - a 15-minute cooldown on manual refresh (both refresh buttons now show the wait in minutes);
  - an update after you move 2.5 km in any direction.
- **Only when needed:**
  - Air is fetched only while the app is open.
  - Rain is fetched only while the Weather page is on screen. Swiping back and forth within 1.5 hours costs nothing.
  - If both are due together, they go as one request, and a request already in progress is joined rather than sent again.
- **Between fetches**, the hourly values are interpolated with PCHIP, so temperature, pressure and the UV curve still change smoothly. The physics refreshes every 15 minutes with no network call.
- **Height changes no longer trigger a request.** Temperature and pressure are adjusted to your height locally, using the 6.5 K/km lapse rate and the hypsometric equation.
- **Result:** air requests drop from up to about 96 a day to about 16, plus moves and manual refreshes.
- **Unchanged:** flight mode keeps its 2-minute requests, because a 2.5 km rule would fire every ~11 seconds at cruise speed. It makes no rain requests. The green-flash feature's sea-air requests are also unchanged.

**The Weather page (4th swipe page)**
- **Precipitation:**
  - a one-line headline, e.g. "Light showers now · 1.2 mm/h (70 %) — easing by 15:00" or "Dry for the next 12 h";
  - the rate now and the chance, with a light / moderate / heavy / violent class;
  - the model's split into rain, showers and snow;
  - a rain/snow check from the wet-bulb temperature, and a freezing-rain warning;
  - expected totals for the next 1, 3, 6 and 12 hours, and when it starts or stops.
- **Next 24 h chart:**
  - bars for the hourly totals (snow in its own colour);
  - the PCHIP histospline line, whose area under each hour equals that hour's total exactly and which never goes negative;
  - the chance of precipitation.
- **Air moisture:** temperature, feels-like, humidity, dew point and how far the air is from saturation, wet-bulb with heat-stress warnings, vapour pressure deficit, and snow depth with its 12-hour change.
- **Offline:** it shows the saved forecast from within 100 km, labelled as saved.

**Things to know**
- **Sun page refresh button:** it now waits 15 minutes between presses instead of 15 seconds.
- **Missing values:** if Open-Meteo leaves out a rain variable for your location, that row shows "--". Only precipitation is required.
- **Phone checks:** each request writes an "Open-Meteo: N vars [air, rain]" line to the device log. Check one air request at start-up, one rain request when you first open the Weather page, and nothing more until 1.5 hours pass or you move 2.5 km.
- **Commits:** everything since the snapshot commit is still uncommitted.

**Files** (new unless marked):
- Core math:
  - `lib/core/math/hourly_point_curve.dart`
  - `lib/core/math/hourly_mean_curve.dart` (changed: adds window totals)
- Weather data and models:
  - `lib/features/weather/data/wx_variables.dart`
  - `lib/features/weather/data/wx_service.dart` (changed)
  - `lib/features/weather/models/wx_hourly_data.dart`
  - `lib/features/weather/models/precipitation_assessment.dart`
  - `lib/features/weather/models/wx_snapshot.dart` (changed)
- Weather logic:
  - `lib/features/weather/logic/wx_refresh_policy.dart`
  - `lib/features/weather/logic/wx_fetch_coordinator.dart`
  - `lib/features/weather/logic/air_height_correction.dart`
  - `lib/features/weather/logic/precipitation_assessment_logic.dart`
  - `lib/features/weather/logic/weather_polling_logic.dart` (changed)
  - `lib/features/weather/logic/atmosphere_logic.dart` (changed)
- Weather state: `lib/features/weather/state/weather_runtime.dart`
- Weather page and widgets:
  - `lib/features/weather/presentation/weather_page.dart`
  - `lib/features/weather/presentation/widgets/wx_refresh_bar.dart`
  - `lib/features/weather/presentation/widgets/precip_outlook_card.dart`
  - `lib/features/weather/presentation/widgets/precip_chart.dart`
  - `lib/features/weather/presentation/widgets/air_moisture_card.dart`
  - `lib/features/weather/presentation/painters/precip_chart_painter.dart`
- Changed wiring:
  - `lib/features/weather/weather.dart`
  - `lib/features/dashboard/presentation/dashboard_screen.dart`
  - `lib/features/dashboard/presentation/dashboard_scaffold.dart`
  - `lib/features/dashboard/state/dashboard_state.dart`
  - `lib/features/dashboard/state/dashboard_constants.dart`
  - `lib/features/dashboard/logic/dashboard_lifecycle_logic.dart`
  - `lib/features/uv/presentation/widgets/uv_meter_content.dart`
- Tests:
  - `test/core/math/hourly_curves_test.dart`
  - `test/features/weather/weather_test.dart`
  - `test/features/uv/uv_science_test.dart` (changed)
---
All six values are now on the Moon tab, and the drawing shows them. The debug APK builds with the new native function. I haven't run it on a phone yet.

**What the Moon tab shows**
- **Lunar metrics card:** apparent magnitude V and absolute magnitude H (+0.21). The apparent magnitude needs no internet, because it comes from the Sun–Moon–you geometry in the bundled ephemeris. So you always see it; only H is shown if the new native part is missing.
- **New "Lunar orientation" card:**
  - bright limb angle χ, plus where the lit edge points in your sky (e.g. "lit edge 35° left of straight up");
  - parallactic angle q;
  - axis position angle P, for your location and for the Earth's centre;
  - libration: optical, physical, total from the Earth's centre, and total from where you stand (this adds up to about 1° of daily wobble);
  - sub-solar point (latitude and longitude), colongitude, and the sunrise and sunset lines on the Moon.

**The drawing** replaces the old phase icon:
- The maria and bright craters are placed using the libration and P. The edge maria (Marginis, Smythii, Australe, Humboldtianum, Orientale) appear only when the libration tips them toward you.
- The dark side is drawn from the sub-solar point.
- The whole picture is turned by the parallactic angle so it matches how the Moon hangs in your sky. Tap it to switch to celestial north up.
- Markers: the bright limb (▲), P, celestial north, the zenith, the sub-solar point, the Moon's (0°, 0°) centre point, and the lunar equator and prime meridian.

**How it's calculated and checked**
- **Libration, P and the sub-solar point:** standard formulas (Meeus, *Astronomical Algorithms* ch. 53) fed with the app's DE442s positions. I checked them two ways in a desktop test:
  - They reproduce the book's worked example exactly (l = −1.23°, b = +4.20°, P = 15.08°).
  - Over 2024–2027 they agree with the IAU 2009 lunar rotation model, a completely separate method, to within 0.03°.
- **Bright limb χ:** matches the lit side of the drawing to within 0.005°.
- **Magnitude:** uses the USGS ROLO lunar model (Kieffer & Stone 2005, 553.8 nm band) rather than a simple brightness-versus-phase rule. It accounts for libration and which side is lit, so a first quarter comes out slightly brighter than a last quarter.
  - Full moon comes out at about −12.6 and a half moon at about −10.3, within 0.15 of the classical Allen phase formula.
  - The model only covers phases up to 97°. For thinner crescents it continues with Allen's formula from that point.
  - It doesn't dim the Moon during eclipses, and the page says so.
**Files** (new unless marked):
- Native:
  - `android/app/src/main/cpp/moon_orientation.cpp`
  - `android/app/src/main/cpp/CMakeLists.txt` (changed)
- Core FFI:
  - `lib/core/physics/physics_engine_moon.dart`
  - `lib/core/physics/physics_engine.dart` (changed)
  - `lib/core/physics/physics_engine_bindings.dart` (changed)
  - `lib/core/physics/physics_ffi_types.dart` (changed)
- Models and data:
  - `lib/features/moon/models/moon_orientation.dart`
  - `lib/features/moon/models/lunar_surface_feature.dart`
  - `lib/features/moon/data/lunar_surface_features.dart`
- Logic:
  - `lib/features/moon/logic/moon_disc_projection.dart`
  - `lib/features/moon/logic/moon_orientation_format.dart`
- Drawing and card:
  - `lib/features/moon/presentation/moon_disc/moon_disc_view.dart`
  - `lib/features/moon/presentation/moon_disc/moon_disc_painter.dart`
  - `lib/features/moon/presentation/moon_disc/moon_disc_markers.dart`
  - `lib/features/moon/presentation/moon_disc/moon_disc_legend.dart`
  - `lib/features/moon/presentation/moon_orientation_card.dart`
- Changed wiring:
  - `lib/features/moon/presentation/moon_page.dart`
  - `lib/features/moon/moon.dart`
  - `lib/features/dashboard/state/dashboard_state.dart`
  - `lib/features/sun/logic/solar_state_logic.dart`
- Tests: `test/features/moon/moon_disc_projection_test.dart`

---
Here are ideas that build on what your app already does (precise Sun and Moon positions, ray-traced refraction, live weather, maps and paths), roughly in order of how well they fit.

**Big wins for a precision app**

- **Terrain-aware sunrise and sunset.** Right now the horizon is flat sea level plus dip. If you load elevation data (free Copernicus or SRTM tiles, which you could cache offline the way you do map tiles), you can trace the real skyline in every direction. Then the app can show when the Sun actually clears the mountain, not just the theoretical horizon. In valleys or near hills that's often 10–40 minutes different, and few apps do it well.
- **Time slider ("what will it look like at…").** This is a scrubber to move to any date and time, so you can see Sun and Moon positions, light quality, sky darkness and the direction lines on the map at that moment. Your solvers already take any Julian Date, so it's mostly UI work.
- **Line-up planner for photographers.** Pick a landmark on the street map, and the app finds the dates and times when the Sun or Moon rises or sets behind it from where you stand. It would combine your geodesy (distance and bearing), the event azimuths and the Moon's altitude. It's the most-loved feature in apps like PhotoPills.

**Sky events**

- **Eclipses.** You could add local circumstances for solar and lunar eclipses: contact times, how much is covered, and the Sun's altitude during it. You already have DE442s, so the accuracy would be excellent. There's a total solar eclipse on 2 August 2027 (Spain, North Africa and the Middle East), which makes this timely.
- **Milky Way and dark-sky planner.** This would show when the galactic core is above the horizon during astronomical darkness, with no Moon and low cloud, combined with your light-pollution level. It gives one "best night this week" score.
- **Meteor showers.** A calendar with each shower's peak, the radiant's altitude tonight and how much moonlight will interfere.
- **Satellite and ISS passes.** You'd use free orbit data from CelesTrak and a standard orbit-prediction algorithm (SGP4). The app can also tell when a pass is sunlit and visible against a dark sky, which your sky model already supports.

**Features unique to your refraction model**

- **Green flash and mirage chance.** You already feed the near-ground temperature gradient into the ray tracer. Strong temperature inversions over the sea make green flashes and distorted "Omega" sunsets more likely, so you could show a simple likelihood rating. Almost no app offers this.
- **Sunrise and sunset along a trip.** Using your A-to-B path and an expected speed or arrival time, the app would show where you'll be at sunset and what time it will happen there. That's useful for drives, ferries and flights.

**Convenience**

- **Alerts.** Examples: "golden hour starts in 20 min", "moonrise in 10 min", and "clear dark sky tonight". These would need careful handling in the background so they don't drain the battery you just saved.
- **Home-screen widget.** Next sunrise or sunset, the Moon phase, and the UV index.
- **Calendar export.** Add the week's golden hours, moonrises or eclipses to the phone's calendar.
- **Year view.** Day length through the year, the Sun's path diagram, and the "figure of eight" the Sun traces over a year (the analemma) for your location.

If I had to pick three, I'd go with terrain-aware sunrise and sunset, the time slider and the line-up planner. Together they'd make the app clearly stand out from general sky apps. Tell me which one you'd like and I'll build it.




# 8 DEC 2026:
1. scheduled bug fixes for entire project before v2.0.1 release. (see below for all the identified bugs)
2. all OSM and updated light pollution additions are pushed back to accommodate the sheer number of bug fixes.
fix: + latitude, longitude altitude and pressure (in hpa) should use the devices measurement where possible and constantly update . only query data if the distance is significant enough to change other (weather variables), while adhering to the refresh in intervals of 15s. this value of this distance is for you to decide. ensure that the user's position is updated on the map at all times. i.e if the user is moving live, show that the position is being updated live. (this is if problem persists after fixing point 1) [0000 hrs] + add code: add an option for the user to choose any two pairs of latitude and longitude. for the first pair, the user can choose to enter a (lat, lon) of their own or use their current location. the second pair of (lat,lon) is for the user to enter manually. calculate the great circle distance (be mindful of the egm2008 grid. if any difficulties, calculate a precise estimate of the distance) between these to coordinates. this is a Path. then for every point along this Path, download a 500km radius for each position. add a vertical slider to manually slide along this Path to view the map in that area. the outcome is a map view of along an intended path of radius 500km. (v3.0.0) [0200 hrs]
3. fixed these bugs: this is an observation from user acceptance test:  GPS coordinates-latitude and longitude- altitude, pressure dont update constantly. the position in the map doesnt update either. the pasted  text is the rest of the context.5. add OSM map[0400 hrs]
4. completed integration of OSM (open street map) into map (reminder to get all types country borders)
5. declined implementation of truncation of pre-2020 entries for DE442.bsp to reduce data bloat and storage needed

6. identified bug fixes (v2.3.1):

1. Functional & Logic Bugs

1.1 Moonrise / Moonset binary search bracket mismatch (main.dart)

  - Location: _calculateLunarEvents and _refineMoonEvent
  - What happens:
    1.  The coarse hourly scan checks for sign crossings of lunarData[0] == 0.0
        (apparent centre altitude = 0^\circ), then calls _refineMoonEvent(tUTC
        - 1.1/24, tUTC + 0.1/24, ...)—giving only 6 minutes (0.1 h) after tUTC.
    2.  _refineMoonEvent solves for currentAlt == targetAlt, where targetAlt is
        -(sd + dip) (normal), -dip with refraction stripped (Geometric), or
        -(34'/60 + sd) with refraction stripped (Almanac).
    3.  In Geometric mode, true altitude reaches -dip after apparent altitude
        reaches 0^\circ (by ~0.57° of refraction). At mid-to-high latitudes or
        shallow lunar trajectories, the Moon takes more than 6 minutes to
        climb 0.57°, placing the root outside [tUTC - 1.1h, tUTC + 0.1h]. Binary
        search silently converges to the wrong endpoint tUTC + 0.1h.
    4.  The scan conditions prevAlt < 0 && currAlt >= 0 and prevAlt > 0 &&
        currAlt <= 0 will miss a moonset if currAlt == 0.0 exactly on an hour
        mark (prevAlt == 0.0 on the next iteration).
  - Fix: Evaluate the exact currentAlt - targetAlt function inside the hourly
    scan (or reuse findRiseSet from planet_events.dart with Body.moon), and
    bisect over [tPrev, tCurr] whenever the sign changes.

1.2 Solar solver: wrong calendar day near the Date Line & Newton-Raphson failures (main.dart)

  - Location: _runSunsetSolver and _solveEvent
  - What happens:
    1.  Wrong calendar date:
        DateTime utcNoon = DateTime.utc(now.year, now.month, now.day, 12, 0);
        DateTime solarTransitGuess =
            utcNoon.add(Duration(minutes: ((-lon / 15.0) * 60).round()));
        Where timezone offset differs sharply from lon / 15 near the
        International Date Line (e.g., UTC+13 / UTC+14 at negative longitudes
        like Samoa or Kiribati, or UTC+12 at -179°), adding (-lon / 15) to 12:00
        UTC on today's date lands on tomorrow's local date.
    2.  Newton-Raphson overshoot & truncation: _solveEvent ignores its isRising
        parameter, starts at mean 6 AM / 6 PM (jdNoon ± 0.25), and returns null
        if any step leaves [jdStart - 0.25, jdStart + 0.25].
          - At high latitudes in summer/winter, twilight (-12°, -18°) or
            sunrise/sunset occurs near solar midnight/noon where d(alt)/dt → 0;
            Newton-Raphson overshoots the window boundary and returns null even
            when a crossing exists.
          - jdNoon is mean solar noon, whereas the equation of time shifts true
            transit by up to \pm 16\text{ min}. In short polar-winter days, both
            sunrise and sunset can fall on the same side of mean noon, causing
            one event to be missed.
  - Fix: Anchor the day from local midnight [DateTime(now.year, now.month,
    now.day), +1 day] and replace Newton-Raphson in _solveEvent with a coarse
    scan + bisection (like planet_events.dart).

1.3 Daily events never update across local midnight (main.dart)

  - Location: _clockTimer callback and _runSunsetSolver
  - What happens: _runSunsetSolver() is only invoked at startup, when weather
    values change significantly (_lastAtmKey), or on UI toggles. If the app
    stays open across local midnight while offline or while weather parameters
    stay constant, sunrise/sunset, twilight, golden/blue hour, and
    moonrise/moonset remain stuck on yesterday's values.
  - Fix: Store the local date (year, month, day) when _runSunsetSolver() runs
    and re-run it inside _clockTimer whenever the local calendar day changes.

1.4 Golden/Blue hour updates silently dropped while solver is busy (main.dart)

  - Location: _updateGoldenBlue
  - What happens: if (_lightBusy || ...) return; exits immediately if an isolate
    solve (~1 s) is already running. If the user drags the aerosol/ozone sliders
    (onChangeEnd), toggles Match Almanac, or new weather arrives while
    _lightBusy == true, the new parameters are dropped and the boundaries remain
    stale.
  - Fix: Track a dirty/pending flag (or request generation counter) and re-run
    in finally if inputs changed while busy.

1.5 MoonPhases.cycleInfo fallback passes JD instead of lunation index k (moon_phases.dart)

  - Location: MoonPhases.cycleInfo (line 295)
  - What happens:
    final MoonPhaseEvent nn =
        nextNew ?? _make(0, ln.jdUtc + synodic, distKmAtTt);
    _make(q, k, ...) expects the lunation number k (~330), not a Julian Date
    (~2,461,000). If the fallback ever triggers, it computes a new moon ~200,000
    years in the future.
  - Fix: Replace ln.jdUtc + synodic with ((ln.jdUtc - _k0Jd) /
    synodic).roundToDouble() + 1.0.

1.6 Out-of-bounds read in EGM2008 geoid lookup (physics_common.cpp)

  - Location: calculate_geoid_offset (lines 176–201)
  - What happens: The grid has 4321 rows (0..4320) and 8641 columns (0..8640).
      - At lat == -90.0, r0 = 4320 and r1 = 4321, reading past EOF.
      - if (lon < 0.0) lon += 360.0; only wraps once and does not wrap lon
        >= 360.0 or clamp c1 = 8641, reading into the next row or past EOF.
      - fread(&val, sizeof(float), 1, file) ignores return value.
  - Fix: Normalize lon with fmod into [0, 360), clamp r0, r1 to [0, 4320], and
    wrap/clamp c0, c1 to [0, 8640].

1.7 Unclamped asin / acos inputs risk NaN (main.dart, physics_lunar.cpp)

  - Location:
      - main.dart: _solveEvent (math.asin(sinAlt)) and _calcTopocentricPosition
        (math.asin(sinAltGeo) and cosAz/sinAz dividing by cosAltGeo).
      - physics_lunar.cpp: asin(proj_zen / topo_dist) (line 77) and acos(dot /
        (mag_me * mag_ms)) (line 117).
  - What happens: Near the zenith (e.g., tropical latitudes like Singapore
    around the equinoxes) or near full/new phase, floating-point rounding can
    push arguments to ±1.0000000000000002, producing NaN (and in
    _calcTopocentricPosition, cosAltGeo == 0 causes 0.0 / 0.0 = NaN in azimuth).
  - Fix: Clamp all asin/acos inputs to [-1.0, 1.0] and guard cosAltGeo < 1e-12
    in _calcTopocentricPosition.

2. Concurrency & Numerical Stability

2.1 Data race on g_humidity and g_lapse across isolates (physics_common.cpp)

  - Location: g_humidity, g_lapse, set_refraction_atmosphere,
    calculate_refraction
  - What happens: physics_set_atmosphere writes plain double globals on the main
    Dart isolate while photographyBoundariesIsolate and SolarSystemPage's
    Isolate.run read them concurrently in calculate_refraction.
  - Fix: Change g_humidity and g_lapse to std::atomic<double> (with relaxed
    loads/stores).

2.2 Refraction fixed-point solver can oscillate under strong inversions (physics_common.cpp)

  - Location: calculate_refraction (lines 162–167)
  - What happens: set_refraction_atmosphere allows g_lapse down to -0.04 K/m
    (-40 K/km). For geo_alt_deg < 0 (dipped horizon) under a strong inversion,
    |dR/da| increases and undamped fixed-point iteration (a_new = g +
    bending_deg(pr, a)) can fail to converge or oscillate within 40 steps.
  - Fix: Add relaxation damping (0.5 * (a + a_new)) or fall back to bisection if
    the residual stops shrinking.

2.3 get_gast can return negative angles near 0^\circ (physics_common.cpp)

  - Location: get_gast (line 270)
  - What happens: gmst is normalized to [0, 360), then fmod(gmst + eq_eq, 360.0)
    is returned without checking < 0. If gmst is in [0, 0.005°) and eq_eq < 0,
    get_gast returns a slightly negative value.
  - Fix: Normalize the final fmod result with if (gast < 0) gast += 360.0;.

3. Minor Bugs, Edge Cases & Inconsistencies

1.  OSM population tag parsing inflates numbers (sky_brightness.dart,
    PlaceService._parse): replaceAll(RegExp(r'[^0-9]'), '') concatenates
    unrelated digits such as years/notes (e.g., "12,345 (2020)" becomes
    123452020). Extract the leading numeric token (e.g. RegExp(r'^[\d,.\s]+'))
    before stripping separators.
2.  Offline map coverage check fails over open ocean (offline_map.dart,
    OfflineMapService.load / OfflineMapData.coversRange): Empty (204/404) tiles
    write 0-byte files and are skipped in load(). If all tiles at a zoom level
    (e.g., zoom 14 over open water) have no coastline/borders/places,
    zooms.containsKey(z) is false, causing coversRange to return false and
    SkyBrightnessScreen to fall back to online Overpass requests repeatedly.
3.  Placeholder OSM User-Agent (sky_brightness.dart): kHttpUserAgent uses
    'PrecisionSunApp/1.0 (Android; Flutter; contact: you@example.com)'.
    Nominatim and Overpass policies require a real contact address and may
    throttle or block placeholder strings.
4.  Apparent vs. geometric solar altitude in daylight check (sky_brightness.dart
    & main.dart): SkyBrightnessModel.compute checks sunAltDeg > -0.833
    (geometric centre convention), but main.dart passes _currentAltitude (which
    is apparent topocentric altitude, including ~0.57° refraction). At apparent
    -0.833°, the Sun is already ~0.5° below the geometric horizon.
5.  Misleading boundary clamp warning (main.dart vs photography.cpp):
    photography_boundaries sets clamped = 1 if top > 29.5°, blueStart hits -2°,
    or blueEnd hits -9°. However, main.dart unconditionally displays "A boundary
    reached the edge of the model range (-9°)".
6.  Lifecycle & UI polish (main.dart, uv_meter.dart):
      - _pageController is not disposed in DashboardScreen.dispose().
      - _initSequence calls setState after await calls without checking if
        (!mounted) return;.
      - _locationData is fetched once at startup and never refreshed if the
        device moves.
      - uv_meter.dart: _CurvePainter centers '24' at x = w, clipping the right
        half of the label; doc comments mention 10.5 s polling whereas main.dart
        uses 15 s.
7.  Dead / legacy code & misleading comments:
      - physics_engine.cpp: Unused legacy file (not in CMakeLists.txt)
        containing the old broken refraction formula; safe to remove.
      - physics_common.h: Declares unused to_rectangular / to_spherical and
        duplicates get_nutation / get_gast prototypes.
      - physics_lunar.cpp: jd_apparent is computed and unused; note also that
        the Meeus fallback does not include ~1.3 s light-time while DE442s does.
      - planet_events.dart: Comment on horizonRefractionDeg says the -1°
        fade-out hits at dip > ~1° (~2 km), whereas g = -dip - R(g) already
        drops below -1.0° at dip ≈ 0.35°–0.4° (~150–200 m elevation).
      - ephemeris.cpp: fseek(..., (long)((addr1 - 1) * 8), ...) uses 32-bit long
        on 32-bit Android (armeabi-v7a); fine for the ~31 MB de442s.bsp, but
        would overflow on kernels >2 GB (fseeko is safer).

# 7 DEC 2026:
1. reviewing integration of OSM (open street map) into map (reminder to get all types country borders)
2. reviewing truncation of pre-2020 entries for DE442.bsp to reduce data bloat and storage needed
3. v2.2.0 is released [1700 hrs] (no bug fixes)
# 6 DEC 2026: 
1. reviewing a change from de440.eph to de442s.bsp (allowing for better support of cohesive solar system precision and accuracy + cutting down on storage load) [000000 hrs]
2. change approved and pipeline recoded [065000 hrs], apk build
4. bug fixes:  removed redundant code (jd_apparent)
5. adding all solar system planets positions and directions relative to the observer (v2.0.0 apk, apk is uploaded)
6. reviewing adding planet visibility equations (yallop) [074000 hrs]
7. added planet visibility equations (yallop) [074000 hrs]
8. v2.1.1 from 113000 hrs onwards set to release at 200000 hrs 6 DEC 2026 
9. changed default app icon [102500 hrs]
10. removed depreciated unused EOP.txt once used for GMST [102800 hrs]
**v2.1.1 will not be uploaded (redundant version), next upload is v2.2.0**
11. reviewing addition of open-meteo 10-variable API calls every 15 seconds / on refresh by user (rate limited to once every 10 seconds). Intended for further refinement of physics logic and related calculations. (e.g. surface_pressure, temperaturem, air-quality, marine data, uv-index etc.) [1052hrs]
12. reviewing to add UV index tab
13. bullet points 11 and 12 have been implemented [1808 hrs], open-meteo call interval increased from 10.5s to 15s.
# 5 DEC 2026: 
1. upgraded dependencies to most recent compatible versions
2. changed zoom buttons to zoom sliders (1 to 500km)
3. version 1.2.0 apk is uploaded to drive (V010200.apk)
4. depreciate unused de440.eph (de440.bsp equivalent) in apk build (1.2.1 apk is uploaded)

# 4 DEC 2026: ADDED LIGHT POLLUTION METRICS
1. added country borders (land, maritime, etc)
2. added supermoon, micromoon, moon phase, moon age, moon calendar
3. cities are changed from hardcoded to being network-called
# 3 DEC 2026: ADDED
1. added map showing light pollution and sky radiance distribution
2. added map orientation lock and lock map to north button
3. fixed gradle building errors
4. version 1.1.0 apk is uploaded to drive (V010100.apk)

# 2 DEC 2026: 
1. ADDED LIGHT QUALITY (via aerosol optical and ozone column)
2. made golden hour and blue hour observation timings for users
3. version 1.0.0 apk is uploaded to drive (V010000.apk)
# 1 DEC 2026: 
1. resolved bug fix regarding inaccurate and incorrect variables + algo calculating wrong TT (live moon) and sun positions
2. algorithm now uses all 60 terms of Meeus algorithem
2. lunar rise/set not able to be found and outputting wrong timings/timing of the following/previous day
3. wrong function calls

-----
Full 5-File Progression at a Glance

  - text/plain #1 → #2: Dead-code cleanup + restored live Solar Alt/Az cards to
    the UI.
  - text/plain #2 → backup3.txt: Added Almanac/Geometric modes, hardened
    _solveEvent, added millisecond precision, added Alt/Temp cards, and
    introduced initial Lunar physics calls.
  - backup3.txt → backup4.txt: Refactored into a 2-page PageView (SOLAR
    ASTROMETRY / LUNAR ASTROMETRY), added Moon UI + compass directions, upgraded
    Moon math to 60/28/39-term ELP-2000-82, passed real Sun RA/Dec, and stubbed
    _calculateLunarEvents / _refineMoonEvent.
  - backup4.txt → backup5.txt: Fixed compile/logic bugs in
    _calcGeocentricMoonPosition (jdTT → jd), _refineMoonEvent (midUTC/mid,
    variable shadowing, Almanac overrides, Geometric toggle), and
    _calculateLunarEvents (closing brace, Almanac overrides), leaving only the
    Moonrise/Moonset horizon-crossing loop unfinished.

backup3.txt → backup4.txt: Refactored into a 2-page PageView (SOLAR ASTROMETRY / LUNAR ASTROMETRY), added Moon UI + compass directions, upgraded Moon math to 60/28/39-term ELP-2000-82, passed real Sun RA/Dec, and stubbed _calculateLunarEvents / _refineMoonEvent.
backup4.txt → backup5.txt: Fixed compile/logic bugs in _calcGeocentricMoonPosition (jdTT → jd), _refineMoonEvent (midUTC/mid, variable shadowing, Almanac overrides, Geometric toggle), and _calculateLunarEvents (closing brace, Almanac overrides), leaving only the Moonrise/Moonset horizon-crossing loop unfinished.
# 20 DEC 2025:
transforming the app from a Sun-only dashboard with
stubbed Moon state into a two-page Solar/Lunar astrometry app with a full
ELP-2000-82 lunar model.

Significant Additions

  - Two-Page Swipeable UI (PageView):
      - Activated _pageController and _currentPage (which were already declared
        but unused in backup3.txt).
      - Extracted location/atmosphere metrics (LATITUDE, LONGITUDE, ALTITUDE,
        PRESSURE, TEMP) into a persistent _buildSharedHeader().
      - Added animated page indicator dots (_buildDot).
      - Split the main body into _buildSunPage() (Page 0) and a brand-new
        _buildMoonPage() (Page 1).
  - Lunar Page UI (_buildMoonPage):
      - Added Moon Azimuth / Altitude cards with 16-point compass directions.
      - Added an Illumination card (percentage, LinearProgressIndicator, and
        phase angle).
      - Added a Lunar Metrics card (_buildMetricRow) showing lunar distance and
        atmospheric refraction (displaying "N/A (Below Horizon)" when altitude
        < -2.0^\circ).
      - Added a Moonrise / Moonset card (_buildTimeColumn) wired to new state
        variables DateTime? _moonRiseTime and DateTime? _moonSetTime.
  - Compass Direction Helper: Added _getCardinalDirection(double? azimuth) and
    updated _buildSmallCard with an optional subValue parameter to render the
    compass bearing in cyan.
  - Real Sun Coordinates for Lunar Physics:
      - Updated _calcHighPrecisionSunPosition to include 'ra': raDeg in its
        returned map.
      - Updated _calcRealTimeSolarState to pass the actual calculated sunRA,
        sunDec, and sunDist into _physics.getLunarData(...) instead of hardcoded
        0.0 placeholders.
  - High-Precision Lunar Ephemeris (_calcGeocentricMoonPosition):
      - Moved _calcGeocentricMoonPosition out from inside _solveEvent (in
        backup3.txt, it was mistakenly nested inside _solveEvent right before
        return t;, breaking class-level visibility).
      - Upgraded from a basic 6/4/4-term Meeus truncation to a 60/28/39-term
        ELP-2000-82 (Meeus Ch. 47) model.
      - Added T^2, T^3, T^4 secular acceleration terms, Earth eccentricity
        scaling (E), and a _normalize(double v) angle-wrapping helper.
  - Lunar Rise/Set Framework (Incomplete/Stubbed):
      - Added _calculateLunarEvents() (called at the end of _runSunsetSolver())
        and _refineMoonEvent(jdMin, jdMax, findingRise).
      - Added if (mounted) guard and moonData.length >= 6 check (replacing
        moonData[0] != 0.0) in _calcRealTimeSolarState.
      - Added _calcRealTimeSolarState() to the offline fallback catch block in
        _fetchAtmosphereData.

Significant Subtractions / Regressions Introduced in backup4.txt

  - Broken/Incomplete Lunar Event Methods:
      - _calcGeocentricMoonPosition referenced an undefined variable jdTT
        instead of its parameter jd.
      - _calculateLunarEvents had a missing closing brace }, placeholder
        comments instead of horizon-crossing detection (so riseJD/setJD were
        never assigned), and ignored the Almanac-mode p, temp, alt overrides
        when calling _physics.getLunarData.
      - _refineMoonEvent referenced an undefined variable mid (instead of
        midUTC), shadowed alt with double alt = data[0], and also ignored the
        Almanac-mode p, temp, alt overrides.
  - Removed UI Text:
      - Removed the subtitle descriptions from the "Match Standard Almanac
        (Google)" and "Geometric Mode (No Atmosphere)" SwitchListTile widgets,
        and shortened their titles to "Match Almanac" and "Geometric Mode".

Insignificant Changes

  - Changed AppBar title from static "Astrometry Data" to dynamic "SOLAR
    ASTROMETRY" / "LUNAR ASTROMETRY".
  - Changed Pressure formatting in the header from toStringAsFixed(2) to
    toStringAsFixed(1).
  - Moved SOLAR AZIMUTH and SOLAR ALTITUDE cards out of the top header into
    _buildSunPage().

Phase 2: backup4.txt → backup5.txt

This update consists entirely of bug fixes and cleanups to the broken lunar
methods introduced in backup4.txt. There are zero UI changes between backup4.txt
and backup5.txt.

Significant Fixes & Additions

  - Fixed _calcGeocentricMoonPosition Compile Error: Replaced undefined jdTT
    with jd (double T = (jd - 2451545.0) / 36525.0;).
  - Fixed _refineMoonEvent Compile/Logic Bugs:
      - Renamed midUTC to mid so high = mid / low = mid compile properly.
      - Renamed double alt = data[0] to double currentAlt = data[0] to eliminate
        variable shadowing.
      - Passed the Almanac-aware alt, p, temp variables into
        _physics.getLunarData(...) instead of raw _locationData / _atmData map
        values.
      - Added Geometric mode support (if (_showGeometric) { targetAlt = 0.0; }).
  - Partially Fixed _calculateLunarEvents:
      - Passed the Almanac-aware alt, p, temp variables into
        _physics.getLunarData(...).
      - Added the missing closing brace } so the method balances syntactically.

Remaining Unfinished Logic in backup5.txt

  - _calculateLunarEvents still contains placeholder comments (// ... rest of
    loop ..., // ... rest of loop (check rise/set) ...) with no actual rise/set
    crossing detection or call to _refineMoonEvent, and setState(...) sits
    inside the for loop. As a result, _moonRiseTime and _moonSetTime remain null
    (--:--:--) in backup5.txt.

Insignificant Changes

  - Reduced _refineMoonEvent loop iterations from 25 back to 20 (matching its
    comment).
  - Inlined temporary variables (dM, mM, mpM, fM, arg) inside the sumL, sumB,
    and sumR loops in _calcGeocentricMoonPosition.
  - Condensed comments in _calcGeocentricMoonPosition (adding // Fixes
    the 4-minute lag by accounting for Solar Evection and Variation and removing
    some inline comments).
# 19 DEC 2025:
Significant Changes

  - Surfaced Live Solar Position in UI: Added a second header row in build()
    displaying CURRENT ALT (_currentAltitude) and CURRENT AZ (_currentAzimuth)
    formatted to 2 decimal places. (In File #1, these were computed every second
    by _clockTimer but never rendered.)
  - Removed Unused Legacy Solver: Subtracted _solveNewtonRaphsonSunset(...),
    which had been superseded by _solveEvent(...).

Insignificant / Cleanup Changes

  - Fixed Duplicate Code:
      - Removed the duplicate _physics = PhysicsEngine(); line in initState().
      - Removed the duplicate @override annotation above Widget
        build(BuildContext context).
  - Removed Unused UI Helpers: Subtracted _buildDataCard(...) and
    _buildTimeColumn(...) (note: _buildTimeColumn is later re-introduced in
    backup4.txt for Moonrise/Moonset).
  - Code Reorganization & Comments:
      - Moved _fmt and _getColorFromLabel from the middle of the file down into
        // --- UI HELPERS ---.
      - Grouped _degToRad, _radToDeg, _calcJulianDate, _julianToDateTime,
        _calcTopocentricPosition, and _calcHighPrecisionSunPosition under // ---
        MATHEMATICAL HELPERS ---.
      - Stripped out lengthy explanatory comments in _runSunsetSolver,
        _calcJulianDate, _calcTopocentricPosition,
        _calcHighPrecisionSunPosition, and build(), and added notes explaining
        that _currentAltitude/_currentAzimuth were wired back into the UI.

2. text/plain #2 → backup3.txt (Bridge to Earlier Summary)

Significant Additions

  - Almanac & Geometric Calculation Modes:
      - Added _useAlmanacMode and _showGeometric booleans along with two
        SwitchListTile toggles in the UI.
      - Almanac mode forces sea-level standard conditions (alt = 0.0, p
        = 1013.25, temp = 15.0).
      - Geometric mode (and deep twilight < -2.0^\circ) bypasses C++ atmospheric
        refraction and solves for the Sun's center (0.0°) instead of the upper
        limb.
  - Upgraded _solveEvent Numerical Solver:
      - Increased max iterations (15 → 20) and tightened convergence tolerance
        (0.0005 → 0.000005).
      - Added offline default fallbacks (1013.25 hPa, 15.0 °C), clamped step
        size dt to [-0.2, 0.2], and constrained roots to [jdStart - 0.25,
        jdStart + 0.25] (returning null if out of bounds or near-zero
        derivative).
      - Updated _runSunsetSolver to safely null-check _solveEvent results
        instead of force-unwrapping (!).
  - Initial Lunar Physics Integration:
      - Added _moonAltitude, _moonAzimuth, _moonDistance, _moonPhase,
        _moonPhaseAngle, _moonRefraction, plus unused PageController state
        (_pageController, _currentPage).
      - Updated _calcRealTimeSolarState to invoke _physics.getLunarData(...)
        using a basic Meeus/ELP _calcGeocentricMoonPosition helper (accidentally
        nested inside _solveEvent in backup3.txt, and passed 0.0, 0.0
        placeholders for Sun RA/Dec).
  - Sub-Second Date Precision: Updated _julianToDateTime to compute and include
    milliseconds.
  - Reactive Weather Refresh: Updated _fetchAtmosphereData to immediately re-run
    _runSunsetSolver() on both API success and offline fallback.
  - Expanded Sensor Header: Added ALTITUDE (m) and TEMP (°C) cards to the top
    grid.

Insignificant Changes

  - Display Precision & Labels:
      - Renamed CURRENT AZ / CURRENT ALT to SOLAR AZIMUTH / SOLAR ALTITUDE and
        increased precision from 2 to 4 decimals.
      - Increased Lat/Lon precision (5 → 6 decimals) and Pressure (0 → 2
        decimals).
      - Renamed AppBar title from "MULTI-SPECTRAL ASTROMETRY" to "Astrometry
        Data".
      - Updated status strings ("High Precision Multi-Spectral Solution" →
        "Multi-Spectral Solution Active", "Offline Spectral Est." → "Offline
        Mode").
# 13 DEC 2025: ADDED SUNRISE/SUNSET FOR COLOUR WAVELENGTHS. ADDED OPTION TO SWITCH BETWEEN ALMANAC AND RAY-TRACING MODE
# 10 DEC 2025: ADDED SUNRISE, SUNSET
# 25 NOV 2025: ADDED PERMISSIONS TO CALL LAT, LON, ALT, local PSI, local TEMP
