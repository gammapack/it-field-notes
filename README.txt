IT FIELD NOTES UPDATE — Asset Tag + Employee Number

Files to replace in your GitHub repository:
- index.html
- sw.js

Do not delete or replace manifest.webmanifest or icon.svg.

The update adds two optional fields after Nearest column:
- Asset Tag
- Employee Number

Both fields are saved with each note, appear in Work History, are searchable, can be edited, and are included in CSV and JSON backups. Existing notes are compatible; the new fields will simply be blank on older notes.

After uploading both files to the root of the existing repository, GitHub Pages will publish them. The updated service worker uses a new cache version so the installed app can receive the new files.

IMPORTANT BACKUP STEP:
Before updating, open the currently installed app > Settings > Download full backup. Keep that JSON file somewhere safe. Updating the website should not erase local notes, but always keep a backup.

After the upload:
1. Open the app while connected to the internet.
2. Refresh/reopen it. If the old screen remains, fully close the app and reopen it once or twice.
3. Confirm the two new fields appear below Nearest column.
4. Test with a non-sensitive sample note and verify the fields show in Work History and CSV export.

The app still stores notes locally in the browser/app on this device. It does not sync to GitHub. It is not encrypted. Follow employer policy before entering company identifiers.
