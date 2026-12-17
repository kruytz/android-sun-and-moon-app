You can rebuild it yourself with the tools already in [tools/lp/](tools/lp/). Your `D:\lp_build` folder still has the Python environment and the fitted model constants (`kernel.json`), so a new year only needs a download and a rebuild.

**1. Wait for NASA's yearly data.**
- The app uses NASA Black Marble **VJ146A4** (NOAA-20 VIIRS, yearly, snow-free layer).
- Each year's composite appears some months into the next year. It's ready once this listing exists, with about 536 `.h5` files: `https://ladsweb.modaps.eosdis.nasa.gov/archive/allData/5200/VJ146A4/<year>/001/`
- If NASA moves it to a new collection number (the `5200`) or a new product name, change `BASE` in [bm_fetch.py](tools/lp/bm_fetch.py), or pass `--product`.

**2. Have your Earthdata token ready.** It's the same one as before, read from the `EARTHDATA_TOKEN` environment variable or `%USERPROFILE%\.earthdata_token`. If it has expired, make a new one at ladsweb.modaps.eosdis.nasa.gov (Login, then Generate Token). Never commit it.

**3. Download and build (from `tools\lp`, e.g. for 2026):**
```
D:\lp_build\.venv\Scripts\python bm_fetch.py --product VJ146A4 --year 2026
D:\lp_build\.venv\Scripts\python build_lpr.py --product VJ146A4 --year 2026
```
- **Download:** it picks up where it left off, so just rerun it if it stops. Expect about 350 MB in `D:\lp_build\VJ146A4_2026`.
- **Calibration:** you can skip `calibrate.py`. The model constants describe the atmosphere, not the lights, so they stay valid.
- **Build:** it writes `assets\lp\radiance_2026.lpr` and `test\fixtures\lp_golden.json`. It stops with an error if the app's fast calculation is more than 0.05 mag off the exact one.

**4. Point the app at the new file.** Make three edits; the README only mentions the first:
- [pubspec.yaml](pubspec.yaml): change the asset line from `radiance_2025.lpr` to `radiance_2026.lpr`.
- [radiance_provider.dart](lib/features/sky_brightness/data/light_pollution/radiance_provider.dart): change `defaultAsset`.
- [skyglow_worker_test.dart](test/features/sky_brightness/skyglow_worker_test.dart): change the `asset` constant.

Then delete the old `assets/lp/radiance_2025.lpr`, otherwise the APK carries both files (about 15 MB each). The source line in the app updates itself from the new file, e.g. "NASA Black Marble VIIRS 2026 · skyglow model".

Don't overwrite the old file name with `--asset` instead. The test fixture always records `radiance_<year>.lpr`, so the check against the exact sum would no longer find the file.

**5. Check it.** Run `flutter test test/features/sky_brightness`, which compares the app with the exact sum at 41 places worldwide. Then build the APK and look at the Light tab.

I can also update the README's step 4 to list all three edits. Or I can reduce it to one Dart line plus `pubspec.yaml` by keeping the file name in a single constant.
