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


## Automatic backups
Northstar keeps up to 7 daily JSON snapshots in the browser's local storage. A snapshot is created when the app opens and updated whenever portfolio data is saved (one snapshot per local calendar day). These snapshots are device/browser-local, not cloud backups; clearing site data or losing the device can remove them. Use Settings & Data → Share JSON backup to open Android's share sheet and choose Gmail or another email app, or Download JSON backup to save the file.


## Funding source tracking (v7)

Transactions now include a structured fund source (Cash, CPFIS-OA, SRS, or Others). Open holdings display the funding-source mix derived from their remaining FIFO buy lots. The Overview shows the current market value of open holdings attributed to each source; cash balances are excluded from this breakdown. Older transaction notes are automatically classified only when they contain one unambiguous source keyword; ambiguous or missing notes are grouped under Others. CSV import/export includes `fund_source`.


## Funding source import (v8)

When importing the brokerage transaction CSV, Northstar now reads the `Payment Mode` column as the funding source. Common values are normalised to Cash, CPFIS-OA or SRS; unrecognised non-empty payment-mode values are classified as Others. An explicitly supplied `fund_source` column takes precedence. If Payment Mode is blank, Northstar falls back to clear funding-source references in the notes. The import preview displays the resolved funding source before import.

## v10 funding-source import correction
- Corrected exact `CPFIS-OA` recognition (including punctuation/spacing variants).
- Maps both `SGD Auto-Sweep` and `USD Auto-Sweep` to `Cash`.
- Gives a populated `Payment Mode` column precedence over a generic `fund_source` column during CSV import, and stores the original payment mode for future reclassification.
- Existing transactions that were already imported in v9 did not retain their original Payment Mode text. To correct those records, export/keep a backup first, then re-import the original brokerage CSV (or manually change the transaction funding source in the Transactions page). Avoid importing duplicates; Northstar checks duplicate transactions during import.
