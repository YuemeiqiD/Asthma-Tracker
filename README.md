# Asthma Flare Diary

A small, mobile-friendly asthma flare diary built as a standalone HTML app. It uses a blue dashboard and stores diary data locally in the browser.

## Run locally

Open `index.html` in a modern browser. No build step, package manager, or server is required.

## Publish with GitHub Pages

1. Create a new GitHub repository.
2. Upload the files in this folder to the repository root (`index.html` must be at the root).
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)`, then save.
6. Wait for the Pages deployment and open the URL GitHub provides.

## Data and privacy

- Diary data is stored in this browser's `localStorage` on the device.
- The app does not have a server, account, or cloud synchronization.
- Browser storage is not a backup. Use **Export JSON** in the app to save a backup.
- Do not use a shared or public device for private health information.

## Important

This is a personal logging tool, not a medical device or treatment guide. It does not assess an asthma attack or recommend medication. Follow your clinician's instructions and emergency action plan.


## App icons

Included icons: `favicon.ico`, `favicon.png`, `icon-192.png`, `icon-512.png`, and `apple-touch-icon.png`, plus `manifest.webmanifest`. On Android, open the deployed GitHub Pages site in Chrome and choose **Add to Home screen** or **Install app** to use the icon.


## Daily medication and entry editing

Viani/Viani Forte and Prednisolon are set as daily values. Symptoms are in a separate panel. Each active-log entry has Edit and Delete controls; edits can update its details, severity, date, and time. App icons and a web app manifest are included for browser/home-screen use.
