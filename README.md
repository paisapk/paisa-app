# Paisa

An offline money tracker for Android. No account, no internet access: your data stays on your phone.
App ID `io.github.paisapk.paisa`.

- `docs/index.html` is the whole app (HTML, CSS and JavaScript in one file).
- `android/` is the thin Android shell that serves it, with the native parts: file storage, backups,
  reminders, fingerprint unlock and shortcuts.
- Every push to `main` builds a signed APK and publishes it under Releases.

## Data

Data is kept in the app's private storage as JSON files written by the native side (`storeRead`,
`storeWrite`, `storeList`, `storeDelete` on the bridge). Each write goes to a temporary file that is
then renamed over the old one, so an interrupted write never leaves a broken file. In a browser it
falls back to localStorage under `paisa.*`.

The data format has a version (`v`, checked against `SCHEMA`). To change the format, raise `SCHEMA`
and add `MIGRATE[newVersion] = d => { … }`. Before a migration runs at launch a restore point is
kept, and data or backups written by a newer version are refused instead of being opened.

## Credits

- Icons: [Material Symbols](https://github.com/google/material-design-icons) by Google, Apache License 2.0.
- Typeface: [Instrument Sans](https://github.com/Instrument/instrument-sans), SIL Open Font License 1.1.
