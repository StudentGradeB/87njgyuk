# RBI Grade A/B 2027 – Study Command Center (PWA)

Offline-first study planner for RBI Grade A & Grade B 2027. No frameworks, no CDNs, no build step.
Your progress is stored in the browser (`localStorage`) – use **Export JSON** in the app for backups.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app (HTML + CSS + JS) |
| `manifest.webmanifest` | Makes it installable (name, colors, icons) |
| `sw.js` | Service worker – caches everything for offline use |
| `icons/` | PNG icons (72–512 px), maskable icons, Apple touch icon, SVG, favicons |
| `favicon.ico`, `apple-touch-icon.png` | Root copies that some browsers/iOS look for by default |
| `.nojekyll` | Tells GitHub Pages to serve files as-is |

## Host on GitHub Pages

1. Create a new repository, e.g. `rbi-2027-planner`.
2. Upload **all files in this folder** (keep the `icons/` folder), or from a terminal:
   ```bash
   git init
   git add .
   git commit -m "RBI 2027 planner PWA"
   git branch -M main
   git remote add origin https://github.com/<your-username>/rbi-2027-planner.git
   git push -u origin main
   ```
3. Repo **Settings → Pages → Build and deployment → Source: Deploy from a branch → `main` / `(root)` → Save**.
4. After ~1 minute it is live at `https://<your-username>.github.io/rbi-2027-planner/`.

## Install on your phone

- **Android (Chrome):** open the URL → menu (⋮) → **Install app**.
- **iPhone (Safari):** open the URL → Share → **Add to Home Screen**.
- **Desktop (Chrome/Edge):** install icon in the address bar.

Open it once while online; after that it works fully offline.

## Updating the app later

Edit `index.html`, then bump `CACHE_VERSION` in `sw.js` (e.g. `v1.0.0` → `v1.0.1`) so installed copies pick up the change.
Progress is not lost on updates (it is in `localStorage`, not in the cache).

## Test locally

Service workers need `http://localhost` (not `file://`):

```bash
python3 -m http.server 8080
# open http://localhost:8080
```

## Notes hj

- All paths are **relative**, so it works under a repo sub-path (`/rbi-2027-planner/`) or on a custom domain.
- Progress is per browser/device and per URL. Use Export/Import JSON to move it between devices.

## Troubleshooting: "already installed" / no Install option

Installed apps are identified by the `id` in `manifest.webmanifest` (this app: `rbi-grade-ab-2027-study-planner`).
If you host several PWAs on the same `username.github.io`, every app **must** have a different `id`, and each should live in its own repo (its own sub-path).

If Chrome still says it is installed:
1. Uninstall the old copy: long-press the home-screen icon, then *Uninstall* (or Chrome menu, *Apps*).
2. In Chrome open the site, tap the lock icon, *Site settings*, *Clear & reset*. This also clears saved progress, so **Export JSON first**.
3. Reload the page twice (the first load installs the service worker), then menu, *Install app*.

Cloning this for another app? Change `id`, `name`, `short_name`, the `CACHE_NAME` prefix in `sw.js`, and the `localStorage` key.
