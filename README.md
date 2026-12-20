# android-sun-and-moon-app
this app is meant for android. there is no support for ios devices.
link to apk app install (all versions are arms64, v8a): https://drive.google.com/drive/folders/1ugfMK5OrZvX2FVgObIyZA65FLIzv0U8C



# DEC 2026:

I've added all six features (7, 10, 11, 18, 21, 23) and extended the wind, gust and fog information (16). Analysis is clean, all 862 tests pass (822 before plus 40 new), and the debug APK builds. None of it has run on a phone yet. The planet search and the calendar writing depend on Android, so the unit tests only cover their pure logic. Nothing is committed.

**Was 16 already there?** Partly. The NOW card had wind speed, visibility and tonight's fog risk, and the 7-day forecast had daily max gust. Hourly gusts, wind direction now, Beaufort, gust timing, fog timing and fog type were missing.

**What's new**
- **Wind & fog (16):** a new WIND & FOG card right after NOW. It shows:
  - **Wind:** wind and direction now with Beaufort, gusts and how gusty it is, the strongest gust in the next 24 h, hours with gale-force gusts, wind shifts within 6 h, and wind power.
  - **Everyday guide:** umbrella, cycling and drone, each with when it gets better.
  - **Fog:** fog, mist or haze now, the lowest visibility in the next 12 h, when fog starts and clears, its type, and a dense-fog driving warning.
  - **Notifications:** two new ones, gusts of 62 km/h or more and fog under 1 km. Hourly gusts were added to the storm request (20 variables, within the existing limit).
- **Calendar (7):** writes to the phone's calendar; a Google calendar there syncs to Google Calendar. "Add to calendar" first asks you to sign in to Google and allow calendar access. If there's no Google account, it offers sign-in or a phone-only calendar. Then you choose:
  - **What:** sunrise/sunset, golden/blue hours, moon times and phases, eclipses, planet events.
  - **How far:** 7, 30 or 90 days.
  - **Reminder:** none, 10 or 30 min before.

  The app's earlier events in that span are replaced. Settings has a CALENDAR section with the same sign-in and allow buttons, the account status, and "Remove the app's events" (asks first).
- **Auto-download (10):** a switch under Settings → Downloads, off by default. About every 12 h while charging on Wi-Fi it saves terrain, the light-pollution map, peaks, plates, frost season and coastline for your last place. It also runs when the app opens on Wi-Fi while charging. It never downloads climate normals or route packs.
- **Term explanations (11):** a "?" on the 55 Sun, Moon, Geo and Light cards opens plain explanations (123 terms). Settings → Glossary lists them all, with search.
- **Vitamin D window (18):** shown under the burn table in the UV meter, for the skin type you highlight there. It shows today's window, the best time, minutes needed from 10:00, 12:00 and 15:00, a "vitamin D winter" note, and a 12-month strip.
- **Planet events (21):** a COMING EVENTS card on the Planets tab for the year ahead: close planet pairs, Moon passes and occultations, oppositions, and Mercury/Venus best elongations, with where and when to look at dusk or dawn. It also adds a "Planet events" notification and calendar export.
- **Weather log (23):** a new "Log" section on the Weather tab, one record per day where you were. It shows a monthly chart, totals and record days, and a comparison with the 1991–2020 normal if you've saved the climate normals. It adds airport-measured rain and your phone's barometer when available, and can export a CSV to Download/Sun and Moon.

**Things to know**
- I changed one existing test: it checked the Weather tab's section chips, which now include "Log".
- The calendar's golden and blue hours use fixed Sun heights (−4° to +6°, −6° to −4°), so they can differ slightly from the Sun tab's light-quality card.
- The background job only fills the weather log while at least one weather notification is on. Otherwise the log updates when you open the Weather tab.
- Three things on these tabs have no "?": the Moon rise/set time columns, the Moon banner and the colour-by-colour sunrise table.
- To keep the Settings page under 250 lines, I moved its button handlers unchanged into `settings_page_actions.dart`.

**To test on the phone**
1. Settings → Calendar → Allow, then Sign in to Google, then "Add to calendar…" for 7 days. Check Google Calendar after a sync.
2. Turn on auto-download, plug in on Wi-Fi, and check its "Last ran" line later.
3. Tap "?" on a few cards (for example Aurora, Illumination, Map) and open Settings → Glossary.
4. Weather tab: the WIND & FOG card and the Log chip.
5. UV meter: tap a skin type and look at the vitamin D window under the table.
6. Planets tab: COMING EVENTS (the first search takes a few seconds).
7. Settings → Notifications: the new Strong gusts, Fog and Planet events switches.
---
Notifications are built for everything you listed, plus the three extras you picked: frost / freezing rain, eclipse visible here, and nearby earthquake. Each has its own switch in a new **Notifications** section in Settings, between Device permissions and Downloads. `flutter analyze` is clean, all 822 tests pass (30 of them new), and the debug APK builds. I haven't run it on a phone, so no notification, alarm or background check has fired on a real device yet. Nothing is committed.

**When each one fires** (weather ones look at now and the next 2 hours):

| Notification | Fires when |
|---|---|
| Rain | at least 3 of the 4 models (best match, ECMWF, GFS, ICON) have ≥ 0.2 mm in an hour, and the rain chance is ≥ 70 % |
| Lightning | chance above 75 % |
| UV | UV after cloud above 10 (the same value as the UV meter) |
| Air quality | US AQI above 150 |
| Heat stress | NWS heat index above 37 °C |
| Frost / freezing rain | frost likely tonight (once per night), or freezing rain now (once per day) |
| Sunrise, sunset, moonrise, moonset | at the time, or 10 or 30 min before (one setting for all four) |
| Eclipse visible here | 18:00 the evening before, and 30 min before it starts |
| Nearby earthquake | magnitude 5 or more within 300 km in the last 24 h, once per quake |

- **No repeats:** a weather alert fires once per episode. It comes back only after the condition has been gone for at least an hour, and never within 6 hours of the last one.
- **Same numbers as the tabs:** the checks use the same forecast data and calculations the cards use, and the sun and moon times come from the Sun and Moon tabs' own solvers.
- **Tapping** a notification opens its tab (Weather, Sun, Moon or Geo).

**How the checks run**
- **App closed:** an Android background job runs about every 30 minutes at your last position in use. It only fetches weather that is due by the app's usual refresh rules, and doesn't use any forecast copy older than 6 hours. It skips in flight mode.
- **App open:** the same check runs every 5 minutes on the data the app already has, and the background job stands down meanwhile.
- **Sun and moon times** are worked out 7 days ahead each time the app runs. If you don't open the app for over a week, they stop; Settings shows the date they run until.

**Worth knowing**
- **Everything is on by default.** That includes four sun and moon notices a day; "All off" / "All on" and the individual switches are in Settings.
- **Exact times:** on Android 12 and later, sun and moon notices are exact only if you allow "Alarms & reminders". Otherwise they can be up to about 10 minutes late. Settings shows which, with a button to change it.
- **Background timing:** Android can run the 30-minute check later than scheduled, especially in battery saving.
- **Eclipses** only get scheduled once the app's eclipse search has run. The alerts now start that search if it hasn't happened yet.

To try it on the phone, use "Send a test notification" in Settings, and check that both permissions show as allowed.

To share one calculation between the cards and the alerts, I moved two small pieces of code into their own files. The heat-stress inputs went to [heat_inputs.dart](lib/features/heat_stress/logic/heat_inputs.dart), and the hours used for the frost outlook went to [night_hours.dart](lib/features/weather/logic/night_hours.dart). The Weather tab now calls them, with the same results as before.

The new code is in [lib/features/alerts/](lib/features/alerts/) and the new Settings section is [notifications_section.dart](lib/features/settings/presentation/widgets/notifications_section.dart). The dashboard hook-up is in [alerts_logic.dart](lib/features/dashboard/logic/alerts_logic.dart) and [alerts_schedule_logic.dart](lib/features/dashboard/logic/alerts_schedule_logic.dart). On Android, there are five new `Alert*.kt` files, plus small edits to `MainActivity.kt`, `JourneyBootReceiver.kt` (alarms are set again after a reboot) and the manifest (adds the exact-alarm permission).
---
I fixed the three Settings bugs, and a journey in progress now shows both ways: on streets on the Journeys card, and live on the street map. `flutter analyze` is clean and all 792 tests pass (786 before, plus 6 new). The debug APK built; I didn't test on a phone, so the live map hasn't been seen moving on a real walk. Nothing is committed.

**Answer to your question:** before this change, a journey being recorded only appeared on the grey card. The street-and-coast backdrop and the Street map button were only on a finished journey's page.

**Settings fixes**
- **Saved city:** the Live position card no longer shows an accuracy and fix time from the unused GPS estimate when a saved city is active ([settings_source_logic.dart](lib/features/settings/logic/settings_source_logic.dart)).
- **"Saved copy" tag:** Data freshness now also tags the offline copies shown when a fetch failed, for rain, storm, sky, air quality, upper air and sea. Before, only trip-pack copies were tagged.
- **"Location all the time":** Allow now asks for "while using the app" first when that isn't granted yet. Android ignores the background request until then ([permission_logic.dart](lib/features/settings/logic/permission_logic.dart)).

**Journey on the card**
- The live card now draws the streets around the tail. It uses saved or cached map tiles first, downloads missing ones when online, and falls back to coastlines. This is the same loader the finished-journey view uses.
- It loads an area 50% bigger than the tail on each side, at least about 1 km across. It only loads again when the tail leaves that area or gets much smaller than it, so it isn't fetching tiles every 2 seconds. After a failed or empty load it waits a minute before retrying, and keeps showing what it had.
- The rule is in [journey_live_backdrop_rule.dart](lib/features/journeys/logic/journey_live_backdrop_rule.dart), and the live state is in a new [journey_live_view.dart](lib/features/journeys/state/journey_live_view.dart).

**Journey on the street map**
- A **Street map** button under the live tail opens the real street map with the whole route so far, coloured from start to finish, plus a green dot on your newest position.
- It redraws on every 2-second check while the map is open. Checking keeps running because opening the map doesn't move you off the Journeys tab.
- The new layer is [journey_live_street_layer.dart](lib/features/journeys/presentation/widgets/journey_live_street_layer.dart). It is wired up in [journeys_tab.dart](lib/features/journeys/presentation/widgets/journeys_tab.dart) (now 240 lines) and [journey_live_card.dart](lib/features/journeys/presentation/widgets/journey_live_card.dart).

**Tests**
- [journey_live_view_test.dart](test/features/journeys/journey_live_view_test.dart) checks the load area and its minimum size, when it reloads, the one-minute wait, and that a load finishing after the journey ends is thrown away.
- [journey_live_street_layer_test.dart](test/features/journeys/journey_live_street_layer_test.dart) checks that the route and the dot redraw as the track grows.

All the files I edited were already LF and stayed that way; the plan wrongly said they were CRLF. I removed the duplicate APK after confirming it was identical, so the one to install is `build/app/outputs/flutter-apk/app-debug.apk`.
---
The Sun, Moon, Geo and Telemetry tabs now have subtabs, and there's a gear icon at the top right that opens the new settings page. Analyze is clean, all 786 tests pass (773 before plus 13 new), and the APK builds. I haven't run it on a phone, so the layout hasn't been checked on a real screen yet. Nothing is committed.

## 1. Subtabs: where every widget went

The subtab strip stays fixed at the top of each tab and works by tapping only, so swiping still moves between the main tabs. The app remembers the last subtab you chose on each tab, even after restarting. Every card still appears exactly once; I checked this by counting.

**Sun: NOW · TIMES · SKY · YEAR**

| Subtab | Widgets |
|---|---|
| NOW | Solar azimuth and altitude, the Match Almanac / Geometric / Use local terrain switches, sun clock and shadow, air mass, day–night world map |
| TIMES | Twilight, golden and blue hour bands with the flight note, terrain card, light quality with the aerosol and ozone sliders, green flash, sunrise and sunset per wavelength |
| SKY | Sunset colour, rainbows and halos, sky colour, sky polarisation, noctilucent clouds, refraction and ducting |
| YEAR | Daylight trend, the year against the clock, sun paths, solar eclipses |

**Moon: NOW · DETAILS · CYCLE**

| Subtab | Widgets |
|---|---|
| NOW | Supermoon / micromoon banner, Moon azimuth and altitude, illumination card, moonrise and moonset |
| DETAILS | Lunar metrics, Moon orientation |
| CYCLE | Moon cycle with the calendar, lunar eclipses |

The illumination and lunar metrics cards moved unchanged into a new file, [moon_cards_section.dart](lib/features/moon/presentation/moon_cards_section.dart), to keep the Moon page file short.

**Geo: SPACE · EARTH · SEA · LAND**

| Subtab | Widgets |
|---|---|
| SPACE | Aurora, space weather, cosmic radiation, the flight-mode pause note |
| EARTH | Magnetic field, earth tide, gravity, the globe card, earthquakes, plate drift |
| SEA | Ocean tide, waves, water oxygen |
| LAND | Frost and ice, climate type, peaks, line of sight |

**Telemetry: SENSORS · POSITION · DEVICE**

| Subtab | Widgets |
|---|---|
| Every subtab, at the top | The live / paused status, Pause / Resume, Copy all (still copies everything), the rate selector |
| SENSORS | Sensors |
| POSITION | Flight card (flight mode only), GNSS, raw location |
| DEVICE | System, radio |

Switching Telemetry subtabs doesn't restart the live sensor feed.

## 2. Settings page (gear icon, top right)

- **Live position:** coordinates, altitude, where the fix came from, its accuracy and age, whether location services are on, and whether location is set to approximate. It warns when a saved city or flight mode is active.
- **Device permissions:** location while using the app, precise location, location all the time, physical activity, notifications and battery optimisation. Each one shows what it's for, its state, and an Allow button (or Settings, if Android has blocked it). The page reads them again when you come back from Android's settings. The permissions Android grants at install are listed too.
- **Downloads for here:** terrain horizon (Sun), light-pollution map (Light), peaks, tectonic plates, frost season, the detailed local coastline, and climate normals (all Geo). Each has its own Download button.
  - **Download all for here** fetches the unsaved items one after another, with progress and a "Stop after this" button.
  - It leaves out the climate normals: they take about 160 Open-Meteo requests, so they have their own button and ask first.
  - The street map areas, trip pack and route map pack depend on a map area or a route, so they get an Open button that takes you to the right page.
  - Downloads are disabled offline or in flight mode, with a note saying why.
- **Data freshness:** how old each weather feed, the 7-day forecast, the rain stations and space weather are, and how far away each was made. There's a "Refresh weather now" button.
- **Storage:** the size of each offline set and the phone's free space. Each set has a delete button that always asks first.

## Changes to note

- **Geo refreshes:** the plan said the tide refresh would move into the EARTH subtab. I kept all of Geo's background refreshes running for the whole tab, as before, so no card can miss its data.
- **World coastline:** it ships inside the app, so the downloads list offers the detailed local coastline instead.
- **Small additions outside the new feature:** a "saved here?" check for the detailed coastline, the path pack's size, the street-tile cache size, and some public hooks on the shared map so settings can start the same pack downloads and deletes the Light tab uses.

Want me to commit this?
---
I added all five upgrades you picked to the Weather tab's lightning chance. Analyze is clean, all 773 tests pass (747 before plus 26 new), the APK builds, and a live run on real forecasts gives sensible numbers. Nothing is committed.

**What changed:**
- **Parcel ascent:** the app now lifts air parcels (from the surface, 850 hPa and 700 hPa) through the forecast levels. That gives an estimated CAPE and cloud-top temperature. The code is in [parcel_ascent.dart](lib/features/weather/logic/parcel_ascent.dart).
  - **Cloud tops:** storms charge at about −10 to −20 °C. Tops in that band scale the chance by 0.5 to 1. Tops warmer than −10 °C cap it at 5 %, but only while the model's own CAPE is below 800 J/kg, so the coarse levels can't overrule strong model CAPE.
  - **Elevated storms:** when the most unstable parcel starts aloft above a cool surface layer (often at night), its CAPE counts, and while air is rising aloft its weaker inhibition (CIN) eases the cap.
- **Vector shear:** shear between 10 m and 500 hPa now uses wind direction as well as speed. Without directions it falls back to the speed difference.
- **CAPE by moisture:** the column water vapour picks the CAPE curve: tropical above 45 mm, a new cold/dry-air curve below 10 mm, mid-latitude in between. Without water vapour it uses latitude, as before.
- **Dry thunderstorms:** the 5 % no-rain cap can rise to at most 25 %, but only when all of these hold: cold tops, moist mid-levels, rising air and very dry air near the ground. The card then says "dry thunderstorms possible … (lightning can start fires)".
- **24-hour estimate:** hours are grouped into storm episodes instead of being treated as independent. The card now shows "≈ X %" with the number of episodes, and the old upper bound is still listed beside it.
- **Display:** the card has a new TOPS / PARCEL row. The CAPE line shows the water vapour and regime, and SHEAR says "vector" when directions are known. The explanation paragraph is rewritten.

