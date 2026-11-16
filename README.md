# STU.DY - installable offline app

Files: index.html (the app), manifest.webmanifest (install info), sw.js (offline caching), icon-192.png, icon-512.png.
Keep all files in the same folder.

## 1. Test on your computer
You need a web server (service workers don't run from a plain file). In this folder run:
    python -m http.server 8000
Open http://localhost:8000 in Chrome. Then DevTools > Application > Service Workers should show it running.
To test offline: DevTools > Network > tick "Offline" and reload. The app should still open.

## 2. Put it online (free, needs HTTPS)
Option A - Netlify Drop (easiest): go to app.netlify.com/drop and drag this folder in. You get an https link.
Option B - GitHub Pages: create a repo, upload these files to the root, then Settings > Pages > Deploy from a branch > main / (root). Your link will be https://yourname.github.io/repo-name/

## 3. Install on your phone
Open the https link once while online. Android Chrome: menu > "Install app". iPhone Safari: Share > "Add to Home Screen".
After that it opens offline like a normal app.

## 4. Updating
Edit index.html, then change VERSION in sw.js (for example 'studdy-v5') and upload again. Phones pick up the new version the next time they open the app online.

## Notes
- Home has Export / Import backup buttons. Export regularly and keep the file somewhere safe (Drive, email to yourself).
- Data is saved on each device (localStorage). It does not sync between phone and PC yet. Don't clear site data.
- The AI helper is disabled here: it needs a server. A small Python (FastAPI) backend is the next step.
- Fonts load from Google the first time, then are cached. Offline before that, system fonts are used.

## v3 additions
- Status tab: level, XP, rank, four stats and daily quests (calculated from your habits, focus sessions, tasks and expenses).
- Money > History: browse past months.
- XP counts from your existing data, except focus sessions, which are only counted from this update onward.

## v4 polish
- Cleaned CSS and code, fixed the page title, safer loading of saved data and backups, 16px inputs (no iOS zoom), keyboard focus outlines.
