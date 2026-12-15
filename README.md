# DRRR KeepAlive V1.0 — PWA source

This is a Progressive Web App (PWA) launcher, not an APK and not a native Android app.

## What it does
- Provides an installable-style home-screen launcher when the browser supports PWA installation.
- Opens https://drrr.com/ in the current standalone window.
- Caches only the launcher shell.

## Important limitations
- It cannot inspect or control the cross-origin DRRR page.
- It cannot keep a WebSocket alive after the OS/browser suspends the page.
- It does not auto-send chat messages or bypass site authentication.
- HTTPS hosting is required for service workers and reliable PWA installation.

## Deploy
Upload the contents of this folder to any HTTPS static host. Open the deployed `index.html` in Huawei Browser and look for an option such as “Add to Home screen” / “Add to desktop”. Availability depends on the browser version and region.
