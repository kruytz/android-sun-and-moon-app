sky_brightness.dart



/ ---------------------------------------------------------------------------
// Light pollution, live cloud cover, "true" sky darkness and a 2D observer map.
//
//  * Light pollution  - NO web API.  Uses a bundled atlas (assets/lp/atlas.bin, built
//                       with tools/build_lp_atlas.py from a VIIRS-derived raster) and,
//                       where the atlas has no data or is not installed, an estimate from
//                       a built-in city list using Walker's law.  The source is always shown.
//  * Cloud cover      - Open-Meteo (the same service main.dart already uses) for a 9x9 grid
//                       around the observer; every successful fetch is cached to disk and
//                       the cache is used when the device is offline.
//  * Sky darkness     - zenith brightness in mag/arcsec^2 (SQM scale), Bortle class, NELM and
//                       a 0-100 darkness score.  "Static" = natural + artificial only;
//                       "true now" adds twilight, moonlight (Krisciunas & Schaefer 1991)
//                       and the cloud effect.
//  * Map              - polar 2D map centred on the observer: light-pollution layer, cloud
//                       layer, nearby towns, and dotted azimuth lines to the sunrise, sunset,
//                       moonrise and moonset points on the horizon.
//  * Coastlines      - drawn as outlines on the map.  Zoomed in (<= 35 km) from OpenStreetMap
//                       (Overpass, free, cached); wider views from Natural Earth 1:10m (public
//                       domain), downloaded once (~5 MB) and kept on disk.  Optional: bundle
//                       the file as assets/coast/ne_10m_coastline.geojson to work offline from
//                       the first launch.
//  * Country borders - Natural Earth 1:10m land boundaries + maritime-border indicators
//                       (public domain, ~1 MB, downloaded once, cached).  Drawn under the
//                       coastline.  Optional offline assets:
//                       assets/coast/ne_10m_admin_0_boundary_lines_land.geojson
//                       assets/coast/ne_10m_admin_0_boundary_lines_maritime_indicator.geojson
//  * Place names      - the observer's town + country and the towns drawn on the map come
//                       from OpenStreetMap (Nominatim + Overpass public servers): free, no API
//                       key, no account.  Results are cached on disk, so each place is looked
//                       up once and the map keeps its names offline.  Nothing is hard-coded.
//
