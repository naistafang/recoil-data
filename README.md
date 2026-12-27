# Recoil data for Naista's Recoil Trainer

`recoil-data.json` holds the recoil patterns the app downloads, so patterns can be
corrected after an Apex Legends balance patch without an app update. The app
checks it once each time it starts, and only uses it when `version` is higher
than the data built into the app.

The file is data only. Make it with `tools/export-recoil-data.js` in the app's
repository (raise `RECOIL_DATA_VERSION` in `recoil-data.js` first), then commit
it here on `main`.

This project is not endorsed by or affiliated with EA or its licensors.

## Versions

`version` is `season.split.patch`, for example `31.1.0` = Season 31, Split 1. The
last number goes up for minor patches and tweaks within a split.

- `31.2.1`: Devotion, HAVOC, L-STAR, R-99, Flatline, Volt (2026-12-27).
- `31.2.0`: Nemesis, Prowler (2026-12-27).
- `31.1.1`: same patterns as 31.1.0, published to test the online update.
- `31.1.0`: Season 31 patterns, as built into app 0.2.0.
