# Northstar PWA

This package turns the existing Northstar portfolio tracker into an installable
Progressive Web App (PWA).

## Deploy / install

A PWA must be served from **HTTPS** (or localhost for testing). Opening
`index.html` directly as a `file://` URL is not sufficient for installation
or service-worker offline support.

1. Upload the contents of this folder to a static web host with HTTPS.
2. Open the deployed URL in your browser.
3. On Android/Chrome, use **Install app** or **Add to Home screen**.
4. On iPhone/iPad, open the URL in Safari, tap **Share**, then **Add to Home Screen**.

## Data and privacy

- Portfolio data remains in the browser's local storage; this package does not
  upload holdings or transactions to a server.
- Each browser/device has its own separate local data. Desktop and mobile do
  not automatically synchronise.
- Export a JSON backup from Northstar before moving devices or browsers.
- Restoring that JSON backup on another device is the supported transfer path.
- The service worker caches the app shell for offline opening. Live market quotes
  and other external data still require an internet connection.

## Files

- `index.html` — Northstar app
- `manifest.webmanifest` — install metadata
- `sw.js` — app-shell offline cache
- `icons/` — install icons

## App updates

- The service worker uses a versioned cache (`northstar-shell-v2`). Increment this cache name when publishing a release that changes the app shell.
- When a new service worker is available, Northstar displays an in-app update prompt. Tap **Update now** to activate the new version and reload the app; tap **Later** to defer it.
- Northstar checks for updates when opened, when it returns to the foreground, and periodically while it remains open. The browser may still delay checks when the app is closed or the device is offline.
- Updating the app shell does not intentionally clear portfolio data stored in local storage.
