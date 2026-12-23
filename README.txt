PAN PARLOUR BILLING & STOCK APP

PACKAGE CONTENTS
- index.html: billing, stock, customer Khata, reports, XML import/export, CSV statements, two local login roles.
- manifest.webmanifest and sw.js: PWA install/offline cache support when hosted on HTTPS or localhost.

FIRST LOGIN (DEMO CREDENTIALS)
Master Admin: username admin / password admin123
Parlour login: username shop / password shop123
Change these credentials in the code before deployment. This demo's login is local-device access control only, not secure server authentication.

USE OFFLINE ON ONE DEVICE
1. Extract this ZIP into a folder on the Android phone.
2. Open index.html in Chrome. Data is saved in that browser's local storage and remains on that device when offline.
3. Do not clear browser data. Export XML backups regularly and copy them to a safe folder/cloud drive.
4. After each new bill or Khata payment, the app attempts to download a CSV statement. You can also use Download CSV Statement.
5. Save XML Backup creates a complete XML backup. Import XML restores a backup.

INSTALLABLE PWA
For install prompt and reliable service-worker offline caching, host the package on an HTTPS website (or run on localhost), then open it in Chrome and choose Add to Home screen. Opening a file:// HTML directly does not allow service workers.

IMPORTANT ONLINE / MULTI-DEVICE LIMIT
This package is a standalone offline prototype. XML export/import lets you copy data between devices manually. It does NOT automatically upload to a website or synchronize multiple phones. For secure live online sync, deploy a backend/API with database, per-parlour accounts, server-side master admin, HTTPS, authentication, backups and conflict handling. Do not use demo passwords or this local login for public production.