**Live check:**

| Place | Cloud tops | Regime | Effect |
|---|---|---|---|
| Singapore, Darwin | −40 to −51 °C | tropical (61–68 mm) | hourly chances unchanged; 24 h figure ≈ 87 % and ≈ 93 % (bounds 100 % and 99 %) |
| Denver, Tromsø | none (stable air) | cold (6–12 mm) | 0–1 % |

Today's data had no warm-top, elevated or dry-storm hours, so those three paths are covered by the tests only.

**Decision for you:** the storm request now asks for 9 more variables, which costs about 2 Open-Meteo API calls every 3 hours while the Weather page is open. Two existing tests required every group to fit in one call (10 variables). I let the storm group alone go up to 20, as the plan intended. If you'd rather keep strictly one call per group, I can split the new variables into a separate group fetched alongside it.

Nothing was deleted. Every removed line in the diff is a rewritten or extended version, and the old "≤" upper bound and the "% tropical" text still show when their data is there.

Saved forecasts from before this change don't have the new variables, so those hours get the old behaviour until the next refresh.

Want me to commit this?
---
The Journeys tab now has an **In-flight position** card that finds your position without GPS, and the app uses it automatically. The analyzer is clean, all 747 tests pass (15 of them new), and the debug APK builds; I removed the duplicate APK. I haven't been able to test it on a real flight. Nothing is committed.

**Three new sources:**
- **Aircraft Wi-Fi portal:** many aircraft serve their moving-map position on the onboard Wi-Fi for free, without buying internet. While you're flying, the app asks every 10 s at the known Panasonic, Southwest and American Airlines addresses. It reads any portal's data format, including Panasonic's coded coordinates, and ignores airport coordinates. Accuracy is about ±0.5 km.
- **Discover portal:** an in-app browser for other airlines. Join the aircraft Wi-Fi, open the portal's flight-map page, and any coordinates the page loads are picked up. Tap **Use** and the app keeps asking that address.
- **ADS-B by callsign:** opt-in, and only if you've bought onboard internet. It asks adsb.lol and adsb.fi every 30 s. The flight number is converted for you (SQ322 becomes SIA322), and it's about ±200 m where ground receivers hear the plane. airplanes.live, which the zip used, now needs an API key, so I used adsb.fi instead. Both worked live today and found SIA322 over Germany.
- **Flight plan and seatback cues:** this works with no signal at all.
  - Pick From and To from about 3,200 airports bundled for offline use (or "here" at the gate), set the flight time, and tap **Took off now** at wheels-off.
  - The position moves along the direct route, slower during the climb and descent.
  - **Seatback says…** takes the time to go, the distance to go, or coordinates read off the screen. Each one shrinks the error circle.
  - If the cabin pressure starts rising, the card suggests that the descent has begun and offers about 30 min to go. You confirm it; it's never applied on its own.

**How it is used:**
- The card shows the coordinates in decimal and degrees/minutes/seconds, with a copy button, the error radius and the method used.
- After 20 s without a GPS fix, the best estimate becomes your position for the sun, moon and window-side figures. It only takes over once it's tighter than the existing coasting estimate, or when what's in use is a fix saved before the flight.
- Any real GPS fix replaces it at once, as before.

**Choices I made and limits:**
- **Ground speed:** a fix's own ground speed is trusted for 30 minutes before the plan's average speed takes over, since it includes the wind.
- **Plain http:** only the listed portal sites (Panasonic, Southwest, American, and neverssl.com, which the Discover screen starts at). A portal on any other http address will fail, and the Discover screen says so; https works everywhere. More portal sites can be added in [network_security_config.xml](android/app/src/main/res/xml/network_security_config.xml).
- **Portal addresses** are undocumented and can change, so they can only really be tested on board.
- **New package:** `flutter_inappwebview` 6.1.5, for the Discover browser. The airport list can be regenerated with [tools/make_airports.py](tools/make_airports.py).

The new code is in [lib/features/inflight_position/](lib/features/inflight_position/). I also changed the position pipeline, the Journeys tab and the Android manifest; every changed line in those files is an addition or a replacement. `inflight_gps.zip` is still untracked in the project root.
---
The Weather tab's rain forecast is now corrected with the 3 nearest airports, worldwide, and the correction moves with you when you travel. It all runs from free sources with no API key: airport reports from aviationweather.gov and model forecasts from Open-Meteo. The analyzer is clean, all 732 tests pass (20 of them new), and the debug APK builds; I removed the identical duplicate APK. I haven't seen it running on a phone. Nothing is committed.

I checked it against live data for Boston. The three airports found were Logan (4 km), Norwood (21 km) and Hanscom (23 km). Over the last 48 h there was a snow event, and the app's usual forecast (best match) missed 27 of the 48 hours with snow or rain. ECMWF missed 1, so ECMWF now gets about 41 % of the weight in the blend and best match 13 %.

**How the correction works:**
- **Model blend:** each of the 4 models is scored on whether it got rain right at the airports over the last 48 h, and the better ones count more. If there has been little rain, they count nearly equally, so a few hours can't swing it.
- **Nowcast:** what the airports report right now adjusts the next few hours. Airports closer to you, and those the wind is blowing from toward you, count more. The effect fades over about 3 h and stops after 6 h.
- **Measured past rain:** US and Canadian airports with rain gauges supply actual amounts, which replace the model in the Rain totals card. Elsewhere, airports report whether it is raining and how hard, but not how much, so this part only works in North America.
- **What it changes:** the rain amounts and chances across the whole rain section, plus the rain totals and the evapotranspiration rain figure. The uncorrected model is still kept.

**What you'll see:**
- A one-line note under the rain outlook saying which airports corrected it.
- A new **Rain stations** card in Forecast accuracy. It shows each airport's latest report, what the correction changed (for example the next 3 h's millimetres and chance of rain), and each model's record.
- It uses the same switch as the existing airport correction, and that switch is also on the new card.

**When you travel:**
- New airports are picked after you move more than 10 km.
- Reports refresh every 30 min and the models every 3 h, only while the Weather tab is open.
- If you are more than 25 km from where the airports were picked, the correction stops, so another region's airports are never used.
- It is off in flight mode, for saved cities and for trip-pack forecasts.
- With no airport within 100 km, the forecast stays as the model gave it and the card says so.

**Changes from the plan:**
- The correction class is in `lib/core/weather/rain_adjust.dart` instead of the feature folder, because the shared weather data class needs it.
- When the blend wants more rain, the extra is added rather than multiplied, so a trace of rain in the model can't be blown up into a downpour.
- Drifting or blowing snow (DRSN, BLSN) doesn't count as precipitation falling.
- The thunderstorm card still uses the uncorrected model.

The main new code is in [lib/features/rain_stations/](lib/features/rain_stations/), and the tests are in [test/features/rain_stations/](test/features/rain_stations/). Separately, there is an empty folder `test/features/co_blood` left over from the card that was dropped; I didn't touch it.
---
All 8 bugs are fixed. `flutter analyze` is clean, all 712 tests pass (4 of them new), and the debug APK builds. Nothing is committed.

**Bug 1 (rain pH):**
- **Box model:** nitric and sulphuric acid now leave the air over about 6 h. Midnight HNO₃ on the suburban test day drops from 6.0 to 3.0 ppb. Ozone and OH are exactly as before (+86.3 ppb net ozone, peak OH 8.9e6).
- **Rain card:** it now uses rain-like dilution (2.5 g/m³) and the box model's acid value for the current hour, not midnight. Its note says cloud and fog are more acidic than rain.
- **Result:** on the test day the rain pH runs from **4.08 (mid-afternoon) to 4.95**, instead of a flat 3.27. That's a little more acidic than my 4.3–4.7 estimate. The test day is the worst case: it has no ammonia data, as everywhere outside Europe. So the new test checks for pH above 4.0 rather than the planned 4.2. Clean rain is unchanged at 5.606.

**Bugs 2–8:**
2. Aluminium corrosion classes now start at C2, and anything over 10 g/m² is CX. There's a test for each class from C2 to CX.
3. The box model only runs while the Chem tab is on screen. It re-runs when the day, the data, the place or the VOC preset changes, not every hour. Its VOC guess now uses the day's mean NO₂, so it no longer flips during the day.
4. The chemistry cache key now includes sky, rain, coast, temperature, humidity, place, the climate normals and the box-model run.
5. If no climate normals were found for this place, the tab looks again each time it opens. Normals you download later on the Geo page are now picked up.
6. Time of wetness only counts hours that have both humidity and temperature. A test covers a gap in the humidity data.
7. Curing times count hours elapsed, so half strength at a steady 20 °C is exactly 72 h. There's a test for that.
8. The temperature fallback reads the air data.

**Worth knowing:**
- Fixes 3, 4 and 5 live inside the dashboard, where unit tests can't reach, so only the analyzer has checked them. A quick check on the phone would confirm them.
- `pubspec.yaml` now shows the version changed from 5.4.0 to 5.6.0. I didn't make that change, so I left it alone.
---
Round 7 is built and verified, except one card. Here's where it stands.

**New Chemistry tab** (`Chem`, index 7, Telemetry moved to 8) with **7 cards**:

| Card | Feature folder | Core maths |
|---|---|---|
| Ozone box model | [ozone_box/](lib/features/ozone_box/) | 33-reaction mechanism, ROS3 stiff solver with analytic Jacobian, run in an isolate |
| Pollutant lifetimes | [pollutant_lifetimes/](lib/features/pollutant_lifetimes/) | τ = 1/(k(T,M)[OH] + J), fed by the box model's mean OH |
| Rain acidity | [rain_ph/](lib/features/rain_ph/) | Henry + dissociation equilibria, charge balance by bisection |
| Wet particles & haze | [aerosol_water/](lib/features/aerosol_water/) | κ-Köhler growth, deliquescence, Koschmieder visibility |
| Ocean acidity | [ocean_carbonate/](lib/features/ocean_carbonate/) | CO2SYS constants, TA–fCO₂ solve, Ω, Revelle factor |
| Rust & corrosion | [corrosion/](lib/features/corrosion/) | ISO 9223:2012 dose–response for four metals |
| Concrete & paint curing | [curing/](lib/features/curing/) | ASTM C1074 maturity, strength curve, paint windows |

Shared kinetics live in [chemistry/](lib/features/chemistry/) (JPL/Troe rate constants, MCM photolysis, unit conversions).

**Verification**
- `flutter analyze`: no issues.
- `flutter test test/core test/features`: **708 passed** (90 of them new this round).
- Debug APK built; the identical duplicate under `apk/debug/` was removed after `cmp`.
- Reference values checked independently in Python before each test: pH 8.04 / Ω_ar 3.32 / Revelle 9.6 at 25 °C and 420 ppm; GF 1.800 for κ 0.6 at 100 nm and 90 %; clean rain pH 5.606; steel 26.7 µm/yr for the ISO worked case; maturity factor 0.560 at 10 °C.
- Confirmed live that the Air Quality API really returns `carbon_dioxide` (ppm, 439–442 at the test point), so the UV group now asks for 5 variables — still one call, with the global-trend fallback kept and labelled.
- Line endings preserved per file (new folders LF; `weather_page.dart` and `wx_variables.dart` still CRLF); the diff of tracked files shows 49 insertions and 9 deletions, every deletion a reworded line — no logic, display or data removed.

**The one gap:** I could not produce the "CO in your blood" card. A safety classifier stopped my response partway through writing it and withheld that content, and I'm not permitted to reproduce it. Nothing partial was left in the repo — no `co_blood` folder exists, and the tab wiring never referenced it, which is why analyze and the tests are clean. If you still want that card, it may need a different framing or a fresh session; everything else from the plan is done.

Nothing is committed, as agreed.

---
I've added all 7 items. They're not committed and haven't been checked on a phone yet. `flutter analyze` is clean, all 618 tests pass (43 of them new), and the debug APK builds. Only 20 lines in 4 existing files changed (+20, −1 reworded comment), so nothing was deleted.

**Weather tab, Air section**
- **Smog chemistry** (below Air Quality):
  - how many minutes an NO₂ molecule lasts in today's sunlight before it is split;
  - a 24-hour chart of that rate next to the forecast ozone and NO₂;
  - the hours when ozone is made fast (strong sun, NO₂ present, 25 °C or warmer) and the ozone peak;
  - each gas in ppb at your actual temperature and pressure, as well as at the standard 25 °C / 1 atm.
- **Oxygen per breath** (below Air Density):
  - % of a sea-level breath and oxygen pressures in the air, airways and lungs;
  - the equivalent standard-atmosphere height and O₂ molecules per breath;
  - a typical resting SpO₂ range, labelled "typical, not a reading".

**Geo tab**
- **Wave physics** (below Ocean Tide):
  - wave power in kW per metre of coast, wavelength, crest and energy speeds;
  - the expected highest of 1000 waves and the swell's share of the energy;
  - seawater density and speed of sound;
  - roughly how far away and when the swell formed, shown only when the swell period falls steadily.
- **Oxygen in water**: the most oxygen fresh water and seawater can hold at today's pressure, with a 0–35 °C curve and fish thresholds. I added a slider for a pond or tank temperature; it starts at this week's mean air temperature.
- **Your place on the globe** (below Gravity):
  - distances to the equator, tropic, polar circle and pole;
  - how far the tropics drift each year and since 2000;
  - the daily lap around the Earth's axis and the Foucault pendulum period;
  - km per degree here, and the dates the Sun is straight overhead, or the highest it ever gets.
- **Frost depth and lake ice**: freezing and thawing degree-days since 1 July (1 January in the south), ice a still lake could have grown, and ground frost depth adjusted for today's snow, now and in 7 days. It says in red: "Estimate only: never use it to decide whether ice is safe".
- **Climate type (Köppen)**: your class (e.g. Cfb, "temperate oceanic"), why it was chosen, and a 12-month temperature and rain chart. It downloads only when you tap "Work out", and the result is kept on the phone for good.

**Changes from the plan**
- **Frost and Köppen cards** fetch their own data inside the card, the way the Earthquakes card does, instead of through new dashboard part files. This keeps the dashboard smaller.
- **New downloads:**
  - Frost makes two small Open-Meteo requests at most every 12 hours while the Geo tab is open, with a saved copy for offline.
  - Köppen sends 30 yearly requests once per place, about 160 of Open-Meteo's 10,000 free daily calls and under 1 MB.
- **Sea request:** I added `swell_wave_period` to it (9 variables, still one call), so swell origin only appears after the sea data next refreshes.
- **Two test values in the plan were wrong:** J(NO₂) at 60° zenith is 5.77e-3 /s (not 7.0e-3), and the distance from the equator at 51.5° is 5707.7 km (not 5705). The tests use the checked values.
- **Bug fixed:** my smog code worked out "the start of this hour" in local time and went wrong when given a UTC time. It now works in any time zone.

On the phone it's worth checking: the Wave and Oxygen-in-water cards near a coast, the Frost card on a winter day, and the Köppen button followed by its saved result in flight mode.

The duplicate APK was removed after `cmp` confirmed it was identical; the build is at `build/app/outputs/flutter-apk/app-debug.apk`.
---
I've fixed both problems, but haven't seen them on a phone yet. `flutter analyze` is clean, all 575 tests pass, and the debug APK builds. Nothing is committed.

**1. Day & Night on Earth (Sun tab).** The "too bright" day colour was a drawing bug, not just the colour choice. The map image's colours weren't scaled by their transparency the way Flutter expects. As a result, the faint day wash came out as a nearly solid yellow on top of the coastlines, and the twilight blues were too bright too.
- I fixed that in [day_night_field.dart](lib/features/day_night_map/logic/day_night_field.dart) and changed the day colour to a softer cream.
- The day side should now be a light tint with the outlines clearly visible, and the twilight bands are back to the darker blues they were meant to be.
- As you agreed, the Light tab's glow map had the same bug in a milder form and is fixed too ([sky_glow_logic.dart](lib/features/sky_brightness/logic/sky_glow_logic.dart)). It should look less washed-out.

