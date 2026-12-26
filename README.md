# MoneyTrack

A private, offline-first daily expense tracker PWA.

## Files
- `index.html`: app UI and expense logic
- `manifest.webmanifest`: install metadata
- `sw.js`: offline app-shell cache
- `icon-192.png`, `icon-512.png`: app icons

## Deploy
Upload all five files to the root of a public GitHub repository and enable GitHub Pages from Settings → Pages → Deploy from a branch → `main` → `/ (root)`. Open the published HTTPS URL in Safari on iPhone, then Share → Add to Home Screen.

## Privacy
Expense transactions are stored in IndexedDB in the browser on the device. The daily budget is stored in localStorage. No analytics, login, advertising, or remote database is included. Export JSON backups from Settings.

Note: clearing Safari website data can erase local app data. Export backups periodically. Hosting serves the app files but does not receive expense records.
