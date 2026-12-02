# LIFE OS — Android installation package

This package turns the standalone LIFE OS HTML prototype into a Progressive Web App (PWA).

## Publish free with GitHub Pages
1. Sign in to GitHub and create a new **public** repository, for example `life-os`.
2. Upload **all files and folders in this package** to the repository root. Keep `index.html`, `manifest.webmanifest`, `service-worker.js`, and the `icons` folder together.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Choose branch **main** and folder **/(root)**, then Save.
6. Wait for GitHub Pages to publish the site. Its address will look like `https://YOUR-USERNAME.github.io/life-os/`.

## Install on Android / Chrome
1. Open the published HTTPS address in Chrome on your phone.
2. Tap Chrome's three-dot menu.
3. Choose **Install app** (or **Add to Home screen**, depending on Chrome version).
4. Confirm. LIFE OS will appear as an app icon.

## Important data note
LIFE OS uses browser local storage. Existing data in the old local `file://` copy is not automatically transferred to the hosted HTTPS app. Keep the old file and its data as a backup. After installation, use the hosted app consistently in Chrome/PWA so its data remains in that browser origin.

The service worker caches the app shell for offline reopening after the first successful online visit. It cannot guarantee alarms/sounds while Android suspends or closes the app.