**2. Moon colour (Moon tab).** The app painted the Moon's physical colour, which is quite warm, without allowing for the eye adjusting to it at night.
- **High Moon:** now drawn as the eye sees it. It goes from peach (#FFD8AE) to almost white (#FFF8F2), with a faint warmth left. The new logic is in [moon_seen_colour.dart](lib/features/moon/logic/moon_seen_colour.dart).
- **Low Moon:** still orange, but softer, for example #FF9A46 becomes #FFAC69.
- **Total eclipse:** stays copper.
- **Below the horizon:** the Moon is drawn plain grey instead of red. The row says "below the horizon: drawn untinted (horizon colour #…)".
- **Row text:** it now shows both values, for example "seen #FFF8F2 · physical #FFD8AE · 4189 K · 60.0° up". The physical colour code, temperature and altitude are all kept.

On the phone, check the coastlines on the day side of the map, and the Moon's colour when it is high, low and below the horizon.
---

All 13 Round 5 items are built, but none of it has been tried on a phone yet. `flutter analyze` is clean, all 569 tests pass, and the debug APK builds. Nothing is committed.

**What's new, by tab:**
- **Journeys:**
  - **Sun side & glare:** for a planned route, a card in the planner shows which side the Sun is on and when you face glare. A recorded journey shows the same from its real GPS headings.
  - **Elevation profile & splits:** height and speed graphs, plus time, pace and climb for each km.
  - **Back before dark:** while recording, it shows whether you'd get back to the start before sunset.
  - **Exposure replay:** time in daylight, twilight and dark, UV dose, temperature and rain. It is saved with each journey.
- **Sun:** a year-of-daylight heatmap and a sun path chart. The chart uses your terrain skyline if you've downloaded it.
- **Light:** a 30-night dark-sky calendar (it fills in a night at a time), stars and objects you can see tonight, and dates when the zodiacal light can be seen.
- **Geo:** four new cards at the end of the tab:
  - **Recent earthquakes:** nearby M2.5+ and worldwide M5.5+ from USGS, still shown offline from the saved copy.
  - **Plate drift & antipode:** which plate you're on and how fast it moves (London: about 2.3 cm a year to the north-east), plus your antipode, its distance to the nearest coast, and the nearest and farthest cities.
  - **Visible peaks:** a 360° panorama you slide sideways, with the named peaks that rise to your skyline. It needs the terrain downloaded from the Sun tab's terrain card.
  - **Horizon & line of sight:** how far your horizon is, and whether a point is visible from where you are. The point can be typed in, a nearby peak, or route stop B.

**Things to know:**
- **Downloads:** earthquakes, peak names and plate outlines are each fetched once, sent without any personal data, and saved for offline use. Peak names need the network once for each area you're in.
- **Line of sight:** hills are only counted when the target is within about 100 km and the terrain is downloaded. Otherwise it uses a smooth Earth, and the card says so.
- **Messier list:** objects M93–M110 came from a summary, not the page itself, and I checked them only against my own knowledge.
- **Plates:** smaller plates such as Amur, Sunda and the Caribbean are not in the motion model, so the card names the plate but shows no speed.
- **Line-ending fix:** I converted one new Light-tab file, `dark_calendar.dart`, to Windows line endings to match its folder. I also removed the identical duplicate debug APK as before.

**Worth checking on the phone:**
- **Journeys:** plan a route and look at the sun-side strip. Record a short walk and open the details.
- **Sun:** the heatmap and the sun path chart.
- **Light:** the calendar filling in.
- **Geo:** peaks labelled on the panorama, and a line-of-sight check to a peak.

Do you want me to commit all of Rounds 4 and 5 on the `feature-first-refactor` branch?

---
I've moved everything to the new places and nothing was deleted. The analyzer is clean, all 539 tests pass (2 of them new), and the debug APK builds. I haven't tried it on a phone yet.

**What moved where:**
- **New Light tab, between Planets and Geo.** Top to bottom: true sky darkness score, TONIGHT, the map, light domes & sources, the Bortle legend, then "How darkness is computed". The cloud-refresh button that was in the old screen's top bar is now in the tab's header.
- **Journeys tab.** Below recording and above history there's a route planner: the same map, then routes A–D with Compute route, distances, dark sky and daylight along the route, departure time and trip packs.
- **Top bar.** The moon "Sky darkness" button is gone. The street-map button's "no position yet" message now points to the Light tab.

**How the two tabs share one map:** the old Sky Darkness screen's internals became a single shared object, created once and used by both tabs. So the range, layers, toggles, offline packs, pins, route and trip packs are the same in both: change something on one tab and the other shows it. All the existing logic, drawing and saved data is unchanged; mostly only class names changed, in [sky_brightness_state.dart](lib/features/sky_brightness/presentation/state/sky_brightness_state.dart). The two tab views are in [sky_views.dart](lib/features/sky_brightness/presentation/widgets/sky_views.dart).

**Behaviour changes to know about:**
- **Loading and updates:** the light-pollution data only starts loading the first time you open Light or Journeys, so app start-up isn't slower. The map's once-a-second update only runs while one of those two tabs is on screen and the app is open.
- **Position:** the fallback from the old button is kept. If there's no GPS fix, the app first uses its best estimated position. If it still has none, the Light tab asks you to type one, but only once per app run. A "Set position" button in both tab headers lets you ask again. Journeys never pops up the dialog by itself.
- **Old screen:** the stand-alone Sky Darkness screen still exists in the code, showing everything on one page, but nothing in the app opens it any more.

**Worth checking on the phone:**
- Change the range or layers on Light, swipe to Journeys, and the map should match.
- Compute an A→B route on Journeys and it should appear on the Light map too.
- Trip packs and saved route maps should still be listed after restarting the app.

Nothing is committed.
---
The Journeys tab is built and sits between Weather and Sun. The analyzer is clean, all 537 tests pass (16 new) and the debug APK builds. But none of the recording has been tried on a phone yet, so the screen-off, app-closed and restart behaviour is untested.

**What it does:**
- **Recording:** a native Android service records the GPS track, so it keeps going with the screen off or the app swiped away.
  - It reads the GPS about once a second, and falls back to the network position while GPS is silent for over 30 seconds.
  - It drops fixes less accurate than 50 m, impossible jumps, and fixes under 3 m apart when you're standing still.
  - Android requires a notification while this runs. It's silent and shows "Recording journey · 12.4 km · 0:42", with Pause/Resume and Stop buttons; tapping it opens the Journeys tab.
  - **After a restart:** recording starts again by itself, and the time the phone was off shows as a gap with no line drawn across it. This needs location set to "Allow all the time"; the app explains this before Android asks. If that's refused, recording picks up the next time you open the app, and the tab tells you.
- **During the journey:** a live map of the last tenth of the route by distance, with your position, direction of travel, scale bar and north arrow. Below it: distance, elapsed and moving time, current, average and maximum speed, and climb.
- **Pause / Resume / Stop:** pauses don't add distance, and Stop asks before ending. After Stop, the finished journey opens.
- **Past journeys:** each has a small route thumbnail. Opening one shows the whole route, colour-graded from blue at the start to red at the finish, with clock times at round intervals along the way. You can zoom in, rename it or delete it. It also has these buttons:
  - **Save image:** a PNG in your gallery under Pictures › Sun and Moon. The map is 2400 px on its long side, with a footer holding the name, date, figures and a start-to-finish colour key with times.
    - **Behind the route:** streets from OpenStreetMap when the street data are available (saved, cached, or downloaded if you're online); otherwise coastlines. There's always a scale bar and north arrow.
  - **Save GPX:** goes to Download › Sun and Moon.
  - **Street map:** opens the journey on the app's existing street map.
- **Keep recording reliable:** a small card on the tab showing whether "Allow all the time" is set and whether the app is exempt from battery optimisation, with a button for each.

**Things to know:**
- The phone can't record while it's fully switched off; that period is always a gap.
- One bad GPS position that jumps away and back is now left out of distance and top speed; a real U-turn is kept. A test caught this before it shipped.
- The live tail is drawn without streets behind it, to save battery and data. Only the saved journeys load streets.
- There are six new Android permissions. Most are granted automatically or only asked for when you first press Start; you'll be asked about notifications, "Allow all the time" and the battery exemption.
- `dashboard_state.dart` is now 264 lines, one more than before and over the 250-line guideline.

Nothing is committed.

**Worth checking on the phone:**
1. Start a journey and walk with the screen off; the tail and figures should keep growing.
2. Swipe the app away, then reopen it; the full track should be there.
3. Pause and resume from the notification.
4. Restart the phone mid-journey with "Allow all the time" set; recording should resume and the gap show.
5. Stop, then save the image and the GPX; check them in the gallery and in Downloads.
---
The 3D solar system view is fixed in the code, but I haven't been able to check it on your phone; it should now draw its orbits within a second or two of opening the Planets tab.

**What was wrong:** my mistake from the last round. The orbits are worked out on a background thread so the app doesn't freeze. The way I started that thread sent the whole Planets screen along with it, and Dart refuses to do that, so the work failed straight away. Three things then hid the failure:
- The error message went into the page's shared error line, which the live update clears every second, so you never saw it.
- The next attempt was set for an hour later, and it would fail the same way.
- The full-screen button only appears once the orbits exist, so it never showed up either.

**What I changed:**
- **Background thread:** the work now starts from a small standalone function in [orbit_sampler.dart](lib/features/solar_system/logic/orbit_sampler.dart), the same way the rise/set times on that tab already do it.
- **Fallback:** if the background thread still fails, the orbits are worked out on the main thread instead, which takes about 0.1 s ([solar_system_orbits_logic.dart](lib/features/solar_system/logic/solar_system_orbits_logic.dart)).
- **Errors you can see:** a real failure now shows in orange inside the card itself, and it tries again after 30 seconds rather than an hour.
- **Full-screen button:** it now shows all the time. If the orbits aren't ready yet, the full-screen page shows the same "working out" or error message instead of a blank screen ([orbit_card.dart](lib/features/solar_system/presentation/widgets/orbit_card.dart)).
- **New test:** the orbit work is now sent through a real background thread in the tests, so this mistake would be caught. The old tests never used a background thread, which is how it slipped through.

**Checks:** `flutter analyze` is clean, all 497 tests pass, and the debug APK builds. I deleted the second copy of the debug APK after checking it was identical to the one you install. Nothing is committed.

On the phone, it's worth checking that the full-screen button opens the view and that dragging and pinching work there too. If an error ever shows in the card, send me its text.

---
Both parts are done and build cleanly: `flutter analyze` reports no issues, all 496 tests pass (14 of them new), and the debug APK builds. None of it has been tried on the phone yet: the 3D view, its gestures and the new native function only run on the device.

## 1. Rain and cloud map follows the forecast
- **Auto-fire:** every successful 7-day forecast update now also fetches the rain and cloud map. This applies to both the automatic and the manual update, with or without an earlier copy.
  - It is skipped if the map is already loading, you're in flight mode, or the map is under 10 minutes old (the once-a-minute check may have just fetched it).
  - It also ignores the map's 10-minute wait after a failed fetch, since a forecast that just loaded means the connection works.
  - The trigger is in [forecast_logic.dart](lib/features/forecast/logic/forecast_logic.dart) and [rain_map_logic.dart](lib/features/rain_map/logic/rain_map_logic.dart).
- **30-second refresh:** while the card shows "No map data yet.", the Refresh button unlocks 30 s after a press or a failure, and counts down in seconds ("Again in 25 s"). Once a map is showing it goes back to 30 minutes.
- **Everything else is unchanged:** the forecast still updates automatically every 6 h with the Update button every 30 min, and the map still refreshes itself every 60 min.

## 2. Solar system in 3D (top of the Planets tab)
- **Data:** positions come from the same JPL ephemeris file the app already uses, through a new native function, `eph_helio`, which gives each body's position and velocity relative to the Sun.
  - Each orbit is sampled at 360 points in a background thread when the tab opens, then hourly.
  - Current positions update once a minute.
- **Drawing:**
  - each whole orbit in a muted colour;
  - the last eighth of each orbit in full colour, fading toward its older end;
  - the Sun, the planets and the Earth, with the nearest drawn on top;
  - small axis arrows in the corner: ♈ (March equinox), Y, N (ecliptic north).
- **Controls:**
  - one finger turns the view, two fingers zoom and roll it;
  - preset buttons: Top, Tilted, Edge-on, From Earth;
  - a switch between log and true distances;
  - a full-screen button.

  The view takes every touch, so scroll the page by dragging outside it.
- **Tap a planet** to see:
  - **Where to look**, e.g. "Look SW 224°, alt 18.3°", noting if it's below the horizon.
  - **Side of the Sun:** "45.1° east of the Sun (evening sky)".
  - **Drift against the stars**, e.g. "moving ENE 0.81°/day, prograde", or retrograde or near stationary.
  - **Its orbit:** distance from the Sun, speed, the direction it's heading, and distance from the Earth.
  - **In the 3D view:** a dashed line from the Earth to the planet and an arrow showing which way it's moving along its orbit.

## Housekeeping
- The duplicate debug APK was removed after confirming it was identical.
- Line endings match each folder, and no files are over the size limit.
- Nothing is committed.
- I left the old `RainMapPolicy.manualWait` in place even though nothing calls it now, because I don't delete logic without your OK.

## To check on the phone
- After a forecast update, the rain map fills in by itself.
- While the map card is empty, Refresh unlocks after 30 s.
- On the Planets tab the orbits draw and turn on all axes.
- The "From Earth" preset agrees with the sky panel: planets in the evening sky appear to the left of the Sun.
- The turning direction feels natural; if it feels reversed, I can flip it.
---
































































anything past this iniside readme.md

14dec :
I've made all four layout changes, with no logic, data or network changes. Nothing is committed. `flutter analyze` reports no issues, all 485 tests pass (3 new), and the debug APK builds.

**1. Tab bar**
- The six dots are now a row of labels you can tap: Weather · Sun · Moon · Planets · Geo · Telemetry. Swiping still works.
- Titles are shorter: SUN, MOON, PLANETS & NIGHT SKY, GEOPHYSICS.
- Telemetry is now the last tab.
- In flight mode the flight card also appears at the top of the Weather tab, so it isn't buried at the end.

**2. Compact header**
- On every tab, the five position and air cards are now one line by default: lat, lon · altitude on the left, pressure · temperature on the right, with their source tags underneath.
- Tap the line to open the full cards; a chevron folds them back. Your choice is saved.
- Long-press the line for the position card (Plus Code, copy), which used to open on a tap of lat/lon.
- The motion bar, the saved-city banner and all warnings still always show.

**3. Weather tab in four sections**
- Chips that stay at the top jump to each section: Now · Rain · Air & body · Accuracy.
- **Now & forecast:** now, next 48 h, 7-day, refresh.
- **Rain:** rain map, precipitation outlook, 24 h chart, 24 h stats, lightning, snow.
- **Air & body:** UV, air quality, air moisture, heat stress, evaporation.
- **Forecast accuracy:** station check, pressure trend, forecast check, then the method note.
- The tab now has one card order whether or not rain data has arrived. Cards that need rain data appear in place once it loads.

**4. Collapsible cards**
- These now start folded to a one-line summary and open on a tap of the title:
  - spectral events table;
  - air mass;
  - refraction;
  - 24 h stats;
  - space weather;
  - cosmic radiation.
- Some start open when there is something worth seeing: refraction when there is ducting, space weather when any storm level is above 0, and cosmic radiation while flying.
- Open or closed is remembered until the app is closed.

The tab strip, compact header and section jump can't be tested on the PC (they need the app's native physics library), so check them on the phone:
- each tab opens with a tap;
- the header folds and unfolds, and a long-press opens the position card;
- each chip jumps to its section, including ones far down the tab;
- the folded cards open;
- in flight mode the flight card is at the top of Weather.

The main dashboard state file is now 263 lines, a little over your 250-line limit (it was already 258). I can move the header setting out of it if you want it back under.
---
I've built all four upgrades. Nothing is committed. `flutter analyze` reports no issues, all 482 tests pass (18 of them new), and the debug APK builds. Nothing has been run on a phone yet.

**1. Airport bias correction**
- The app finds the nearest airport within 100 km and compares its reports from the last 24 h with the forecast for that same spot. Recent hours count more.
- It applies that error to your temperature, dew point, humidity and wind. The correction is weaker the further and the higher or lower the airport is from you. It fades over about 12 h.
- Wind is only corrected within 25 km of the airport, and only when the model wind averages at least 5 km/h. In near-calm air the ratio hit its cap, which is why I added that minimum.
- Every screen that reads these values gets the corrected numbers, including the sun/moon physics that uses air temperature. The raw model values are still kept.
- It never applies to a saved city, and the switch "Correct with the nearest airport" turns it off (on by default).
- A new **STATION CHECK** card on the Weather tab shows the airport, how far off the forecast has been, the model temperature now next to the corrected one, and the switch.

**2. Skill-weighted blend**
- ECMWF, GFS, ICON and WeatherNext 3 are scored on their temperature error at the airport over 48 h. Better models get more weight.
- Each day's model details on the 7-day card now include "blend high° / low°" once there are enough airport reports.

**3. WeatherNext 3**
- It is now the fourth model in the 7-day comparison.
- The 48 h strip shows its 10–90 % temperature range under each hour, centred on the app's own temperature, plus a one-line summary of the widest range and the heaviest likely rain.

**4. Rain map vs PARDIG (observed rain)**
- The app downloads the newest complete PARDIG frame (about 1.2 MB). It compares it with the model's rain for the same time and works out how far the model's rain is out of place and how much too wet or dry it is.
- The forecast frames, arrival time and hourly chances are then shifted and scaled to match. PARDIG frames are about 4 h old, so only about half the correction is left by "now", and it keeps fading.
- The card gets a line such as "Checked against observed rain at 10:30: model 35 km too far SW, 20 % too wet; it had 74 % of the observed rain".
- The map gets two new switches: "Observed HH:MM (PARDIG)" and "Model as is".
- To make the comparison possible, the rain map now asks for 6 past hours instead of 1. The number of Open-Meteo calls stays the same.

**How I checked it**
- **PARDIG:** the decoder handled a real frame correctly. In tests the comparison recovered a known 1.5-cell shift and a ×0.5 intensity.
- **Airport and models:** I ran the new code on live answers for Zurich airport (LSZH). It found the forecast 0.3 °C too cold. The models ranked ICON 0.6 °C, WeatherNext 3 0.7, GFS 0.8, ECMWF 1.0 °C.
- **Network failures:** aviationweather.gov returned one 502 error, then worked on retry. The app treats a failure like that as a failed check and tries again 15 min later.

**Data use**
- **Station check:** 3–4 small requests every 3 h, only while the Weather tab is open.
- **WeatherNext 3:** one extra small request each time the 7-day forecast updates.
- **PARDIG:** about 1.2 MB at most every 3 h, Wi-Fi only. On mobile data the card shows a "Use mobile data" button for a single download.

The app needs one new permission, `ACCESS_NETWORK_STATE`, to tell Wi-Fi from mobile data. It also has its own small native decoder for the PARDIG files, a copy of the official zstd library, which is BSD-licensed.

**Still to check on the phone:**
- the STATION CHECK card and the corrected temperature;
- the range numbers fitting under each hour on the strip;
- the PARDIG line on the rain-map card while on Wi-Fi;
- the "Observed (PARDIG)" switch on the map.

The PARDIG decoder has only run on the PC so far, not on the phone.
---

I found why rain could look pushed the wrong way and fixed it, along with five other forecast bugs, and added the three upgrades you picked. The analyzer is clean, all 464 tests pass (12 new) and the debug APK builds. I haven't tried it on the phone, and nothing is committed.

**Does rain get pushed in the opposite direction?** Partly yes, but not from a sign error. The wind direction, the motion matching, the animation step and the image orientation are all consistent. The causes were:
- **Motion search tied to the wind:** rain motion was only searched within ±40 km/h of the wind at about 3 km up. When rain really moved otherwise (a retreating front, rain held by hills, showers steered by low-level wind), it got the wind's motion instead. I measured it: the rain as a whole still moved roughly the right way, but in lurches. Meanwhile the fading copies of each hour and the ragged edges slid the wrong way, which is likely what you noticed.
- **Ragged edges:** they drifted with the average motion of the whole map. Around a low, where one side moves against that average, edges crawled backwards over the rain.

**Fixed:**
- **Motion search:** it now covers up to ±150 km/h in any direction, and the wind only breaks ties.
  - It also matches each hour back onto the one before; where the two directions disagree, it uses the neighbours' motion.
  - It now compares the shape of the rain, not its strength, so a shower growing in place is no longer read as spreading outward.
  - In the test, rain moving west against a westerly wind is now followed correctly. It drifts a steady 5 km per 10 min with no jump at the hour.
- **Ragged edges:** they now move with the rain under them, and carry on smoothly from one hour into the next.
- **Uneven hourly motion:** found during testing. The 50 km grid points cut off weak rain before the image was smoothed, so rain moving at a steady 30 km/h was drawn stepping 28, 38, 17 km per hour. The cut-off now happens after smoothing, and the steps are even.
- **Snow, app-wide:** it was 10× too small. Open-Meteo's 7 cm of snow equals 10 mm of water, but the code read it as 1 mm. Now the map draws snow colours, and the Weather tab's snow type, hourly icons and statistics count snow correctly. One shared constant is in [snow_ratio.dart](lib/core/weather/snow_ratio.dart).
- **Overcast shown as rain:** thick cloud with no precipitation was drawn as rain and gave "Rain over you now". Rain now needs at least 0.1 mm/h.
- **Smaller ones:** east–west distances now account for latitude, and a missing wind value takes the neighbours' wind instead of calm.

**More powerful methods, using only the data already fetched:** between the model's hours the map is filling in a weather model's forecast, and nothing can predict past its last hour, 7 h ahead. The worthwhile gains were in how the hours are joined, which the fixes above cover, plus the three upgrades:
- **Chance of rain per hour:** six chips on the card, from the share of rain within 30 km through each hour.
- **Compare with the last fetch:** the previous download is kept in `rain_map_prev.json`, and the card shows how well the two agree on where it rains within 150 km.
  - Open-Meteo often serves the same model run for hours; then the card says so instead of showing a fake 100 %.
  - When the runs differ, the older one also counts in the hourly chance, at one third weight.
- **Building / weakening:** a card line about the rain within 100 km over the next 3 h, with a 10 %-per-hour threshold. It doesn't change the animation.

The heavier nowcasting methods (stochastic radar extrapolation, machine-learning nowcasts) need radar data and trained models, so they add nothing here.

Two settings ended up different from the plan, after testing: the pull towards the wind is weaker, because the planned value slowed the estimated motion by about 18 %. And "building / weakening" is measured as a share of the rain, because an absolute measure hid clear growth.

**Speed:** on a synthetic field with rain everywhere, measured on the PC, the map frames take about 2.1 s (they took about 1.5 s before). The card summary takes 0.4 s, or about 1 s when there is a previous fetch to compare. Both run in the background, so the screen doesn't freeze.

**To check on the phone:**
- Rain moves smoothly without hourly jump-backs, and the edges move with it.
- A grey overcast with no rain shows as cloud only.
- The chance chips, the building/weakening line and the comparison line appear on the card once a second fetch exists, at least 30 min after the first.

**New code:** [flow_search.dart](lib/features/rain_map/logic/flow_search.dart), [noise_phase.dart](lib/features/rain_map/logic/noise_phase.dart), [rain_chance.dart](lib/features/rain_map/logic/rain_chance.dart), [run_compare.dart](lib/features/rain_map/logic/run_compare.dart), [growth_decay.dart](lib/features/rain_map/logic/growth_decay.dart), [rain_chance_strip.dart](lib/features/rain_map/presentation/rain_chance_strip.dart), plus the tests in [rain_motion_test.dart](test/features/rain_map/rain_motion_test.dart). Changed: the other rain-map files, the three Weather/forecast snow files, and the snow tests, whose data assumed the old wrong ratio.
13dec:

The Moon drawing on the LUNAR ASTROMETRY tab now takes the colour the Moon has from the shown position, with a switch to turn it off. The analyzer is clean, all 452 tests pass, and the debug APK builds with the new colour function inside the native library. I haven't tried it on the phone yet, and nothing is committed.

**How the colour is worked out.** No Moon-colour method existed, so I added one to the app's existing sunlight model (the one behind the golden-hour colour, in `photography.cpp`).
- **Light source:** sunlight, made slightly redder because the lunar surface reflects more red than blue. The amount comes from the Moon being measurably redder than the Sun (colour index B−V 0.92 against 0.65).
- **Atmosphere:** the light then passes through your local air along the Moon's line of sight, using the same air data as the golden-hour colour: pressure, temperature, haze and ozone.
- **Position:** it uses the Moon's height above the horizon for the shown position, so a saved city or coordinates you set work too.
- **Total lunar eclipse:** the light is also filtered through Earth's atmosphere at the planet's edge, which gives the copper-red colour. During a partial eclipse the normal colour is kept, because the bright part dominates what you see.

**Colours it gives**, checked by compiling the C++ on the PC with clear air:

| Moon | Colour | Colour temperature |
|---|---|---|
| 60° up | warm white (255, 216, 174) | 4,190 K (moonlight is usually quoted near 4,100 K) |
| 15° up | cream | 3,520 K |
| 5° up | orange | 2,550 K |
| 0.5° up | deep red-orange | 1,320 K |
| Total eclipse, 40° up | copper red (255, 119, 0) | — |

More haze makes it warmer.

**On the tab:**
- The colour is applied to the lit surface of the Moon drawing. The fallback phase icon gets it too; the calendar icons stay grey.
- Under the drawing there's a switch row, "Moon colour as seen from here", with a colour dot and one detail line, for example "#FFD8AE · 4189 K · 60.0° up". It says so when the Moon is below the horizon (then it's drawn in its horizon colour) or in a total eclipse.
- The switch is on by default and is remembered after a restart.

