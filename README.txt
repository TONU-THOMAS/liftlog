LIFTLOG — PERSONAL ANDROID PWA

Files:
- index.html: the app
- manifest.webmanifest: install name, icon and standalone display settings
- sw.js: offline app-shell caching
- icons/: custom LiftLog icons

INSTALL ON ANDROID:
1. Upload the CONTENTS of this folder to an HTTPS static host (GitHub Pages is one option).
2. Open the hosted HTTPS address in Chrome on your Samsung phone.
3. Open Chrome's three-dot menu and choose "Install app" (or "Add to Home screen").
4. Launch LiftLog from its new home-screen icon. It opens in standalone/full-screen app mode.

OFFLINE:
Open the app once while online so the service worker can cache the app shell. Then it can reopen offline.
Workout entries are stored locally in that browser profile.

BACKUPS:
Use History & Progress > Export backup to download a JSON backup.
Use Import backup to restore it. Import replaces the current device's workout history after confirmation.

IMPORTANT:
This is a single-device, local-storage app. It does not sync automatically between devices. Export backups regularly and keep them somewhere safe. Browser persistent-storage protection is requested where supported, but no browser can guarantee data will never be cleared.
