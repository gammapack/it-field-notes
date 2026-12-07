# IT Field Notes — local-first starter

## Included
- Android-friendly responsive web app
- IndexedDB storage for notes (on this browser/device)
- Customizable building, floor, and category lists
- Remembers the last selected building and floor
- Automatic date/time and Year → Month → Day history
- Search, edit, delete
- CSV export for today, date range, or all notes
- JSON full backup and restore
- Offline app shell after first load (PWA service worker)

## Important storage note
Notes are stored in the browser's IndexedDB on this device. They are not synced to a cloud. Clearing browser/app data or uninstalling the browser may erase notes. Export JSON backups regularly. The app is not encrypted; use only if permitted by your employer and avoid passwords or sensitive information.

## Run locally for testing
Open `index.html` in a modern browser for basic use. For installable/offline PWA behavior, serve this folder over HTTPS (or localhost). A free static host such as GitHub Pages can host the app files; hosting does not add cloud storage or synchronization.

## Install on Android
1. Host the folder on an HTTPS static site approved for your use.
2. Open the site in Chrome on Android.
3. Use Chrome menu → Add to Home screen / Install app.
4. Open the installed app. Notes remain in that browser's local storage.

## Email export
On Android, CSV export uses the system share sheet when supported. Choose your work email app and send the CSV attachment. Otherwise the CSV downloads and can be attached manually. The app does not send email itself or store an email address.

## Backups
Settings → Download full backup creates a JSON file containing notes and dropdown settings. Restore backup imports notes and settings; matching note IDs are replaced.