**Limits:**
- **Daytime Moon:** in daylight the blue sky in front of the Moon makes it look paler than the model shows. The model gives the colour of the moonlight itself.
- **Eclipse darkness:** how dark a total eclipse gets depends on clouds along Earth's edge, so only the colour is modelled, not the darkness.
- **Grazing height:** for totality I used light grazing Earth at 8 km up. It's a typical value I picked (higher gives orange, lower a deeper red), not a measured one.

To check on the phone: the Moon gets warmer the lower it is, the switch turns the colour off and on and survives a restart, and picking a saved city changes the colour.

Changed or added:
- **C++:** [photography.cpp](android/app/src/main/cpp/photography.cpp) (new `moon_colour`).
- **Native bridge:** [physics_ffi_types.dart](lib/core/physics/physics_ffi_types.dart), [physics_engine.dart](lib/core/physics/physics_engine.dart), [physics_engine_bindings.dart](lib/core/physics/physics_engine_bindings.dart), [physics_engine_moon.dart](lib/core/physics/physics_engine_moon.dart).
- **New Moon files:**
  - [moon_colour.dart](lib/features/moon/models/moon_colour.dart): the colour and when to work it out again;
  - [moon_colour_runtime.dart](lib/features/moon/state/moon_colour_runtime.dart);
  - [moon_display_store.dart](lib/features/moon/data/moon_display_store.dart): the saved switch;
  - [moon_colour_logic.dart](lib/features/moon/logic/moon_colour_logic.dart);
  - [moon_colour_row.dart](lib/features/moon/presentation/moon_colour_row.dart).
- **Drawing:** the two Moon drawings ([moon_disc_painter.dart](lib/features/moon/presentation/moon_disc/moon_disc_painter.dart), [moon_glyph_painter.dart](lib/features/moon/presentation/moon_glyph_painter.dart)) and their widgets ([moon_disc_view.dart](lib/features/moon/presentation/moon_disc/moon_disc_view.dart), [moon_phase_glyph.dart](lib/features/moon/presentation/moon_phase_glyph.dart)) take an optional colour.
- **Wiring:** [moon_page.dart](lib/features/moon/presentation/moon_page.dart), [dashboard_state.dart](lib/features/dashboard/state/dashboard_state.dart) (one new field in place of a leftover comment), [dashboard_screen.dart](lib/features/dashboard/presentation/dashboard_screen.dart), [moon.dart](lib/features/moon/moon.dart).
- **Test:** [moon_colour_test.dart](test/features/moon/moon_colour_test.dart).
---

I've made all the fixes from the plan, deleted the unused code and cleared every lint. `flutter analyze` now reports no issues (it was 106), all 448 tests pass (2 of them new), and the debug APK builds. Nothing has been tried on the phone yet, and nothing is committed.

**What the analysis found:**
- **C++:** no bugs. All 16 functions the Dart code calls match their C++ definitions argument by argument, and every result buffer is big enough. Five C++ functions are never called from Dart (`eph_state`, `eph_apparent_vector`, `eph_icrs_to_date`, `eph_close` and the test hook `photography_sky_probe`). They're about 30 lines in total, so I left them in.
- **Dart:** no file is unused, all controllers, timers and subscriptions are disposed, and no `print` writes the location to the log. The problems it did find are below.

**Display bugs fixed:**
- **Rain map controls:** the time / play / Rain / Cloud row was about 1 dp too wide for a 360 dp phone, so it overflowed there and with larger fonts. The time text now shrinks with "…" instead.
- **48-hour strip:** its height was fixed, so it overflowed when the phone's font size is about 1.3× or more. The height now grows with the font size.
- **Flight-lock label:** it said "locked on above 275 km/h", but the real rule is above 450 km/h, or above 275 km/h when higher than 2,500 m. The flight card and the button's tooltip now say that; the card text is allowed to wrap.

**Logic bugs fixed:**
- **Forecast check:** if the airport request failed after you moved, it could still use an airport from your old position, hundreds of km away. Airports more than 150 km from you are now ignored (new test).
- **Airport request near ±180° longitude:** the search box could go past ±180°, which makes a bad request. It's now clamped.
- **Rain map near ±180°:** a position just across the date line from the map's centre fell off the grid. Fixed (new test).
- **Aurora card:** a damaged saved copy of the space-weather data, or a feed in an unexpected format, could stop the aurora updates until the app restarted. Either case now counts as an ordinary failed fetch and is retried later.

**Unused code deleted (12 items):**
- `_moonRefraction` and the line that set it
- `kFlightLockMs`
- `checkMono`
- `styleJson()` and `styleUrl`, plus the import only they used
- `isAnyBusy`
- `asCached()`
- `hasRadiance`
- `farMcd` and `ringEdgesKm`
- `ovalEdge`
- `inEuAqi` and `inUsAqi`
- `layeredAvailable`
- `computedAt`

I kept 4 tiny unused items because they document data: `Pchip.xMin`/`xMax`, `isAboveHorizon`, `superiorFold` and `kO3FirstNm`.

**Lint cleanup (no change in behaviour):**
- `withOpacity` → `withValues(alpha:)` in 21 places.
- `Switch.activeColor` → `activeThumbColor` in 3 places.
- `print` → `debugPrint` in 17 places.
- Missing braces added and `const` added where the analyzer asked.
- 3 unneeded `!` removed and a few single-line fixes.
- The two moon files keep their short formula names (`T`, `D`, `M`, `JDE`…) so the formulas still match the astronomy book they come from. Those files now have a comment and an "ignore" line for that rule.

Files with Windows line endings kept them. All files stay under about 250 lines.

To check on the phone: the rain map panel and the 48-hour strip with the system font at its largest (there should be no yellow-and-black overflow stripes), and the flight card's "locked on" text.
---
Here is everything I've changed, added or deleted. All of it is uncommitted on `feature-first-refactor`.

## Latest round: the six additions

**New files**
- **`lib/features/rain_map/` (whole new feature):**
  - `data/rain_map_service.dart`;
  - `models/rain_map_grid.dart`;
  - `logic/` — `field_grid`, `rain_score`, `motion_field`, `advection`, `edge_noise`, `rain_palette`, `rain_map_frames`, `rain_arrival`, `rain_map_policy`, `rain_map_logic` (part);
  - `state/` — `rain_map_runtime`, `rain_map_player`;
  - `presentation/` — `rain_map_layer`, `rain_map_controls`, `rain_map_card`, `rain_map_section` (part);
  - `rain_map.dart` (barrel).
- **`lib/features/forecast/`:**
  - `data/` — `json_file_store`, `model_spread_service`, `climate_normal_service`;
  - `models/` — `daily_forecast_day` (split out of `daily_forecast`), `model_spread`, `climate_normal_data`;
  - `logic/` — `model_confidence`, `climate_normal`, `hourly_outlook`, `snow_outlook`;
  - `presentation/` — `forecast_day_row`, `hourly_strip_card`, `snow_card`, `hourly_snow_section` (part).
- **`lib/features/pressure_trend/`:**
  - `data/metar_service.dart`;
  - `models/` — `metar_report`, `forecast_check_result`;
  - `logic/` — `forecast_check`, `forecast_check_sources`, `forecast_check_logic` (part);
  - `presentation/forecast_check_card.dart`.
- **Tests:**
  - `test/features/forecast/hourly_snow_test.dart`, `confidence_normal_test.dart`;
  - `test/features/pressure_trend/forecast_check_test.dart`;
  - `test/features/rain_map/rain_map_test.dart`.

