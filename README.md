# Turabi- Trade- Automation

Bilingual (English/Hindi) PWA for **paper-trading simulation**. It is not connected to a broker and does not send real orders.

## Files
- `index.html` — dashboard layout
- `styles.css` — responsive light-green/gold UI
- `app.js` — simulated quotes, paper positions, SL/target modes, trailing SL, risk locks, CSV and localStorage
- `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png` — PWA support

## Important
The displayed watchlist is randomly simulated, not NSE/BSE live market data. No live Navia order can be placed. Keep API keys out of frontend files. A real integration needs an approved secure backend, Navia's current API docs/authentication, and applicable broker/exchange/SEBI compliance.

## Local test
Serve this folder over HTTPS or localhost (not `file://`). On a computer, `python -m http.server 8000` then open `http://localhost:8000`. On Android, deploy to GitHub Pages for HTTPS.

## GitHub Pages
Create a public repository named `Turabi-Trade-Automation`, upload all files to its root, then Settings → Pages → Build and deployment → Deploy from a branch → `main` → `/ (root)` → Save. Public repositories can use GitHub Pages on GitHub Free; no Enterprise trial is needed. Your URL will be `https://turabitrading-netizen.github.io/Turabi-Trade-Automation/` if that owner/repository name is available and exact.

## APK
After the HTTPS site is live, open PWABuilder, enter the site URL, choose Package for stores → Android → Other Android, review the package settings and generate/download the package. The Android package is a wrapper around this hosted PWA. Keep the website online for the app to load and update.
