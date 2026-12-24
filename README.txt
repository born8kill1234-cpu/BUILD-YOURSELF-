BUILD YOURSELF — PWA package

Files:
- index.html: your player-only HTML, with PWA metadata and service-worker registration added.
- manifest.webmanifest: app name, icon, and install display settings.
- service-worker.js: caches the basic app shell for offline loading.
- icons/: app icons.

IMPORTANT:
1. Upload the CONTENTS of this folder into the ROOT of your existing GitHub Pages repository (same folder as the existing player HTML).
2. The main file must be named index.html.
3. Keep your existing Supabase project and settings. This package does not change your database or SQL.
4. Offline mode only provides a cached app shell. Google/Discord login, Supabase sync, leaderboard, and other server features need an internet connection.
5. After publishing, check the site over HTTPS and test sign-in before relying on it.
