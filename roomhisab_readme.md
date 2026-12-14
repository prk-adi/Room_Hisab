# RoomHisab — 3-Roommate Advance & Expense Tracker

**RoomHisab** is a lightweight, mobile-friendly Progressive Web App (PWA) built for 3 roommates (**Aditya**, **Dhirendra**, and **Shivam**) to manage shared advance pools, daily room expenses, fixed monthly bills, and exact end-of-month settlements.

**Developed by:** Aditya Gulshan

---

## Core Features

| Feature | Description |
| :--- | :--- |
| **Advance & Kharch Tracking** | Log pooled advance contributions and daily expenses with exact **Date & Time** stamps. |
| **Auto-Switch Payer** | Automatically defaults to **Aditya (You)** when the Common Advance Pool runs out (`₹0` or less), with 1-tap quick payer chips and item presets (`+ Dudh`, `+ Sabzi`, `+ Rashan`, `+ Gas`, `+ Bijli/WiFi`). |
| **₹200 Low Advance WhatsApp Alert** | Triggers an alert banner and modal when remaining advance drops below ₹200 (customizable), opening WhatsApp with a pre-filled reminder message. |
| **Final Hisab & Mark Paid** | Calculates each roommate's Advance, Out-of-Pocket spend, Fair Share, and exact **Who Pays Whom** transfers (including Common Pool Deficit), with **Mark Paid** and **Undo**. |
| **Fixed Monthly Bills** | Save recurring bills like **Room Rent (₹7,500)** and **WiFi Bill (₹600)** and add them in 1 click. |
| **Month-End Report & Exports** | Filter by month, view category breakdown charts, download **CSV**, copy **WhatsApp Hisab**, or generate a **Print / PDF Slip**. |
| **Refresh Persistence & Dark Mode** | All data, selected month filters, and theme preferences persist in `localStorage`. |
| **Offline PWA Support** | Includes `index.html`, `manifest.json`, and `sw.js` for home-screen installation and offline caching. |

---

## Package Contents (`room_hisab_pwa.zip`)

- `index.html` — Complete self-contained RoomHisab application with Service Worker registration.
- `manifest.json` — PWA manifest for standalone installation on Android and iOS.
- `sw.js` — Service Worker caching app shell and CDN assets for offline use.

---

## How to Publish Free (Netlify Drop)

1. Extract `room_hisab_pwa.zip` into a folder containing `index.html`, `manifest.json`, and `sw.js`.
2. Open [Netlify Drop](https://www.google.com/search?q=https%3A%2F%2Fapp.netlify.com%2Fdrop) and sign in with a free account.
3. Drag and drop the extracted folder onto the page to get a live `https://...netlify.app` URL.
4. Share the link with **Dhirendra** and **Shivam** and tap **Install App** in Chrome or Safari to add it to your home screen.

---

## How to Enable Live Sync Across All 3 Phones (Firebase)

1. Open [Firebase Console](https://www.google.com/search?q=https%3A%2F%2Fconsole.firebase.google.com) and click **Create a project** (e.g., `RoomHisab`).
2. Go to **Build -> Realtime Database -> Create Database**, select a region, and choose **Start in test mode**.
3. Copy your database URL (e.g., `https://roomhisab-xxxx-default-rtdb.firebaseio.com/`) and append `/room.json`.
4. In RoomHisab, open **Sync & Share**, paste the full `.json` URL under **1. Live Cloud Sync**, and click **Save & Sync Now**.
5. Save the exact same URL on all 3 roommates' devices so every advance, expense, and settlement syncs automatically.

---

## How to Convert to an Android APK

1. Publish `room_hisab_pwa.zip` to an HTTPS URL (such as Netlify Drop or GitHub Pages).
2. Open [PWABuilder](https://www.google.com/search?q=https%3A%2F%2Fwww.pwabuilder.com), enter your live HTTPS URL, and click **Start**.
3. Choose **Package for stores -> Android -> Generate Package** to download an installable `.apk` file.
