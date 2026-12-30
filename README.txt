
IRONLOG – GYM, NUTRITION & FITNESS TRACKER
==========================================

ABOUT
-----
IronLog is a personal fitness tracking application designed to
help manage workouts, monitor training progression, plan meals,
track nutrition and maintain personal fitness records.

It is designed for mobile use, especially iPhone, and supports
offline access through Progressive Web App (PWA) functionality.


1. APPLICATION FEATURES
----------------------

A. WORKOUT TRACKING
- Multiple pre-defined workout programmes.
- Create and manage custom workout plans.
- Track exercises, sets, repetitions and weights.
- Record Reps in Reserve (RIR) for working sets.
- Separate warm-up and working sets.
- Track timed exercises.
- Automatically save workout entries.
- Resume unfinished workouts.
- Review previous workout performances.
- Track training days sequentially.
- Skip a training day when required.

B. PROGRESS TRACKING
- Weekly training activity.
- Monthly training activity.
- Exercise-specific progression charts.
- Weight, repetitions and RIR tracking.
- Plan-day progression.
- Activity log for completed physical activities.

C. NUTRITION
- Food database.
- Create and manage diet plans.
- View saved diet plans.
- Recipes and preparation instructions.
- Expandable recipe dropdowns.
- Edit existing recipes.

D. PROFILE
- Personal information.
- Height, age and body weight.
- Weekly weigh-in records.
- Daily calorie target calculator.
- Body-composition phases:
  Maintenance, Lean Bulk, Moderate Cut and Aggressive Cut.

E. SETTINGS
- Export application backup.
- Import an existing backup.
- Local database management.
- PWA installation instructions.


2. PROJECT FILE STRUCTURE
-------------------------

IronLog/
|
|-- index.html
|-- sw.js
|-- manifest.webmanifest
|-- icon.svg
|-- README.txt


3. HOSTING ON GITHUB PAGES
--------------------------

1. Create or open your GitHub repository.
2. Upload all application files to the repository.
3. Ensure index.html is in the root directory.
4. Open Settings → Pages.
5. Select the deployment branch and root folder.
6. Save the configuration.
7. Wait for GitHub Pages to publish the website.

Open the published HTTPS URL to access IronLog.


4. INSTALLING ON IPHONE
-----------------------

1. Open the published IronLog URL in Safari.
2. Tap the Share button.
3. Select "Add to Home Screen".
4. Confirm the application name.
5. Open IronLog from the Home Screen.
6. Load the application once while connected to the internet.

IronLog can then use its service worker for offline caching.


5. DATA STORAGE
---------------

IronLog uses browser-based local storage through IndexedDB.

Important:
- Workout records are stored locally on the device.
- Nutrition and profile records are stored locally.
- Data is not automatically synchronised across devices.
- Clearing Safari website data may delete application records.
- Reinstalling or changing browsers may affect access to records.

Always export a backup before making major changes.


6. BACKUP AND RESTORE
---------------------

To export:
1. Open IronLog.
2. Navigate to Settings.
3. Select Export Backup.
4. Save the generated backup file safely.

To restore:
1. Open Settings.
2. Select Import Backup.
3. Choose the previously exported backup.
4. Follow the application's import instructions.

Keep backup files in a safe location.


7. UPDATING THE APPLICATION
----------------------------

When a new version is available:

1. Export an application backup.
2. Replace the existing index.html with the updated file.
3. Upload the updated sw.js if provided.
4. Commit and push the changes to GitHub.
5. Open IronLog in Safari while online.
6. Reload the application to receive the latest version.

The service worker uses cache versioning to replace
older cached application files.

Do not change the IndexedDB database name or storage
structure unless the update specifically requires it.


8. IMPORTANT NOTES
------------------

- IronLog is a personal fitness tracking application.
- Calorie expenditure and nutrition estimates are approximate.
- Maintain regular backups.
- Do not delete browser website data without exporting records.
- Keep all application files in the correct repository location.
- Use HTTPS hosting for PWA installation and offline caching.


PROJECT
-------
Name: IronLog
Type: Personal Gym, Nutrition & Fitness Tracker
Platform: Web / Progressive Web App
Hosting: GitHub Pages
Primary Browser: Safari
Storage: IndexedDB
