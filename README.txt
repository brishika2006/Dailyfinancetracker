# Daily Finance Tracker

A mobile-friendly, installable web app for personal use.

## Included
- Income and expense entries
- Categories: Petrol, Recharge, Room Rent, Charges, Groceries, Medicines, Dish / DTH, Miscellaneous
- Date and weekday automatically shown for each entry
- Today's activity, transaction history, monthly reports
- Automatic net savings calculation (income minus expenses)
- Edit/delete transactions, custom categories, monthly budget
- JSON backup export/import
- Data stored locally in this browser on this device; no account or cloud sync

## Use on your phone
For the best app-like experience, host this folder on a secure HTTPS static host (for example GitHub Pages or Netlify), open the HTTPS link in Chrome on your Android phone, then use Chrome menu -> Install app / Add to Home screen.

The app works offline after the first successful load because it includes a service worker. Browser storage is local to that browser profile. Export a backup regularly; clearing site data or uninstalling/resetting the browser can erase the records.

## Quick test on a computer
Open `index.html` in a browser. For service-worker/PWA testing, serve the folder from localhost or HTTPS (not file://).
