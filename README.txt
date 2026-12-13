FAMILY SAFE — FINAL WEB DASHBOARD PACKAGE

CONTENTS
- index.html: English dashboard
- manifest.webmanifest: installable web app metadata
- sw.js: offline cache service worker
- icon.svg: app icon

HOW TO USE
1. Extract this ZIP.
2. Open index.html in a modern browser to use the dashboard locally.
3. For install/offline PWA behavior, host the extracted folder on an HTTPS static host, then open the hosted URL in Chrome on Android and choose Install app / Add to Home screen.

WORKING FEATURES
- Add/remove family member entries
- Record manual safety alerts
- Export report as JSON
- Store data locally in the current browser
- Installable PWA metadata and offline cache when served over HTTPS

IMPORTANT LIMITATIONS
This package is NOT a native Android APK. It does not access, read, monitor, or forward SMS.
It has no remote account, cloud database, or multi-device synchronization.
Records stay in the browser on the device where they were entered.
A real SMS security application requires native Android development, suitable permissions
and role handling, consent, secure backend services, testing, and applicable platform-policy review.
