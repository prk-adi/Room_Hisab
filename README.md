# RoomHisab

RoomHisab is a mobile-friendly expense and advance tracker for three roommates. It runs as a static web app and can be installed as a PWA.

## Features

- Record shared expenses and roommate advances, with date, payer, category, notes, and equal or custom splits.
- Track pool and out-of-pocket spending, and calculate settlement transfers.
- Mark transfers as paid; undo a payment to return it to the pending settlement list.
- Add reusable monthly bills, filter by month, and view spending charts and summaries.
- Export CSV, download or restore a JSON backup, copy a WhatsApp summary, and print a report.
- Store data in the browser and optionally sync it across devices through Firebase Realtime Database.
- Install the app on supported phones and use previously cached files offline.

## Run or publish

There is no build step. Serve `index.html`, `manifest.json`, and `sw.js` from the same directory over HTTPS. Service workers require HTTPS, except on `localhost`. Static hosts such as GitHub Pages or Netlify can serve the app.

On Android, use the browser's **Install app** or **Add to Home screen** option. On iPhone, open the page in Safari and choose **Share → Add to Home Screen**.

## Sync across devices

1. Create a Firebase Realtime Database and configure its security rules for the people who should have access. Do not leave a database publicly writable.
2. In RoomHisab, open **Sync & Share → Sync URL** and enter the database's REST URL ending in `.json` (for example, `https://YOUR-DATABASE.REGION.firebasedatabase.app/room.json`).
3. Save the same URL on each phone. Changes are sent when saved and the app checks for other devices' changes every 15 seconds while visible. Sync also runs when the app becomes active or the device reconnects.

Offline edits remain on that device and sync when a connection returns. Automatic sync requires internet access and the same database URL on all devices.

## Data and access

- App data is stored in browser storage. Download a JSON backup regularly if the data matters.
- A share link contains a snapshot of the current data. Anyone who gets the link can view that snapshot.
- The default settlement PIN is **7480**. The PIN only hides the settlement interface in the browser; it is not secure authentication. Anyone with access to the app's code or browser storage can bypass it.
- Cached app files may open offline, but cloud sync and uncached CDN resources need an internet connection.

## Project files

- `index.html` — App interface and logic.
- `manifest.json` — PWA metadata.
- `sw.js` — Offline app-shell and asset caching.
