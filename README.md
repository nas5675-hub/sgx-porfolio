# SGX Portfolio Tracker PWA (free)

This is a standalone, framework-free Progressive Web App for Android Chrome and iPhone Safari. It needs **no computer server after deployment** and **no Apple Developer account**. The ZIP contains ready-to-host static files, **not a public website**.

## Publish for free using GitHub Pages
1. Sign in to https://github.com and create a new **public** repository (e.g. `sgx-portfolio-pwa`).
2. Upload the **contents** of this folder (not the folder itself) to the repository root, including `index.html`, `sw.js`, `manifest.webmanifest` and icon files.
3. Open repository **Settings → Pages → Build and deployment**; choose **Deploy from a branch**, branch **main**, folder **/(root)**, then Save.
4. Wait for the HTTPS Pages URL to become available under Settings → Pages. It typically looks like `https://YOURNAME.github.io/sgx-portfolio-pwa/`.
5. Open the HTTPS URL on your phone. iPhone: Safari → Share → **Add to Home Screen**. Android: Chrome menu → **Install app** / **Add to Home screen**.
6. After installing, the PWA opens independently of your computer. Internet is needed to try live Yahoo Finance requests.

## Caveats
- **Yahoo Finance browser CORS may block requests**. When unavailable, the app displays **clearly labeled illustrative mock prices and charts**. No fabricated prices are represented as live.
- Holdings, watchlist, language, font size and dividend entries use `localStorage` on **each device**. There is no account, sync, backup or automatic migration from the previous Expo/AsyncStorage app. Deleting site data can erase your records.
- Cost basis includes manual purchase fees; total return = unrealized P/L + manually logged dividends. Sales, splits, withholding taxes and dividend reinvestment are not tracked.
- Static app shell is cached by a service worker for offline launch. Market prices require connectivity; mock data may be shown offline.
- Hosting a personal finance tracker in a **public repository exposes the source code**, not your device-local portfolio records. Do not commit private holdings, credentials, or API keys.
- Test with small example entries before relying on results. No production market-data SLA or guaranteed quote availability.
