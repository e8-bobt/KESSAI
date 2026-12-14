KEßAI PWA package

Deploy
1. Upload all files in this folder (index.html, manifest.webmanifest, sw.js, favicon.ico, favicon-32.png, favicon-48.png, apple-touch-icon.png, icon-192.png, icon-512.png, icon-maskable-512.png, analytics-icon.png) to the same folder in a GitHub Pages repository.
2. Open the published HTTPS URL while online, wait for the page to finish loading, then reload once while still online. The service worker caches the app shell and external UI dependencies on the controlled reload.
3. On iPhone/iPad Safari: Share > Add to Home Screen.
4. On desktop Chromium: use the install icon in the address bar when available.

Data safety
- Existing transaction data is kept in browser localStorage using the original KEßAI storage keys.
- An additional best-effort IndexedDB recovery snapshot is written after successful saves.
- Use Analytics > export dropdown > Full data backup (.JSON) regularly.
- Restore replaces current app data after confirmation. Export a backup first.
- Browser storage is local to the browser profile/device. This package does not provide automatic iCloud sync.

Offline notes
- The app shell and external CDN dependencies are cached after the first successful online visit.
- First-time setup still requires an internet connection. If a CDN resource failed to load on first visit, it may not be available offline until a successful online reload.

Ghi chú / Note:
- Thẻ tín dụng được tính vào chi tiêu ngay tháng quẹt thẻ. Khi trả sao kê, KHÔNG nhập thêm một khoản chi tiêu nữa để tránh tính hai lần.
- Credit card spending counts in the month it is charged. Do not log the statement payment as another expense, or it will be counted twice.
