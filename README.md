# Park Place

Single-file web app. Ranks parking spots by average walking distance to a
set of destinations, with worst-case distance shown so a low average can't
hide one brutal walk.

## Test it in a browser (do this first)

GPS capture requires a **secure context** — opening the file directly
(`file://`) won't prompt for location permission. Localhost counts as
secure, so serve it:

```
cd parking-finder
python -m http.server 8000
```

Then open `http://localhost:8000` in Chrome.

**To test on your actual phone before the APK exists:** phones can't see
your PC's localhost, and plain `http://` from another device is not a
secure context. Two options:

1. Chrome remote debugging port-forward: connect the phone via USB, open
   `chrome://inspect` on the PC, enable port forwarding for 8000 → phone
   Chrome can use `localhost:8000` as if local.
2. Any HTTPS tunnel or static host (GitHub Pages works — the app is one
   file, no build step).

Manual "lat, lng" entry works everywhere regardless, so you can test all
non-GPS features by pasting coordinates from dropped pins in Google Maps.

## Measured walks (real walking distance)

Instead of a routing API, the app measures walking distance by recording
you actually walking it: Spots → Walks → Record a walk. Pick the
parking↔destination pair, hit start, walk it in either direction, stop.
From then on, calculations use the measured distance for that pair
(marked "walked" in results) and haversine for everything else.

Noise handling: readings worse than ±30m accuracy are dropped, movement
under 5m is treated as GPS jitter, and when a pair has multiple
recordings the shortest is used — noise only ever inflates a fixed
path's length, so the shortest recording is the truest.

Browser limitation: GPS pauses when the screen locks or the tab
backgrounds, so keep the screen on while recording (a wake lock is
requested to help). The Capacitor APK removes this limitation via a
foreground location plugin — worth adding at wrap time.

## Data

Everything (spots, tags, loadouts, history) persists in `localStorage`
under the key `parkfinder:v1`. In the future APK, the same code
automatically uses Capacitor Preferences instead — the storage adapter
detects which environment it's in.

History entries are **denormalized snapshots**: they keep the names and
distances from the moment of calculation, so old results stay readable
even after spots are renamed, moved, or deleted.

## Wrapping as an APK (when the web app is verified)

On the Shadow PC, with Node.js and Android Studio installed:

```
npm init -y
npm install @capacitor/core @capacitor/cli @capacitor/android
npm install @capacitor/preferences @capacitor/geolocation
npx cap init "Park Place" com.zed.parkplace --web-dir=www
mkdir www
copy index.html www\
npx cap add android
npx cap sync
npx cap open android
```

Then two small Android-side additions:

1. **Location permissions** — in
   `android/app/src/main/AndroidManifest.xml`, inside `<manifest>`:
   ```xml
   <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
   <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
   ```
2. **Fonts** — the Google Fonts link needs internet. For a fully offline
   APK, download Barlow + Barlow Condensed (they're OFL-licensed),
   drop the .woff2 files next to index.html, and swap the `<link>` for
   `@font-face` rules. The system-font fallbacks already in the CSS mean
   the app still works fine if you skip this.

Build: Android Studio → Build → Build APK(s), or
`cd android && gradlew assembleDebug`. The debug APK sideloads directly
(enable "Install unknown apps" on the phone).

For "Play Store maybe later": keep the package id `com.zed.parkplace`
stable from day one, and when the time comes, generate a release keystore
(`Build → Generate Signed App Bundle`) and **back that keystore up** —
losing it means you can never update the listed app.

One JS change worth making at wrap time: the geolocation call currently
uses `navigator.geolocation` (which Capacitor bridges adequately), but
swapping to the `@capacitor/geolocation` plugin API gives better native
accuracy handling. It's a ~10 line change in `openSpotSheet`; flag it
when you get there and it can be patched.

## Deliberate scope decisions (from the spec)

- No auto-calculation on open — calculating is always an explicit action.
- Straight-line (haversine) distance only. Free routing APIs either
  forbid production use (OSRM demo) or require internet + API keys
  (OpenRouteService), which conflicts with an offline standalone APK.
- Time-of-day: every logged result is stamped and bucketed
  (morning/afternoon/evening); time-of-day tags via the tag system.
  Availability/fullness tracking is v2.
- Single-user, but the data model (flat entities + ID references +
  denormalized history) doesn't block multi-user later.
