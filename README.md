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
# 21 DEC 2025: ADDED MOONRISE, MOONSET
# 12 DEC 2025: ADDED SUNRISE/SUNSET FOR COLOUR WAVELENGTHS. ADDED OPTION TO SWITCH BETWEEN ALMANAC AND RAY-TRACING MODE
# 10 DEC 2025: ADDED SUNRISE, SUNSET
# 25 NOV 2025: ADDED PERMISSIONS TO CALL LAT, LON, ALT, local PSI, local TEMP
