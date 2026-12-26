# MoneyTrack — Liquid Glass Edition

A private, offline-first personal finance tracker for iPhone.

## What's new
- Liquid Glass-inspired translucent interface and touch animations
- Opening balance is ₹0
- Add income and expenses; available balance = all-time income − all-time expenses
- Cash-flow cards, interactive 7/30/90-day spending chart and category breakdown
- Recent activity; tap a transaction to edit or delete
- Local IndexedDB storage, JSON export/import, optional daily budget

## Update the existing GitHub Pages project
1. Extract this ZIP on your iPhone using Files.
2. Open your existing GitHub repository in Safari.
3. Choose Add file → Upload files.
4. Upload and replace `index.html`, `manifest.webmanifest`, `sw.js`, and `README.md`; keep your existing `icon-192.png` and `icon-512.png` unchanged.
5. Commit changes to `main`.
6. Open the published site in Safari. Refresh; if the old version remains, close the installed web app and reopen it after a minute.

## Data preservation
The app retains the existing IndexedDB database and existing expense records by upgrading the database from version 1 to version 2 and adding a separate income store. Existing expenses are not cleared. Opening balance is zero, so balance = all-time income minus all-time expenses.

## Privacy
Transactions are stored locally in browser IndexedDB. No bank connection, login, analytics, advertising or cloud sync. Export JSON backups regularly. Clearing Safari website data may erase records.
