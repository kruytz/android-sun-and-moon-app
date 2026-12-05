# android-sun-and-moon-app
this app is meant for android. there is no support for ios devices.
link to app install (.apk): https://drive.google.com/drive/folders/1ugfMK5OrZvX2FVgObIyZA65FLIzv0U8C
# 6 DEC 2026: 
1. reviewing a change from de440.eph to de442s.bsp (allowing for better support of cohesive solar system precision and accuracy + cutting down on storage load)
# 5 DEC 2026: 
1. upgraded dependencies to most recent compatible versions
2. changed zoom buttons to zoom sliders (1 to 500km)
3. version 1.2.0 apk is uploaded to drive (V010200.apk)
4. depreciate unused de440.eph (de440.bsp equivalent) in apk build

# 4 DEC 2026: ADDED LIGHT POLLUTION METRICS
1. added country borders (land, maritime, etc)
2. added supermoon, micromoon, moon phase, moon age, moon calendar
3. cities are changed from hardcoded to being netowkr-called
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
# 13 DEC 2025: ADDED SUNRISE/SUNSET FOR COLOUR WAVELENGTHS. ADDED OPTION TO SWITCH BETWEEN ALMANAC AND RAY-TRACING MODE
# 10 DEC 2025: ADDED SUNRISE, SUNSET
# 25 NOV 2025: ADDED PERMISSIONS TO CALL LAT, LON, ALT, local PSI, local TEMP
