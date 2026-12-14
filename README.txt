IRONLOG GYM TRACKER

Publish the contents of this folder to an HTTPS static host (GitHub Pages or Netlify). Open the HTTPS URL in Safari, tap Share > Add to Home Screen. Load once online for offline caching.

Workout data is stored in IndexedDB in this browser on this device. It does not sync to iCloud or other devices. Use Settings > Export backup regularly.

The 12 program structures and exercise descriptions are carried forward from the prior program analysis. Plans 1–11 generally do not specify sets/reps; starter set rows are editable logging fields, not prescriptions. Plan 12 descriptions retain its more detailed dosage.

Do not clear Safari website data without exporting a backup. HTTPS is required for PWA installation and offline caching.

UPDATE v2: Dead hangs and other detected static holds use duration-in-seconds fields. Session-only exercise substitutions preserve the original program exercise and are shown in workout history.

UPDATE v3
- Program details now display as readable exercise cards grouped by their original section headings.
- Backups now include an app identifier, schema version and export timestamp.
- Import accepts both the earlier flat IronLog JSON backup and the new versioned backup format.
- The existing IndexedDB database name and version are unchanged. Existing local workout records are not cleared by this update.
- Future feature areas (mobility/tendon routines, exercise tier library, nutrition) should be added as separate modules. Keep the existing workout session data model and IndexedDB records intact; make future imports additive/backward-compatible rather than resetting the database.