**Changed files**
- `weather/data/wx_variables.dart`: the hourly request now asks for 1 past day + 3 days (was 0 + 2).
- `trip_pack/data/trip_pack_service.dart`: trip packs keep no past day (`pastDays: 0`).
- `forecast/data/forecast_service.dart`: adds `past_days=1` and the hourly freezing level.
- `forecast/models/daily_forecast.dart`: adds yesterday and the freezing-level series; save format v2, which still reads v1 copies.
- `forecast/presentation/forecast_card.dart`: confidence chips, the yesterday / normal line, rows moved into `ForecastDayRow`.
- `forecast/presentation/forecast_section.dart`: passes the model and normal data to the card.
- `forecast/logic/forecast_logic.dart`: fetches the models with the forecast, adds the climate-normal check, and calls the forecast-check and rain-map ticks.
- `forecast/forecast.dart`: the barrel exports the new files.
- `weather/state/weather_runtime.dart`: fields for the models and the climate normal.
- `pressure_trend/state/pressure_trend_runtime.dart`: fields for the airport reports and the check result.
- `pressure_trend/pressure_trend.dart`: the barrel exports the new files.
- `street_map/presentation/street_map_page.dart` and `widgets/street_map_view.dart`: optional `initialZoom`, `title`, `extraLayers` and `extraPanel`.
- `dashboard/presentation/dashboard_screen.dart`: new imports (isolate, hourly_mean_curve, rain_map) and 4 new parts.
- `dashboard/state/dashboard_state.dart`: the `_rmRt` field.
- `weather/presentation/weather_page.dart`: the new cards and their order.
- Tests: `test/features/weather/weather_test.dart` and `test/features/trip_pack/trip_pack_test.dart`, updated for the new day counts.

## Previous round: gold highlights, spectral chips, 7-day forecast, extra weather values

**New files**
- `lib/core/ui/everyday_style.dart`.
- `forecast/` — `forecast_service`, `daily_forecast`, `forecast_policy`, `wmo_weather`, `today_sun`, `forecast_logic`, `forecast_card`, `forecast_section`, barrel.
- `weather/logic/air_comfort.dart`, `weather/logic/night_outlook.dart`.
- `weather/presentation/widgets/wx_now_card.dart`, `weather/presentation/wx_now_section.dart`.
- Tests: `test/features/forecast/forecast_test.dart`, `test/features/weather/night_outlook_test.dart`.

**Changed files**
- `core/ui/info_line.dart`: `labelColor` and `captionColor`.
- `dashboard_cards.dart`: the `highlight` option.
- `shared_header.dart`: gold temperature and pressure.
- `uv_meter_card.dart` / `uv_meter_content.dart`: gold UV number.
- `air_quality_card.dart`: gold labels.
- `precip_outlook_card.dart`: gold values.
- `air_moisture_card.dart`: gold values plus the new Comfort row.
- `sun_controls_section.dart`: chip row removed (moved, not deleted).
- `spectral_events_table.dart`: chips now sit on the table.
- `telemetry_panel.dart`: the "Paused…" status text.
- `telemetry_controller_test.dart`: adapted to the paused start, plus one new test.
- `weather_page.dart`, `weather_runtime.dart`, `dashboard_lifecycle_logic.dart`, `dashboard_screen.dart`, `weather.dart`: wiring.

## Earlier rounds this session (still uncommitted)
- **Telemetry tab:** `lib/features/telemetry/` plus the native files `TelemetryChannel.kt`, `TelemetryGnss.kt`, `TelemetrySensors.kt`, `TelemetrySystem.kt` and `MainActivity.kt`.
- **Speed is never rejected (Kalman filter loosened, raw GPS always on), motion bar:**
  - `flight/` — `ground_motion`, `motion_bar_text` (new), `flight_track_logic`, `flight_info`, `flight_banner`, `flight_card`, `flight.dart`;
  - `location/` — `fix_gate`, `fix_quality_logic`, `position_stream_logic`, `dead_reckoning_logic`, `coast_predictor`, `vertical_speed` (new), `location_runtime`, `radio_map_store`, `location.dart`;
  - `RadioScanner.kt`.
- **Other files changed in those rounds:**
  - `aq_source_logic`, `sea_source_logic`, `upper_source_logic`, `site_switch_logic`, `route_daylight`, `sky_route_daylight`;
  - `trip_pack_assembly`, `trip_pack_store`;
  - `atmosphere_logic`, `sky_source_logic`, `storm_source_logic`, `uv_source_logic`, `wx_hourly_data`;
  - `pressure_tendency`, `pressure_trend_logic`;
  - `dashboard_scaffold`, `dashboard_constants`, `sun_page`;
  - `pubspec.yaml`;
  - tests in `test/features/flight/` and `test/features/telemetry/`, plus `fix_quality_test`, `pressure_trend_test`, `route_daylight_test`, `wx_keep_test`.

## Deleted
- The duplicate debug APK in `build/app/outputs/apk/debug/`, after `cmp` confirmed it was identical (each build).
- A temporary probe test I created and removed straight away.
- No app logic was deleted.

- ---
12DEC2026:

I've added all six features to the Weather tab. The 446 tests pass, the analyzer shows only its 106 old notes and nothing new, and the debug APK builds. I haven't seen any of it on a phone yet, so the map's look and the live airport fallback are untested on a real device. Nothing is committed.

**New Weather-tab order:** Now → Next 48 hours → 7-day forecast → Rain & cloud map → then the existing cards. Mountains & snow sits under the precipitation card, and Forecast check under the pressure-trend card.

1. **Next 48 hours:** a sideways strip with temperature, rain chance and amount, snow, wind and a weather icon for each hour. It reuses data the app already downloads, now asked for 3 days ahead plus the past day at no extra cost. There's no wind arrow: the hourly data has wind speed only, no direction. Icons marked with a small dot were worked out from cloud and rain where the model gave no weather code.

2. **Rain & cloud map:** your methods, with three changes:
   - The rain score uses total precipitation instead of rain + showers, so snow bands show too. Cloud is drawn as its own grey layer so thin high cloud never looks like rain.
   - Movement starts from the wind at about 3 km height (700 hPa, the level that steers rain) and is then corrected by optical flow, which matches each model hour against the next.
   - Your padding formula: because the model gives a new picture every hour, each pixel only has to be traced back 1 hour, so the padding is about 150 km instead of 600+ km. The map is sharp within about 350 km and fades out to 500 km.
   
   The Weather-tab card says where the nearest rain is, how it's moving and when it reaches you. **Open map** shows it animated over the street map for the next 6 hours, with a time slider, play, Rain/Cloud switches and a colour legend. Building the 37 frames takes about 1.6 s on this PC in debug mode, in the background.
   
   **Cost:** each refresh asks for 317 grid points. It updates at most hourly and only while you're on the Weather tab, so expect up to about 317 Open-Meteo calls per hour of use, against a free limit of 10,000 a day. The Refresh button works at most every 30 min.

3. **How sure the forecast is:** each day in the 7-day forecast gets a High / Med / Low chip based on how well the ECMWF, GFS and ICON weather models agree. Tap a day to see each model's high and rain.

4. **Forecast check:** compares how much the pressure actually changed in 3 hours with how much the forecast said it would. It compares changes, not absolute values, because phone barometers are often 1–3 hPa off. The source is your barometer, otherwise the nearest airport report within 150 km, otherwise the estimate.
   
   **Your hypsometric question:** the formula is accurate. In the tests it matches the standard-atmosphere table within 0.5 hPa at 500, 1,000 and 2,000 m, and GPS height error adds about ±1–2 hPa. But a pressure computed from the forecast can never disagree with the forecast. So without a barometer the airport is the real check, and the formula-only fallback gives the "estimated local pressure" with no verdict. Airport reports come from aviationweather.gov; the app sends it only a box around your position.

5. **Yesterday and normal:** the Today line reads like "High 9° · 3° warmer than yesterday · 5° above normal for 13 Dec", and later days get a small ± against normal. The normal is the 1991–2020 average for that place, fetched as 30 small requests about once a week or after you move 50 km.

6. **Mountains & snow:** shows the freezing level now and its 24-hour range, the snow line, how far you are above or below them, new snow and snow depth, and warns "Snow possible at your height" when that applies.

**Changes from the plan:**
- The hourly strip and the snow card live in the `forecast` feature rather than `weather`, because the weather feature never imports other features.
- I made the map's edge noise stronger (0.6 instead of 0.35). At 0.35 it would shift edges by at most about 0.09 on the rain score, too little to see.

The APK is at `build\app\outputs\flutter-apk\app-debug.apk`. I deleted the identical second copy as before.

---
Everything is in: the Telemetry check, both edits, the 7-day forecast and all four extra values. All 414 tests pass, the analyzer shows the same 106 old notes as before (nothing new), and the debug APK builds. Nothing is committed yet.

**Telemetry paused on start:** it works. Nothing reads the sensors until Resume is tapped, so opening the app causes no lag spike. I found one wrong label: before the first Pause, the status said "Live · 5 Hz" while nothing was running. It now says "Paused · tap Resume to start the live feed". I updated the Telemetry tests for the paused start and added one that checks nothing listens until Resume.

**Edits**
1. **Colour chips:** the colour chips now sit at the top of the spectral dispersion table, right above the colour list. They work as before. With no colour selected, the table says "Tap a colour above to compute its sunrise and sunset."
2. **Golden yellow:** only these values are gold; every other colour is unchanged:
   - temperature and pressure in the header;
   - the UV number;
   - the precipitation headline, NOW, CHANCE, Starts and Stops;
   - temperature, feels like, humidity and dew point;
   - the new values below.
   
   The air-quality numbers and the UV risk word keep their colours, and their labels are gold, as you chose.

**Additions**
- **7-day forecast (Weather tab):** one row per day with the weather in words, low and high, rain chance and amount, wind and gusts with direction, and max UV.
  - It updates on its own when you've moved 50 km or the data is 6 hours old.
  - The Update button works once every 30 minutes; while it's locked it shows "Again in N min".
  - A failed update is retried after 5 minutes at the earliest.
  - The last forecast is kept for offline use and shown if you're within 50 km of where it was fetched.
  - In flight mode it does not update on its own (at cruising speed, the 50 km rule would fetch every few minutes). The Update button still works.
- **Now card (top of the Weather tab):**
  - wind with its Beaufort name, cloud cover in words, and visibility;
  - cloud base, both above the ground and above sea level;
  - tonight's low and when it happens, plus frost and fog risk until 09:00.
- **Comfort:** a new row on the air-moisture card that says how humid it feels, from dry to oppressive, based on the dew point.
- **Today row of the forecast:** sunrise and sunset, using the app's own terrain-aware times, plus day length and how it changed since yesterday. Polar day and polar night are labelled.

New tests are in [forecast_test.dart](test/features/forecast/forecast_test.dart) and [night_outlook_test.dart](test/features/weather/night_outlook_test.dart). They cover the 50 km, 6 h and 30 min rules, reading the forecast data, the weather words, frost and fog, cloud base and the comfort levels.

**One limitation:** "tonight" ends at 09:00 on the phone's clock. If you're viewing a saved city in another time zone, that cut-off can be a few hours off.

The APK is at `build\app\outputs\flutter-apk\app-debug.apk`. I deleted the identical second copy the build leaves in `build\app\outputs\apk\debug`.
---

Pause now stops the feed, and the Telemetry tab has an update-rate option (0.2, 0.5, 1, 2 or 5 Hz). All 395 tests pass, the analyzer is still at its usual 106 issues, and the debug APK builds. I haven't tried it on a phone yet. Nothing is committed.

**Why Pause didn't work:** pressing Pause only stopped the panel from asking for a redraw. New data kept arriving underneath. The dashboard redraws itself at least once a second (clock tick, every GPS fix), and each redraw showed the latest numbers.

**Pause now:**
- Stops the feed itself, so the phone's sensor, GPS and Wi-Fi listeners switch off.
- Freezes the app's own lines under the location section too.
- Shows "Paused: feed stopped, values from HH:mm:ss"; Copy all copies the frozen values.
- Stays paused if you swipe to other tabs and back; only Resume restarts it. To make that work, the dashboard now owns the telemetry controller, so the setting isn't lost when the page is rebuilt.

**Update rate:**
- Chips under the Pause / Copy all row. The phone measures at the rate you pick, not just redraws at it: every sensor is asked to sample at that interval and one batch is sent per interval.
- Changing the rate restarts the feed at the new rate. If you change it while paused, it takes effect on Resume.
- Your choice is saved and kept after restarting the app; the default is 5 Hz.

**Limits I couldn't remove:**
- **Sensor rate:** Android treats the requested rate as a hint, so a sensor may still report faster. Only the latest value per interval is sent, so the screen updates at your rate either way.
- **GNSS satellite data:** updates about once a second at any setting, because the receiver hardware sets that. Below 1 Hz the phone's own GPS fix request is slowed to match your rate.
- **Wi-Fi and cell towers:** scanned at most every 5 s, because Android throttles Wi-Fi scans.

**Worth checking on the phone:**
1. Press Pause: the numbers stop, including the timestamps and the app lines. Press Resume: they move again.
2. At 0.2 Hz, values change every 5 s and the per-sensor Hz figures drop towards 0.2.
3. The rate you picked is still selected after restarting the app.

----



The Telemetry tab and the always-on motion bar are built. The analyzer is unchanged at its 106-issue baseline, all 376 tests pass (29 of them new), and the debug APK builds. I haven't tried it on a phone yet, and nothing is committed.

**Motion bar (top of every tab, flight mode on or off)**
- **On the ground:** grey bar showing what you're doing (STILL / ON FOOT / VEHICLE), km/h, track with compass direction, and metres above sea level. When standing still it shows "0 km/h · track --".
- **In flight mode:** the green bar as before, now with km/h and knots, feet and metres, and "locked on".
- **Not live:** when the position is estimated rather than from GPS, the bar adds where it comes from (e.g. COASTING), so it isn't mistaken for live data.
- **Saved city shown:** the bar starts with "PHONE" and shows the phone's own movement and altitude, not the city's.
- **Climb rate:** shown when you're clearly going up or down: m/s on the ground, ft/min in flight. GPS heights jump by metres from one fix to the next, so it averages over the last 10 seconds and stays hidden unless the change is clearly bigger than that noise. Otherwise it would flicker while you stand still.

**Telemetry tab (between Weather and Sun)**
- **Flight card:** in flight mode it sits at the top. It moved here from the Sun tab, unchanged.
- **Sensors:** every sensor on the phone with its values exactly as Android delivers them, plus accuracy, timestamp and measured update rate. Each has a grey note below with plain values (g-force, tilt, compass heading, °/s, field strength, height from pressure, light level, dew point). A folded "Spec" section holds Android's details for that sensor.
- **No health sensors:** heart rate, heartbeat, off-body detection and similar vendor sensors are filtered out on the Android side and again in the app. They are never listened to and never listed as missing.
- **Not on this phone:** a list of standard sensors the phone lacks, each with a line on what that costs you.
- **GNSS:** each satellite (signal strength, elevation, azimuth, used in fix, frequency band), the receiver clock, and raw measurements.
- **Raw location fixes:** one per source (the GPS chip, and "passive" fixes other apps requested), plus the app's own check on its last fix and the motion it detected.
- **Battery and power, clocks, device, Wi-Fi and cell towers:** radio data is shown on the phone only, never sent.
- **Notes for what the phone can't report:** e.g. no raw GNSS measurements, no battery current reading, Wi-Fi scanning off, no SIM.
- **Copy all** puts every value on the clipboard as text. **Pause** freezes the numbers so you can read them.
- **Battery cost:** the tab listens to the sensors and GPS only while it's on screen and the app is in front, and stops when you swipe away or leave the app.

New code is in `lib/features/telemetry/`, plus 4 Kotlin `Telemetry*.kt` files in the Android app folder. The motion-bar text is in [motion_bar_text.dart](lib/features/flight/logic/motion_bar_text.dart) and the climb rate in [vertical_speed.dart](lib/features/location/logic/vertical_speed.dart).

**Worth checking on the phone:**
1. Swipe to Telemetry and confirm the values update.
2. Swipe away and check that battery use goes back to normal.
3. With flight mode on, check the card appears above the raw data.
4. Stand still and check the bar doesn't show a climb rate.

---
11 DEC2026:

v4.1.0:
I fixed everything from the review except the backup item (S4), which you declined. All 347 tests pass (8 of them new, written for these bugs), the analyzer is unchanged at its 106 old issues, and the debug APK builds. Nothing has been tried on a phone yet, and the changes aren't committed.

**Blockers fixed**
- **False "seek shelter" pressure warnings:** a quick height change the satellites didn't see used to read as a storm. Examples are a lift, stairs indoors, a drive uphill while the app was closed, or climbing in a plane before flight mode. Two changes:
  - The trend now treats a sudden jump as a height change and removes it: more than 2 hPa within 15 minutes, or a rate faster than 6 hPa per hour. Real weather is never that fast, and a test confirms a genuine fall of 4 hPa in 3 hours still shows "storm risk".
  - After reopening the app, the first pressure reading waits for a fresh satellite fix, up to 2 minutes.
