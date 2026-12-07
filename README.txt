SLEEPWELL — IPHONE-ONLY SETUP

This is a phone-friendly installable web app (PWA), not a native HealthKit app. It includes a monthly sleep calendar with green goal-met days, red below-goal days, gray unlogged days, and tappable day details.

EASIEST WAY TO TRY IT:
1. Host these four files on an HTTPS static website. The folder contains index.html, manifest.webmanifest, sw.js and icon.svg.
2. Open the hosted site in Safari on your iPhone.
3. Tap Share → Add to Home Screen → Add.
4. Launch Sleepwell from your Home Screen.

A simple phone-only hosting route is GitHub Pages:
1. In Safari, sign in to GitHub or create an account if you meet its age requirements.
2. Create a public repository named sleepwell.
3. Use Add file → Upload files and upload all four files from this folder.
4. Commit the files.
5. Open repository Settings → Pages; choose Deploy from a branch, branch main, folder /(root), and Save.
6. Wait for the published Pages URL, open it in Safari, then Add to Home Screen.

APPLE HEALTH:
Safari web apps cannot directly access HealthKit. To bring Health data in, open the Health app → profile picture → Export All Health Data. Unzip the export in Files, then choose export.xml in Sleepwell's Apple Health import section. The app parses sleep-analysis records locally in the browser. Export files can contain very sensitive information; keep them private and do not upload them to public repositories or third-party sites.

DATA:
Manual entries and goal are saved in local browser storage on this device. Export CSV from History for a backup. Clearing Safari website data can erase the local data.
