# Recoil data for Naista's Recoil Trainer

`recoil-data.json` holds the recoil patterns the app downloads, so patterns can be
corrected after an Apex Legends balance patch without an app update. The app
checks it at start and every 6 hours and only uses it when `version` is higher
than the data built into the app.

The file is data only. Make it with `tools/export-recoil-data.js` in the app's
repository (raise `RECOIL_DATA_VERSION` in `recoil-data.js` first), then commit
it here on `main`.

This project is not endorsed by or affiliated with EA or its licensors.