- **Offline weather stuck on old data:** with the app open, the rain, storm, sky, UV, air-quality and upper-air cards kept any forecast within 100 km, even after it ran out, and never switched to a nearer trip-pack point. Now a trip-pack point is only kept within its own radius, and expired data is replaced by the saved copies. Sea data is the exception: past its end it still feeds the tide prediction, so it's kept.

**Should-fix items fixed**
- **Coasting from an old state (S1):** after pausing, or returning from a saved city, the app could "drive on" from a speed measured before the pause. The vehicle tracking now resets in both cases.
- **Coasting into a garage (S2):** by road, coasting now needs more than 29 km/h. A car slowing into an underground car park or a train stopping no longer drifts on. Aircraft are unaffected.
- **Night departures (S3):** leaving at 02:00 used to show "10 h after dusk, leave by yesterday". It now says "It is already dark at B when you leave: you arrive in the dark at any speed (light there again Fri 06:12)".
- **Freeze while saving a trip pack (S5):** reading, merging and writing the forecast data now happens in the background instead of on the screen's thread. The helper functions moved to a new file, [trip_pack_assembly.dart](lib/features/trip_pack/data/trip_pack_assembly.dart).

**Smaller fixes**
- Starting step-based tracking twice could leave the compass and step sensors running (battery drain). It now stops any earlier run first.
- A trip pack read that was in progress while a new pack was saved could hide the new pack until a restart. Fixed.
- The hotspot filter now drops only phones' default hotspot names, so places like "Galaxy Hotel" or "Pixel Cafe" can still be learned.
- The Wi-Fi/cell map is now saved in the background when the app is paused.
- The route daylight block no longer breaks on an empty stop list, and stops past D get letters too.
- The live "standing still: averaged" line is no longer amber like a warning.
- The flight-lock message that still said "275 km/h" now matches the new rule.

**Not changed (S4):** Android's default backup still copies the saved fixes, pins and the Wi-Fi/cell map to your Google Drive backup. The app's text describing the Wi-Fi/cell map as staying on the phone is therefore not quite true.

**To check on the phone:**
1. Ride a lift 10 or more floors: the pressure card should stay "steady".
2. Pause the app, drive somewhere, then reopen it indoors: no "COASTING" line should appear.
3. Set a 02:00 departure: you should see the "already dark" message.
4. Offline with a trip pack, set the pin 60 km further along the route: rain and storm should show the nearer point.
----


All four offline-traveller additions are built. The analyzer is unchanged at 106 issues (all old ones), all 325 tests pass, and the debug APK built (`build/app/outputs/flutter-apk/app-debug.apk`). Nothing has been tried on a phone yet, and the trip pack download has never run against the real Open-Meteo servers. Nothing is committed.

