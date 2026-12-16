# Chrono — Intermittent Fasting & Structured Eating PWA

A standalone, luxury obsidian-and-gold Progressive Web App (PWA) for intermittent fasting, protein-first structured eating, bio-analytics, and 4-layer mobile phone notifications.

## Files Included
- `index.html` — Complete standalone web application (no build step required)
- `manifest.json` — PWA manifest for iOS & Android Home Screen installation
- `sw.js` — Service Worker for offline support and native OS notification delivery
- `icon.png` / `icon-192.png` / `icon-180.png` — Custom Chrono app icons sized for iPhone, iPad, and Android
- `.nojekyll` — Ensures clean static hosting on GitHub Pages

## Deploy to GitHub Pages (2 Minutes)
1. Create a new public repository on GitHub (e.g., `chrono-app`).
2. Click **Add file → Upload files**, drag all files from inside the `chrono-app` folder into the upload box, and click **Commit changes**.
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**, select **main** and **/ (root)**, then click **Save**.
5. Wait ~60 seconds and open your live `https://<your-username>.github.io/chrono-app/` link.

## Install on iPhone (Safari)
1. Open your GitHub Pages `https://` link in **Safari** (not Chrome).
2. Tap the **Share** button → **Add to Home Screen**.
3. Confirm the gold **Chrono** icon appears, ensure **Open as Web App** is ON, and tap **Add**.
4. Open **Chrono** from your Home Screen → go to the **Alerts** tab → enable notifications and arm your `ntfy.sh` topic for guaranteed lock-screen alerts.
