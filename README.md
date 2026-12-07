# android-sun-and-moon-app
this app is meant for android. there is no support for ios devices.
link to apk app install (all versions are arms64, v8a): https://drive.google.com/drive/folders/1ugfMK5OrZvX2FVgObIyZA65FLIzv0U8C



# 9 DEC 2026:
1.
# 8 DEC 2026:
1. reviewing integration of real-world, updated, light pollution data into the map
2. # reviewing integration of OSM (open street map) into map (reminder to get all types country borders)
3. # reviewing truncation of pre-2020 entries for DE442.bsp to reduce data bloat and storage needed
4. bug fixes for entire project before v2.3.0 release:
# 7 DEC 2026:
1. reviewing integration of OSM (open street map) into map (reminder to get all types country borders)
2. reviewing truncation of pre-2020 entries for DE442.bsp to reduce data bloat and storage needed
3. v2.2.0 is released before bug fixes [1700 hrs]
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