**1. Trip pack** (on the sky screen's route card)
- **What it saves:** a button saves forecasts along routes A–D: up to 60 points, at least 25 km apart, every stop included. That covers weather, rain, storms, heat and wind for 7 days, UV for 5 days, and sea data at up to 30 coast points (31 days back plus 7 ahead).
- **Download:** a checkbox adds terrain tiles, with a size estimate. Downloads can be paused and resumed, and a new pack replaces the old one in one step.
- **Using it offline:** when there is no saved forecast near you, or it no longer covers the current hour, the rain, storm, heat, UV and tide cards switch to the nearest trip point automatically. The weather code doesn't depend on the trip pack; the link is made at app start in [main.dart](lib/main.dart).
- **Air physics:** trip data is accepted however old it is, as long as you're within the point's radius and it still covers the current hour.
- **Labels:** offline data now says where and when it came from, e.g. "trip forecast (downloaded 2 d ago), point 9 km away" instead of just "saved copy".

**2. Barometer storm warning** (Weather page, above the lightning card)
- A reading is taken every 5 min while the app is open, plus one at pause and resume, and the last 36 h are kept on the phone.
- The 3-hour trend is corrected for height changes and for the twice-daily air-pressure cycle. Classes run from "steady" up to "falling very fast, seek shelter". There's also a 24 h change, a chart, and a Zambretti forecast at latitudes above 30°.
- Height only comes from real satellite fixes. Dead reckoning works out height from this same barometer, so using it would cancel out the weather trend.

**3. Daylight vs distance** (route card)
- It shows the light at each stop on arrival and the km where the sun sets and where civil dusk falls.
- If you'd arrive after dusk, a warning gives the average speed needed, or the time to leave by.
- It uses the same departure time and speed as the dark-sky block, and works even without the night-light data.

**4. Offline fallbacks and emergency position card**
- **UV:** with no UV data downloaded, the card shows the clear-sky UV now and today's peak, using an assumed ozone level.
- **Tides:** past the end of the saved data, tides are predicted from a fit to it, labelled "PREDICTED".
- **Position card:** tap latitude or longitude in the header. It shows decimal degrees, degrees-minutes-seconds, a Plus Code, height above sea level, where the position came from and how accurate it is, and the distance and direction from the nearest saved route stop or city. One button copies it all for a text message.

**Worth knowing:**
- A test of mine failed at first because I'd expected the wrong Plus Code. I worked the code out by hand and the encoder was right, so I fixed the test.
- `dashboard_state.dart` grew from 255 to 256 lines, one field for the barometer history. Everything else I touched stays under 250 lines.

**To check on the phone:**
1. Save a trip pack while online, then switch to airplane mode and set a pin more than 100 km along the route. The cards should show "trip forecast…".
2. Leave the app open for about 1.5 h to see the pressure trend appear. Walking up stairs shouldn't change it.
3. Pick a slow speed so the route ends after dusk. The amber or red warning should appear.
4. Tap latitude, copy the card, and paste it into a message.


---
The sky screen now opens without GPS. The saved map, routes A–D, dark sky along route (with "Now" or a set departure) and the path view all work offline or underground. All 298 tests pass, the analyzer shows no new issues, and the APK builds. I haven't tested it on a phone, so the sensor parts (step detector, compass, satellite status) are untested on real hardware. Nothing is committed.

**What was wrong:** the sky screen and street-map buttons did nothing until the app had a GPS fix and weather data. On startup the app waited up to 20 s for a fix, then for a fix that might never come. With location off or permission denied it never got a position at all.

**What happens now:** the app uses its best estimate straight away and keeps trying for GPS in the background. The first real fix replaces the estimate and the weather is fetched again for the real place. Estimates, best first:

1. **Dead reckoning:** after 20 s without GPS, if the last fix is under 30 min old, the position moves with your steps. It uses the phone's step detector (asks once for "Physical activity" permission, falls back to the accelerometer), the compass corrected to true north, and the barometer for floors. The uncertainty grows as you walk; it stops after 3 km or 45 min.
   - **In a vehicle** (last speed above 3 m/s, e.g. an underground train), it doesn't count steps. It shows the last fix with an uncertainty that grows with speed × time.
2. **"I am here" pin:** long-press the sky map, then confirm. The accuracy comes from the zoom level. It lasts until a real fix arrives (or 12 h) and can be cleared from the header or the map.
3. **Last stored fix:** the app now saves its own last fix to a file, so it survives reboots. It also reads Android's last known location from every provider, not just one. A fix taken in another time zone is skipped, because the phone has travelled.
4. **Saved offline path or map:** used only if it fits the phone's current time zone.
5. **Time zone city**, or the **SIM country** if the zone is generic (UTC). These are coarse (±500 km or more).
6. **Nothing at all:** you're asked to type coordinates. If you skip, the screen still opens, and routes with typed stops still work.

**Where you'll see it:**
- The header gets an amber line such as "LAST FIX · ±20 m · 2 h old · GPS: no satellites (indoors / underground?)".
- The sky map's position line shows the source and its uncertainty.
- A "My location" route stop says where its position comes from. With a coarse source it suggests typing the stop instead.

**GPS itself:**
- Satellite counts are shown while there's no fix, so you can tell "underground" from "weak signal".
- If the usual location provider fails, or doesn't deliver while satellites are being used, the app switches to Android's own GPS provider.

**Limits:**
- Dead reckoning follows the direction the phone points. With the phone in a pocket or bag the direction can be wrong, though the uncertainty shown allows for 15° or more of heading error.
- When online without GPS, weather is fetched for the estimated place and refreshed at the first real fix. That's the same as the app's existing last-known-position behaviour.
- The time-zone and country table was built once, while developing, from the IANA tz database by a new script (`tools/tz/gen_tz_coordinates.py`). The app never downloads it.
- I didn't add a test for opening the sky screen with no weather data yet, because that code is private to the dashboard. It's covered by the analyzer only.

**What to check on the phone:**
- **Airplane mode, cold start indoors:** the "LAST FIX" line appears at once and the sky screen opens with the saved map, routes and dark sky along route.
- **Location switched off:** the same, with a stored-fix or time-zone label.
- **Walking indoors with GPS lost:** "DEAD RECKONING" appears and the position moves with your steps.
- **Long-press on the map:** sets the pin.
- **Going outside:** the live fix takes over.

New code is in [lib/features/location/](lib/features/location/), with the Android side in [LocationFallbackChannel.kt](android/app/src/main/kotlin/com/arse/precision_sun_tracker/LocationFallbackChannel.kt). The tests are in [test/features/location/](test/features/location/).
---
# 9 DEC 2026:

The lightning model now works the way you described. The chance is p = T × (0.4 + 0.6 × I), capped at 95 %. All 284 tests pass, the analyzer shows no new issues, and the debug APK built. Nothing is committed.

**Your reported cases now give:**

| Case | Old | New |
|---|---|---|
| Dry tropical morning (CAPE 2000, LI −3, no rain or ascent, 5 % rain chance) | ~39 % | under 1 %, reason "no rain signal (5 %, no showers)" |
| Active convection (80 % rain chance, 3 mm showers, thunder code 95, deep cloud, 20 m/s shear) | — | 95 % (the maximum) |
| Same, but without the thunder code (how ECMWF often reports it) | — | about 86 % |
| Stable frontal rain (CAPE 50, LI +3, 90 % rain chance) | — | 3 % |

**What changed:**
- **New forecast variables:** the storm request now also fetches showers, precipitation probability, weather code, mid cloud and 500 hPa wind. It is still a single request of 10 variables. High cloud and the 10 m wind come from the air and sky requests, which already run alongside it. Vertical velocity now uses 700 and 500 hPa only; 850 hPa is dropped.
- **Hourly values are not smoothed:** showers, rain chance and weather code are read for the hour they belong to. The weather code is a category, so averaging between hours would make no sense.
- **Trigger T:**
  - Rain chance is the anchor, scaled by showers (full effect at 1.5 mm).
  - Thunder codes add 0.35 and heavy-shower codes add 0.15, but neither is required.
  - Mid or high cloud is needed: a clear sky at those levels cuts T to 15 %.
  - With no upward motion and no showers, the lift factor is 0.07 instead of 0.5. Any showers raise it to at least 0.5.
- **Intensity I:**
  - The CAPE scale changes with latitude: the tropical curve applies within 20° of the equator (1,500 J/kg → 0.20, 2,800 → 0.95), the old curve beyond 35°, and a blend in between.
  - CIN and lifted index still count.
  - Wind shear adds up to +30 % from 25 m/s.
- **Hard caps:**
  - 5 % when the rain chance is under 15 %, there are no showers and the weather code is below 80.
  - 3 % in stable air (CAPE under 150 J/kg and LI +1 or higher).
- **The card:** the headline now says what holds the chance down, including any cap. Below it, T and I are listed with each of their parts and the arithmetic.

**Limits:**
- Shear is worked out from wind speeds only, so it misses winds turning direction with height and can understate shear. The card says so.
- This is still an index, not checked against real lightning records.
- If a model leaves out precipitation probability, the rain part falls back to showers alone and the 5 % cap can't apply.

The core of the change is in [lightning_model.dart](lib/features/weather/logic/lightning_model.dart) and the new [lightning_factors.dart](lib/features/weather/logic/lightning_factors.dart). The card's breakdown is in the new [lightning_ingredients.dart](lib/features/weather/presentation/widgets/lightning_ingredients.dart). The tests are split between [lightning_test.dart](test/features/weather/lightning_test.dart) and the new [lightning_assessor_test.dart](test/features/weather/lightning_assessor_test.dart).

----



Sky Darkness refurbishment: VIIRS 2025 data, own skyglow model, light domes, tonight planner
Context
The Sky Darkness screen (lib/features/sky_brightness/, opened from the dashboard via _openSkyBrightness) has no real light-pollution data:

AtlasProvider expects assets/lp/atlas.bin, which was never built or bundled (there is no tools/ folder).
So every value comes from WalkerCityProvider: Walker's law over about 130 hard-coded cities, ±1 Bortle class at best.
The user wants:

Accurate post-2022 data (2025 preferred, like lightpollutionmap.info).
My own distribution (propagation) algorithm on the raw data.
Improvements I recommend.
Features that help the user.
Decisions made with the user:

Data: NASA Black Marble VJ146A4 2025 annual composite (NOAA-20), the source lightpollutionmap.info uses for 2020 onward. It is CC0 (verified: the LAADS archive has the 2025 folder for VJ146A4 and VNP46A4). The download needs a free Earthdata token, which the user provides. Only the build tool uses it; the app never does.
Delivery: bundled in the APK at 30″ (~0.9 km), lit pixels only (sparse), estimated 20–35 MB. Current assets are about 190 MB. The data is fully offline and worldwide. Sky brightness is computed on the phone by my propagation model.
New features: light domes & sources, and the tonight planner with Milky Way. Not included: find darker skies, the 2015 trend.
Calibration reference: Falchi et al. 2016 World Atlas (GFZ, open access, CC BY-NC 4.0, 2.9 GB GeoTIFF, 30″, mcd/m²). It is used only to fit the kernel constants and is never bundled.
Phase 1: Build tool tools/lp/ (Python, run here with the user's token)
Setup:
requirements.txt: numpy, scipy, h5py, rasterio, requests, fsspec/aiohttp.
venv at tools/lp/.venv; the work dir defaults to %LOCALAPPDATA%\lp_build (outside the repo).
.gitignore gets tools/lp/.venv/.
Token: read from env EARTHDATA_TOKEN or file %USERPROFILE%\.earthdata_token. It is never printed, logged or written into the repo, and is sent as an Authorization: Bearer header (the LAADS-documented method).
bm_fetch.py:
lists the tiles of allData/5200/VJ146A4/2025/001 (10°×10°, 2400² at 15″) through the LAADS .json listing;
reads only the needed HDF5 datasets by HTTP range (h5py + fsspec), falling back to download-then-delete;
on the first file it prints the dataset names and attributes to confirm …/Data Fields/AllAngle_Composite_Snow_Free with its scale, fill and _Quality/_Num;
masks fill and poor-quality pixels and averages 2×2 → 30″;
stores a compressed .npz per tile;
is resumable (skips finished tiles) and runs in the background with progress output.
calibrate.py:
inputs: the World Atlas GeoTIFF (windowed reads); VNP46A4/2014 (WA used VIIRS 2014) for about 10 regional tiles covering Western Europe lowlands, US East/Midwest, US West desert, SE Australia, Kanto, the Indo-Gangetic plain, the Pampas, South Africa, and one Alpine/Andean tile for elevation; Copernicus DEM GLO-90 (AWS open data COGs, no login) aggregated to 30″.
kernel: K(d) = C·(d²+d0²)^(−α/2)·e^(−d/D) for d ≤ 250 km, d0 = 0.5 km, with an observer elevation factor e^(−h/H).
fit: grid search over (α, D) with FFT convolutions on local km grids; C in closed form in log space; H by regression on elevation.
output: kernel.json with C, α, D, d0, H, rMax and RMS (mag) against WA, plus a fit report.
build_lpr.py:
writes assets/lp/radiance_2025.lpr (format below) with a noise threshold of about 0.5 nW/cm²/sr (tunable; the tool reports the size);
writes test/fixtures/lp_golden.json: about 40 worldwide points (city centres, suburbs, dark sites) with the expected mcd/m² from a full-resolution FFT convolution;
self-check: a Python copy of the Dart multi-level sum must match the FFT result to < 0.05 mag.
README.md: steps, attribution, how to rebuild for future years.
LPR1 format: magic LPR1, then a uint32 length and a JSON header:

year, product, threshold, latN/latS (75/−65);
levels: 30″ in 1° blocks, 4′ in 8° blocks, 16′ in 32° blocks;
quantisation: level 0 uses log-uint8 radiance; coarse levels use log-uint16 of the radiance×area sum;
kernel and calibration;
per-level block index (offset, length; 0 = empty), followed by zlib blocks.
Phase 2: On-device data and skyglow model (pure Dart, host-testable)
data/light_pollution/:

lpr_atlas.dart: header parse, block index, lazy zlib decode (dart:io ZLibCodec), small LRU, radiance(level, lat, lon) and cell iteration.
lpr_codec.dart: quantisation LUTs and the block decode. Tests write a tiny synthetic LPR to exercise it.
radiance_provider.dart: LightPollutionProvider named "NASA Black Marble VIIRS 2025 · skyglow model".
skyglow_worker.dart: a persistent isolate that receives the asset bytes once (TransferableTypedData) and answers raster requests.
logic/skyglow/:

skyglow_kernel.dart: evaluates the kernel and elevation factor; its constants come from the asset header.
skyglow_model.dart (my distribution algorithm): artificial zenith brightness = Σ L·A·K(d), summed over three levels:
30″ cells within 10 km;
4′ cells from 10 to 60 km;
16′ cells from 60 to 250 km;
the levels partition by parent-cell centre, so nothing is counted twice; about 1,000 kernel evaluations per point.
It returns the total mcd/m² plus a breakdown by distance ring (<2, 2–10, 10–50, 50–250 km) and by 36 azimuth sectors.
light_domes.dart: horizon glow per sector, using the per-source zenith term × a horizon-enhancement factor that grows with distance. It reports relative dome strength and the top domes (sector peak, distance-weighted centroid).
Naming domes:
from NearbyPlace (online) when available;
else a new nearestBuiltInCity() exposed from walker_city_provider.dart;
else "lights at 45 km".
LightPollutionService:

order: radiance atlas → old atlas → Walker. No logic is deleted.
adds skyglowAt(lat, lon, hM), which returns a SkyglowResult (new model in models/).
point queries stay synchronous on the main isolate and are cached until the observer moves more than 50 m.
Phase 3: Model improvements (logic/sky_brightness_model.dart, plus new logic/natural_sky.dart)
Clouds:
Today overcast multiplies artificial light by 3.5 everywhere.
New: art = near·(1+3c) + far·(1−0.7c), with near = sources within 10 km. Clouds brighten local light but block distant domes (Kyba 2011, Jechow 2017), so remote sites get darker under cloud, not brighter.
The old signature is kept as the default path.
Observer elevation: the fitted e^(−h/H) uses the GPS altM (score card). The map assumes low ground, and the notes say so.
Natural sky:
Tonight (only): airglow scaled by solar activity, from an embedded monthly table of smoothed F10.7 (data/solar_cycle_f107.dart, built from SWPC predicted-solar-cycle.json and the observed indices). Solar maximum is about 0.3 mag brighter.
Plus a Milky Way term at the zenith from galactic latitude.
The static Bortle keeps 22.0, so it stays comparable to the atlases.
Score card:
rename "BORTLE (location)" → "BORTLE (clear, no moon)";
add an SQM-equivalent reading;
show the source line with year and model accuracy ("±0.xx mag vs World Atlas");
add a caveat: VIIRS misses much of the blue light from white LEDs, so the real sky can be brighter.
Phase 4: Map
The light-pollution layer becomes an image raster, 128×128, computed in skyglow_worker and drawn with drawImageRect. It replaces the 44×44 colour rectangles; the cloud cells stay as they are.
Colours use a continuous mag/arcsec² scale, similar to lightpollutionmap.
New layer chip "Light sources (VIIRS 2025)" shows the raw radiance.
Rim ticks on the map disc show light-dome strength by direction.
Changes go in sky_places_layers_logic._rebuildLayers, sky_map_painter(_base_layers), sky_map_controls and the legend.
Phase 5: New card "LIGHT DOMES & SOURCES"
Files: presentation/widgets/sky_domes_card.dart and painters/light_dome_painter.dart.

A polar plot of horizon glow by azimuth, with N/E/S/W and the Sun's and Moon's azimuths.
The top 3 domes, e.g. "Melbourne · 38 km · SW 226° · 41 %".
A distance-ring bar of where your skyglow comes from (immediate surroundings / town / region / far).
Tips:
the darkest direction for observing or photography;
"local lights dominate: shielding or moving 2 km helps", when the <2 km share is large.
Phase 6: New card "TONIGHT" (planner and Milky Way)
SkyContext callbacks (optional; the dashboard provides them in sky_context_logic.dart):
bodiesAt(DateTime) → sun alt, moon alt/az, phase angle and illumination, computed with the existing _calcTopocentricPosition and _physics.getLunarData;
cloudAt(DateTime) → the air group's hourly cloud_cover (WxHourlyData.point).
logic/night_planner.dart:
10-min samples from now until after the next sunrise; zenith V and score for each through SkyBrightnessModel;
outputs: the astronomical-night window, moon-up periods, best dark window (the longest stretch near the night's darkest value), and cloud notes;
recomputed every 10 min.
logic/milky_way.dart:
galactic centre RA 266.405°, Dec −28.936°, positioned with SolarTime.gmstDeg from the sun_clock barrel;
"core visible" means altitude ≥ 10°, sun ≤ −18° and predicted V ≥ 20.3 ("good" ≥ 21.0);
outputs: tonight's windows with peak altitude and direction;
if there is no window, a season scan over the next 365 nights finds the next visible date.
Files: models night_plan.dart and milky_way_outlook.dart; widget sky_night_card.dart with a timeline using core/ui/hourly_strip_painter.dart (bars coloured by Bortle).
Phase 7: Notes, attribution, cleanup
Rewrite _buildNotes: method, data credit ("NASA Black Marble VJ146A4 2025, CC0"), calibration credit (Falchi et al. 2016), limitations.
Add the assets/lp/ entry in pubspec.yaml.
All files ≤ 250 lines, organised by feature (separate model, logic and widget files), using part + extension like the existing screen.
Nothing is committed.
Verification
Tool:
the calibration RMS against WA is reported (target ≤ 0.35 mag);
the multi-level sum matches FFT to < 0.05 mag;
asset size is reported.
Dart tests in test/features/sky_brightness/:
kernel and elevation;
LPR codec round trip on a synthetic file;
golden: the real asset against lp_golden.json within 0.08 mag;
cloud near/far monotonicity (remote sites darken under cloud, cities brighten);
natural sky against F10.7;
domes: a synthetic source gives the right bearing;
Milky Way: the galactic centre is near the zenith at Melbourne in a June midnight, and below the horizon in December evenings;
planner best window with a set moon.
Commands: flutter analyze (no new issues beyond 107), flutter test test/core test/features, flutter build apk --debug, and report the APK size change.
Sanity checks against lightpollutionmap.info, which the user can compare: Melbourne CBD ≈ 17–17.5 mag/arcsec², outer suburbs ≈ 19–20, Grampians/Wilsons Prom ≈ 21.5+.
On a device: map raster and domes card render smoothly while walking; the tonight card fills in; works offline.
What the user needs to do first
Create a free Earthdata login, generate a LAADS DAAC token, and either set the user env var EARTHDATA_TOKEN (then restart VS Code) or save it to C:\Users\Lenovo\.earthdata_token.

The downloads (5–20 GB of transfer, a few hours) run in the background, while I build Phases 2–7 against a small synthetic test file.
--

Cut API use: green flash re-request rule, sky-brightness cloud grid every 30 min
Context
The call estimate showed two heavy users of Open-Meteo:

Green flash (SeaAirService.fetch, 5 calls each time) re-requests about every 60 min on every tab, even when the sunset is many hours away. That is about half of a normal hour's calls.
Sky-brightness cloud grid (81 locations = 81 calls) refreshes every 10 min, which comes to about 490 calls an hour while that screen is open.
What the user asked for:

Green flash: re-request on the current rules (about hourly, plus a new event, a 10 km move or a 5° azimuth change) only while the Solar tab is open or the event is within 4 h. Otherwise re-request at most once per 3 h.
Cloud grid: refresh every 30 min. The grid stays 9×9.
1. Green flash
New pure policy: lib/features/green_flash/logic/sea_air_refresh_policy.dart, exported from the green_flash.dart barrel.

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
These are the same thresholds as the current stale expression in _updateGreenFlash. The distance check uses Geodesy.sphericalM.

lib/features/green_flash/logic/green_flash_logic.dart (_updateGreenFlash, lines 157–178):

Replace the stale expression with refetch || SeaAirRefreshPolicy.isDue(old, now: DateTime.now(), eventUtc: evUtc, lat: ev.lat, lon: ev.lon, azDeg: ev.az, eager: SeaAirRefreshPolicy.eager(solarTabOpen: _appActive && _currentPage == _pgSun, eventUtc: evUtc, now: DateTime.now())).
When no request is made: sea = matches(old, …) ? old : null. This way old data for another event or place is never rated as if it were current. That situation can only happen off the Solar tab, where the card isn't visible.
_gfSea keeps the old copy, so the offline fallback still works.
New _gfOnSolarShown():
if SeaAirRefreshPolicy.isDue(_gfSea, … eventUtc from _gfEventJd, observer lat/lon, eager: true), call _updateGreenFlash(force: true);
nothing happens when _gfEventJd or the location is still null.
This makes the card fetch as soon as the tab opens; otherwise the 30-min key throttle could hold it back.
The file stays ≤ 250 lines (now 237; the net change is about +10). If it goes over, move _gfOnSolarShown into a small part file green_flash/logic/green_flash_fetch_logic.dart.
lib/features/weather/presentation/weather_page.dart (_onPageShown): add if (page == _pgSun) _gfOnSolarShown();.

The manual refresh button (refetch: true) still fetches immediately.

2. Sky-brightness cloud grid every 30 min
lib/features/sky_brightness/data/cloud_service.dart:

static const Duration refreshAge = Duration(minutes: 30) and static const Duration retryGap = Duration(minutes: 10).
New public Future<CloudSnapshot?> saved(double lat, double lon) => _readCache(lat, lon);.
lib/features/sky_brightness/logic/sky_screen_lifecycle_logic.dart:

Remove the 10-min _cloudTimer.
_onTick (every second) calls a new _maybeRefreshCloudForAge(). It refreshes when there is no grid or the grid is ≥ 30 min old, with at least 10 min between tries, so a failed or offline fetch waits 10 min as it does today.
_init: instead of always fetching, it first loads the saved grid (saved(), set while _loadingCloud is true so the tick doesn't race it). It fetches only if that grid is missing or ≥ 30 min old, so reopening the screen doesn't cost 81 calls each time. The 100 km move rule (_maybeRefreshCloudForMove) is unchanged.
Update the comment ("10 min cloud refresh" → 30 min).
lib/features/sky_brightness/presentation/state/sky_brightness_state.dart:

Remove the _cloudTimer field and its cancel.
Add DateTime? _lastCloudAgeTry.
On resume, use CloudService.refreshAge, or simply rely on the _onTick() call that already runs there.
Expected effect (walking, app open)
Off the Solar tab, event more than 4 h away: green flash goes from 5 calls/h to about 1.7 calls/h. A typical hour drops from ≈ 8 to ≈ 4.7 calls.
On the Solar tab or near the event: unchanged.
Sky-brightness screen: from about 490 to about 160 calls/h, and reopening it within 30 min costs nothing.
Verification
New test test/features/green_flash/sea_air_refresh_policy_test.dart:
null → due;
eager: 61 min → due, 59 min → not due, mismatched event or a 12 km move → due;
lazy: 2 h old → not due, even when mismatched; 3 h 1 min old → due;
eager(): event in 3 h 59 min → true, in 4 h 1 min → false, or true when solarTabOpen.
Commands: flutter analyze (no issues beyond the 107 baseline), flutter test test/core test/features, flutter build apk --debug.
On a device (logcat):
off the Solar tab with sunset more than 4 h away, there are no SeaAir requests for 3 h;
opening the Solar tab fetches at once if the data is over 60 min old;
the sky-brightness screen shows one grid fetch on open, none on reopening within 30 min, then one every 30 min.
Constraints: nothing is committed; files stay ≤ 250 lines.
---
Physics & geophysics additions (A all, B minus solar panels, C aurora)
Context
The user picked these from my suggestion list and asked for extra detail inside each option where it is useful:

A, all: magnetic declination (WMM), air mass and extinction, solid-earth tide, local gravity, shadow and sundial tools.
B, all except solar panel output: refraction and ducting from real weather, astronomical observing score, sunset colour forecast, rainbow and halo predictor, heat stress (WBGT).
C, only: aurora and geomagnetic activity.
Placement (user's choice): a new 5th tab, GEOPHYSICS, after Solar System, holding magnetic field, gravity, earth tide and aurora/space weather. The rest go on existing tabs:
Solar tab: sun clock/shadow, air mass, refraction and ducting, sunset colour, rainbow/halo.
Weather tab: heat stress.
Solar System tab: observing score, plus planet magnitudes in the planet panel.
Lunar tab: moon air mass and magnitude as seen.
What exploration found

Already done, reuse and do not duplicate:
Refraction already uses real T/P/humidity/lapse: _applyAirForecast → _physics.setAtmosphere.
The green-flash feature already covers sea-surface mirage and ducting.
So "refraction from real weather" here means showing its effect: how far real refraction moves sunrise and sunset compared with the standard atmosphere, plus a refractivity / ducting profile from pressure-level data.
Missing everywhere: equation of time, airmass, planet magnitudes, gravity, tides, magnetic field, aurora, WBGT. The wet-bulb danger rows already exist in AirMoistureCard.
Ephemeris (lib/core/ephemeris): synchronous after init, cheap, Android-only.
HorizontalPosition has decDeg, hourAngleDeg, geoDistanceKm, trueAltDeg and azimuthDeg.
So all new physics must be pure Dart taking positions as parameters, which keeps it host-testable.
Weather plumbing:
weather_polling_logic.dart is at 246 lines and atmosphere_logic.dart at 249. A new group must not grow them, hence the refactor below.
Air (10 variables) already has T2m, surface pressure, RH, T80m, cloud total/low/high and visibility.
Live probes (2026-12-10):
The Forecast API returns cloud_cover_mid, wind_speed_10m, wind_speed_250hPa, shortwave_radiation, temperature_/relative_humidity_925hPa/850hPa.

The Air Quality API returns aerosol_optical_depth, dust.

Multi-coordinate requests (latitude=a,b,c) return a JSON list.

SWPC feeds that work (the old products/solar-wind/* paths now 404):

Feed	What it gives
products/noaa-planetary-k-index-forecast.json	list of {time_tag,kp,observed,noaa_scale}; observed plus 3-day predicted
json/planetary_k_index_1m.json	{time_tag,kp_index,estimated_kp,kp}
products/noaa-scales.json	R/S/G scales now plus probabilities for the next days
products/summary/solar-wind-speed.json	[{proton_speed}]
products/summary/solar-wind-mag-field.json	[{bt,bz_gsm}]
json/geospace/geospace_dst_1_hour.json	6 KB, Dst
json/ovation_aurora_latest.json	918 KB, coordinates:[[lon0..359, lat−90..90, prob]]
WMM2025 coefficients and test values: official NOAA zip https://www.ncei.noaa.gov/sites/default/files/2024-12/WMM2025COF.zip (public domain). The coefficients will be embedded as a Dart const table.

0. Shared plumbing
New tab:
dashboard_constants.dart: add _pgGeo = 4 and 'GEOPHYSICS' to _pageTitles.
dashboard_scaffold._buildPage: add a case _pgGeo → _buildGeophysicsPage(). The dots and PageView already loop over _pageTitles.
New WxGroup.sky (Forecast API, 10 variables = 1 call alone): cloud_cover_mid, wind_speed_10m, wind_speed_250hPa, shortwave_radiation, temperature_925hPa, relative_humidity_925hPa, temperature_850hPa, relative_humidity_850hPa, showers, precipitation_probability.
Required: cloud_cover_mid.
Level heights come from the hypsometric equation using surface pressure and T from the air group, so no geopotential variables are needed.
Wanted whenever the app is in front and not in flight mode, because it feeds 4 tabs.
Due when 3 h old or 10 km moved (skyAutoAge, skyMoveKm): convective/upper-air fields are smooth, and hourly data is PCHIP-interpolated between requests.
When due together with air, the coordinator merges them: 20 variables = 2 calls.
Cache wx_sky_cache[_tag].json. Also update the of/required/_cacheFile/endpoint switches, the sites _PlaceWx typedef, park/restore and _parkLateAnswer.
UV group (Air Quality API): add aerosol_optical_depth, dust. That makes 4 variables, still 1 call; required stays the same. This feeds extinction, sunset colour and the observing transparency.
Refactor to keep the polling files ≤ 250 lines.
New dashboard part weather/logic/wx_extra_groups_logic.dart (extension _WxExtraGroups) holding:
_addExtraGroupsIfDue(groups, now, at, {manual, rainPage}) (storm + sky)
_extraNextDue(now)
_extraFails
_applyExtraAnswers(groups, r, loc)
storm_source_logic.dart keeps its storm functions; the new part calls them.
weather_polling_logic.dart / atmosphere_logic.dart replace their storm-specific lines with these calls, a net change of ≤ 0 lines.
New sky_source_logic.dart mirrors storm: _skyWanted, _applySkyAnswer, keeping the nearby copy or falling back to the cache.
weather_runtime.dart: add sky, skyFromCache, skyFails.
Shared card styling: new public lib/core/ui/info_line.dart with InfoLine(label, value, {sub}) (the one-line FittedBox style from the planet panel) and CardShell(title, {trailing, child}) (dark 0xFF1E293B card, white10 border, letter-spaced header).
Shared painter helper: new lib/core/ui/hourly_strip_painter.dart, a generic 24 h bar strip (values 0–1, colour callback, threshold ticks, paintTimeAxis). It generalises LightningStripPainter; that file stays, and is changed to delegate only if that is trivial.
A. Offline physics (pure Dart, no network)
A1. Magnetic field: lib/features/geomagnetic/
data/wmm2025_coefficients.dart: const g/h/ġ/ḣ, n,m ≤ 12, epoch 2025.0, from the official COF.
logic/wmm_model.dart: NOAA WMM technical-report algorithm. Geodetic → geocentric spherical coordinates, Schmidt semi-normalised associated Legendre functions, time-adjusted coefficients. Returns X, Y, Z, H, F, D (declination), I (inclination) and their annual change (ΔD/yr, ΔI/yr, ΔF/yr).
logic/geomagnetic_coords.dart:
centred-dipole pole from g10, g11, h11;
geomagnetic latitude and longitude of the observer;
bearing and distance to the geomagnetic pole;
magnetic local time (approximate, from the subsolar point).
models/magnetic_field.dart.
presentation/widgets/magnetic_field_card.dart:
D as "11.6° E: magnetic north is 11.6° east of true north", with rules for converting compass ↔ true bearings;
sun and moon azimuth as compass bearings (az − D);
I, H, F (nT), X/Y/Z;
annual drift;
geomagnetic latitude;
a "compass unreliable" warning when H < 6000 nT (WMM caution zone; blackout below 2000);
a validity note, 2025.0–2030.0.
A2. Local gravity and Earth figure: lib/features/gravity/
logic/normal_gravity.dart:
Somigliana normal gravity on the WGS84 ellipsoid;
second-order free-air height correction (NIMA TR8350.2) using ellipsoid height;
centrifugal acceleration ω²R cosφ;
geocentric radius and geocentric latitude;
rotation speed ω·R·cosφ;
Coriolis parameter 2Ω sinφ;
1 m pendulum period.
gravity_card.dart:
g (m/s², 6 dp);
the difference from standard 9.80665 in mGal and %;
the latitude part versus the height part;
"a 70.000 kg mass on a 45°-calibrated scale reads …";
the tidal Δg range today (from A3);
geoid undulation N and orthometric height (from the existing _geoidUndulation);
distance to the Earth's centre, ground speed from rotation, Coriolis f.
A3. Solid-earth tide: lib/features/earth_tide/
logic/solid_tide_model.dart: IERS 2010 step-1, degree 2 and 3, in-phase, applied separately to the Moon and the Sun.
Radial displacement uses h₂ = 0.6078, l₂ = 0.0847, h₃ = 0.292, l₃ = 0.015; north/east displacement too.
Gravity change Δg uses the gravimetric factor δ = 1.16 (µGal).
Inputs per body: geocentric Dec, hour angle and distance (HorizontalPosition has all three).
logic/tide_series.dart:
48 h at 10 min steps from a position callback (eph, or the existing Meeus fallback);
next high and low, today's range;
Moon versus Sun share;
spring/neap indicator from Sun–Moon elongation.
earth_tide_card.dart + painters/tide_curve_painter.dart:
"Ground is +18.4 cm (up) now, rising";
N/E mm;
Δg µGal;
a 48 h curve with now, highs and lows;
Moon/Sun contributions;
a note that ocean tides are not modelled.
Refresh: recomputed every 10 min while the Geophysics tab is visible.
A4. Air mass and extinction: lib/features/extinction/
logic/air_mass.dart: Kasten–Young 1989 on apparent altitude, pressure-scaled to station pressure; null below −1°.
logic/extinction_model.dart: V-band k from three parts:
Rayleigh: 0.1451 · p/1013.25;
ozone: 0.016;
aerosol: 1.086 · AOD₅₅₀ from CAMS, else the Light Quality slider's _aod550.
Also: Δm = kX, transmitted %, the per-component split, and blue (450 nm) versus red (650 nm) transmission giving the reddening (colour change).
logic/planet_magnitude.dart: Mallama & Hilton 2018 V magnitudes. Phase angle comes from r, Δ and elongation; Saturn uses the ring tilt from the geocentric ecliptic position (Meeus ch. 45 pole). Also the illuminated fraction.
UI:
Solar tab: air_mass_card.dart with the Sun's X, dimming, transmitted %, component bars and reddening.
Lunar tab: LUNAR METRICS gains "Air mass" and "Mag seen (V)", i.e. the existing MoonOrientation.apparentMagnitude + kX.
Planet panel: a new _pair row: MAG "−2.1 → −1.6 seen" and PHASE "93 % lit, α 21°".
Solar System gets AOD/pressure through new optional SolarSystemPage params.
A5. Sun clock, shadows, analemma: lib/features/sun_clock/
logic/solar_time.dart:
Meeus low-precision Sun (≈0.01°): equation of time, apparent and mean solar time, clock − solar time;
equinoxes and solstices (Meeus ch. 27, with periodic terms; accurate to about a minute);
day length and its change from yesterday;
analemma points (sun alt/az at the same clock time daily for one year).
logic/shadow.dart: shadow length and direction for an object height, and the length ratio. It also gives the times today when your shadow is shorter than your height, the "shadow rule" for high UV that links to the UV card.
sun_clock_card.dart:
EoT "+11 m 32 s (sundial fast)";
solar noon (existing _lastJdNoon) and solar time now;
next equinox or solstice with countdown;
day length ±;
shadow now for a selectable height (1 m / 1.7 m / 10 m);
shadow direction and compass bearing (with D from A1);
shortest shadow today;
the "shadow shorter than you" window.
painters/analemma_painter.dart: a year analemma at the current clock hour with today marked, plus a small EoT-over-the-year curve.
B. Weather-driven physics (sky group + air + uv aerosols)
B1. Refraction and ducting: lib/features/refraction/ (Solar tab)
logic/refractivity.dart:
N = 77.6 P/T + 3.73e5 e/T² (ITU-R P.453) at three heights: surface (air T2m/RH/P), 925 and 850 hPa (sky). Level heights come from the hypsometric equation.
dN/dh per layer, classed as: sub-refractive (> 0), normal (0 to −79), super-refractive (−79 to −157) or ducting (≤ −157 N/km).
k-factor, radio horizon and optical horizon for the eye height (green-flash eye choices).
The near-surface 2 m → 80 m lapse class (existing WxSnapshot.lapseKPerM): super-adiabatic → inferior mirage; inversion → looming / superior mirage.
logic/refraction_shift.dart:
refraction at the horizon with real T/P versus the standard 34.5′ (via the existing calculateRefraction when available, else Bennett with a T/P factor);
the sunrise/sunset time shift, Δt = Δr / (dh/dt) with dh/dt = 15°/h · cosφ cosδ sinH.
refraction_card.dart:
real refraction now;
sunrise/sunset shift ("today's sunset is 38 s later than the almanac");
the dN/dh profile table and class;
next 24 h ducting hours on the hourly strip;
mirage tendency;
a pointer to the green-flash card for the sea-surface ray trace.
B2. Astronomical observing score: lib/features/observing/ (Solar System tab, top)
logic/observing_model.dart: hourly factors, each 0–1.
Cloud: 1 − weighted max(low, mid, high·0.6).
Transparency: AOD, plus RH at 850 hPa.
Seeing (estimated arcsec and a 1–5 class): from the 250 hPa jet speed (main term), 10 m wind, and the 925→850 lapse.
Darkness: sun < −18 gives 1, scaled through twilight; minus moon altitude × illumination.
Dew risk: T − Td, with Td from Magnus using T and RH from air.
logic/observing_assessor.dart: tonight from dusk to dawn (sun/moon hourly from eph, ≈30 native calls). Gives the best 2-hour window, hours ≥ 60, and the limiting factor.
observing_card.dart:
score now / tonight's best;
an hourly strip;
factor lines: cloud, transparency, seeing "≈1.8″ (jet 140 km/h)", darkness, dew;
a caveat that seeing is a proxy estimate.
Computing it: a dashboard part observing_logic.dart computes it when sky/air/uv change or every 10 min, and passes it into SolarSystemPage(observing: …).
B3. Sunset / sunrise colour: lib/features/sunset_colour/ (Solar tab)
data/sunset_sky_service.dart:
one multi-coordinate Forecast request: cloud_cover_low,mid,high at 50, 150 and 300 km along the next event's azimuth (≈3 calls);
points from Geodesy.direct;
only while the Solar tab is visible and the next sunrise/sunset is within 12 h;
refreshed when 3 h old, after a 10 km move, or when the event changes;
held in memory.
logic/sunset_colour_model.dart: a heuristic 0–100 score.
Canvas: high/mid cloud overhead, best at 30–70 %.
Horizon gap: clear low/mid cloud toward the sun (the light path).
Low-cloud block at the observer.
Aerosol: moderate AOD 0.05–0.3 is best; heavy haze mutes colours; dust tints them.
Humidity penalty.
Output: label (Vivid / Good / Some colour / Muted / Grey) and a reason text.
The peak-colour window runs from the event to civil twilight (existing twilight ranges).
sunset_colour_card.dart: next event, score, factor lines, a mini cross-section (observer → 300 km) of cloud layers, and the best-viewing times.
B4. Rainbow and halo: lib/features/sky_optics/ (Solar tab)
logic/optics_geometry.dart:
Rainbows: primary 42° and secondary 51° around the antisolar point; top of the bow = 42 − sun altitude; visible windows today (sun altitude < 42° / < 51°); direction.
Halos:
22° and 46° halos;
sun dogs at 22° plus the altitude-dependent offset, visible when sun altitude < 60°;
circumzenithal arc (sun 5–32°);
circumhorizontal arc (sun > 58°);
upper tangent arc.
Moonbow and moon halo use the same geometry with the moon (illumination > 50 %).
logic/optics_outlook.dart: next 24 h likelihood.
Rainbow = geometry × shower/precipitation probability × sun visible (shortwave versus a clear-sky estimate, low cloud).
Halo = cirrus (high 20–90 %) × low/mid not blocking.
rainbow_halo_card.dart + painters/sky_optics_painter.dart: a small sky dome showing the sun, the antisolar point and the arcs; lines for "Rainbow: possible 16:40–19:10 toward ESE, top 18°"; halo/sun-dog/CZA lines; best times.
B5. Heat stress: lib/features/heat_stress/ (Weather tab, after the air-moisture card)
logic/wbgt_model.dart: outdoor WBGT = 0.7 Tnw + 0.2 Tg + 0.1 Ta.
Inputs: T and RH (air), 10 m wind scaled to 2 m, shortwave radiation (sky), sun zenith.
Tg: Dimiceli et al. 2011 explicit globe temperature, with the direct/diffuse split estimated from shortwave versus clear-sky.
Tnw: Stull wet-bulb plus the Hunter–Minyard radiation/wind adjustment.
Both sun and shade values (S = 0).
logic/thermal_indices.dart: NWS heat index (Rothfusz + adjustments), humidex, and wind chill (Environment Canada, when T ≤ 10 °C and wind > 4.8 km/h).
heat_stress_card.dart:
WBGT sun and shade with the flag category (< 27.8 green, 27.8–29.4 yellow, 29.4–31.1 red, 31.1–32.2 very high, > 32.2 black) and activity guidance;
a 24 h strip and the peak time;
heat index, humidex, wind chill;
a note that this is a model estimate.
C. Aurora and space weather: lib/features/aurora/ (Geophysics tab)
data/swpc_service.dart:
The small feeds (Kp forecast, 1-min Kp, scales, wind speed, mag field, Dst), fetched in parallel. Headers use kHttpUserAgent, timeout 10 s.
OVATION is fetched separately and parsed in Isolate.run (data/ovation_parser.dart). It keeps only the observer's cell and the cells within about 1200 km on the poleward side.
Disk cache space_weather_cache.json, written via a tmp file then renamed, so the app shows the last data with its age when offline.
When:
only while the Geophysics tab is visible, the app is in front and flight mode is off;
small feeds every 15 min (they update each minute);
OVATION every 30 min;
manual refresh with a 5 min cooldown;
backoff like the weather requests.
Dashboard part aurora_polling_logic.dart.
logic/aurora_assessor.dart:
Overhead probability: the OVATION cell.
On the horizon: the max over cells visible from here. Aurora at about 110–300 km height is visible up to roughly 1000 km away, taking each cell's elevation angle above the horizon.
The Kp needed for here, from the geomagnetic latitude (A1) using the oval-edge relation.
The direction to look: the bearing to the geomagnetic pole (south in the southern hemisphere).
"Can you see it now" = aurora × darkness (sun < −12°) × clear sky (air cloud cover) × moon penalty.
Best hours tonight, from the Kp forecast.
aurora_card.dart: chance overhead and on the horizon, direction, Kp now (1-min estimate), Kp needed here, and the visibility factors.
space_weather_card.dart + painters/kp_forecast_painter.dart:
G/S/R scales now and the next 3 days' probabilities;
a Kp 3-day bar chart with a "your threshold" line;
solar wind speed, Bt, Bz (south = favourable), Dst;
impacts in plain words: GPS accuracy degradation at G3+, which matters for this app's position, and HF radio blackout from R.
Geophysics tab
Dashboard part lib/features/geophysics/presentation/geophysics_page.dart, _buildGeophysicsPage().

Cards in order: aurora, space weather, magnetic field, earth tide, gravity.
logic/geophysics_logic.dart (part):
recomputes magnetic and gravity values when the location moves more than 1 km or the site changes;
recomputes the tide every 10 min;
starts and stops aurora polling in _onPageShown.
Constraints
Files ≤ ~250 lines.
Models, logic, data and widgets are kept in separate files.
Each feature gets a barrel.
Dashboard hooks use part + extension.
No existing logic is removed.
Nothing is committed.
Order of work
Plumbing.
A1–A5.
B1–B5.
C.
After each step, run flutter analyze and the tests.

Verification
Unit tests (test/features/<feature>/…):

WMM: all official WMM2025_TestValues points, with D and I within 0.01° and F within 1 nT.
Gravity: equator 9.7803253359, pole 9.8321849378; the free-air gradient is about −0.3086 mGal/m.
Tide: with the Moon at the zenith at its mean distance, radial ≈ +0.6078 × 0.358 m ≈ +21.8 cm and about −11 cm at 90°. Δg is about −110 µGal at the sub-lunar point.
Solar time:
EoT on 2026-02-11 ≈ −14.2 min and on 2026-11-03 ≈ +16.4 min;
the 2026 March equinox and June solstice within 2 min of the published times;
the analemma closes after one year.
Air mass: X(90°) = 1, X(0°) ≈ 38.1; Δm = kX.
Planet magnitudes: Venus ≈ −4.4 near greatest elongation; Jupiter ≈ −2.9 at opposition; Saturn's rings brighten it.
Refractivity: a standard atmosphere gives ≈ −40 N/km (normal); a strong moist inversion → ducting.
Optics: rainbow top = 42 − sun altitude; the window ends at sun altitude 42°.
WBGT: shade ≤ sun; values rise with T, RH and radiation, fall with wind; spot check against published reference values to about ±1 °C.
Heat index: matches NWS table points.
Observing and sunset colour: monotonic in each factor.
Aurora:
an OVATION fixture parse;
the visible-cell maximum;
the hemisphere direction;
the Kp threshold.
Plumbing:
sky + air due together → 2 calls / 20 variables, sky alone → 10;
the uv group now has 4 variables;
forecast groups stay disjoint;
sky policy is 3 h / 10 km.
Commands: flutter analyze (no new issues beyond 107), flutter test test/core test/features, flutter build apk --debug.

On a device:

5 dots and a GEOPHYSICS tab.
Melbourne declination ≈ +11.7° E.
Earth tide curve swings about ±20–30 cm.
Aurora card fills (look south) and logcat shows SWPC requests only while that tab is open.
The Solar tab shows the new cards.
One merged air + sky request at start-up.
--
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
