# Aditya Homeopathic Clinic — Patient Records & Daily Register

An offline-first patient record and daily register web app for **Aditya Homeopathic Clinic**. Built as a zero-dependency Progressive Web App (PWA) that works on both mobile phones and desktop computers.

**Live App:** [https://adityahomeopathic5.vercel.app/](https://adityahomeopathic5.vercel.app/)

---

## Features

- **Password Lock Screen**: Protects clinic records on startup; password is stored locally on the device.
- **Live Partial Search**: Search by patient name, case paper number, file location, or notes as you type.
- **691 Preloaded Records**: Includes Files 6–12 (Case Paper Numbers `476–1167`), with a one-tap **To Check** filter for flagged entries.
- **Add, Edit & Safe Delete**: Suggests the next case paper number, warns about duplicate names or case numbers, and confirms before deleting.
- **Today's Visits**: Mark any patient as **New** or **Follow-up** in one tap and view today's list with date and time.
- **Daily Register & Month-to-Month Reports**: Manually record `Sr. No.`, `Date`, `Patient Name`, `Case No.`, `Phone No.`, and `New / Follow-up`, switch between months, and download or print monthly reports.
- **Bulk Import**: Paste multiple records at once (comma, tab, or dash separated) with a preview table.
- **Offline Storage & CSV Backup/Restore**: Saves data locally on the device (`localStorage`) with one-click CSV export and restore.
- **Installable App (PWA)**: Installable on Android, iPhone, and desktop browsers, plus a standalone Windows launcher (`Open Aditya Clinic App.bat`).

---

## Files

- `index.html` — Complete single-file application (HTML, CSS, JavaScript, and preloaded records)
- `manifest.json` — Web app manifest for installing as a standalone app
- `sw.js` — Service worker for offline caching
- `icon-192.png` / `icon-512.png` — App icons
- `Open Aditya Clinic App.bat` — Offline Windows standalone app launcher

---

## How to Use

1. **Web / Mobile App**: Open [https://adityahomeopathic5.vercel.app/](https://adityahomeopathic5.vercel.app/) and tap **Install App** (or **Add to Home Screen**).
2. **Offline on Windows**: Double-click `Open Aditya Clinic App.bat` or open `index.html` directly in any browser.
3. **Syncing Devices**: Data is stored per device in the browser. Use the **Backup** tab to download a CSV backup and restore it on another device.
