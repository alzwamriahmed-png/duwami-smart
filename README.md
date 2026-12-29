# DAWAM — Smart Staff Scheduler

A clean rebuild of DAWAM as a private, offline-first scheduling tool.

## Principles
- No Supabase, Firebase, backend, account system, or remote database.
- All center, staff, leave, and schedule data stays in this browser's local storage.
- Export and restore a JSON backup from the top bar.
- GitHub Pages hosts only the static application files.
- The app shell is cached for offline use after the first successful visit.

## Run
Enable GitHub Pages for the `main` branch, root folder. Open the published site and add it to your device home screen if desired.

## Current features
- Center opening hours, shift count and shift windows.
- Editable work locations: Male Nursing Room, Female Nursing Room, Triage, EPI.
- Staff records, fixed or rotating shift preferences, fixed two-day weekly rest pattern.
- Medical leave, absence and annual leave records.
- Monthly roster with weekly views, hours/rest/medical leave summaries, print and CSV export.
- Local JSON backup and restore.

## Privacy
Browser storage is local to the device and browser profile. Clearing site data or changing devices can remove access to the stored information; export backups regularly. The service worker caches the application shell, not user records.
