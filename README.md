# Neon Snake

A neon arcade take on Snake, built as an installable Progressive Web App (PWA). No build step, no dependencies.

## Play

- **Swipe** anywhere, tap the **on-screen D-pad**, or use **arrow keys / WASD**.
- Eat **10 orbs** to unlock the next maze (7 mazes, then they loop faster).
- Board edges and maze walls are deadly; the snake speeds up as it grows.
- **Space / P / Esc** pauses. The game also pauses itself when you switch away.
- Sound toggle and D-pad toggle are in the top bar; your best score is saved on the device.

## Install as an app

Once deployed over HTTPS:

- **Android / Chrome / Edge:** tap the install button in the game's top bar, or use the browser menu → *Install app*.
- **iPhone / iPad (Safari):** Share → *Add to Home Screen*.

After the first visit the game works fully offline.

## Project layout

```
index.html             the whole game (HTML, CSS, JS)
manifest.webmanifest   PWA manifest (name, colors, icons)
sw.js                  service worker: offline caching
icons/                 app icons (any + maskable), favicon, Apple touch icon
vercel.json            Vercel headers for the service worker and manifest
```

## Deploy to Vercel

1. In Vercel, **Add New → Project** and import this GitHub repo.
2. Framework preset: **Other**. Leave Build Command and Output Directory empty (it's a static site served from the repo root).
3. Deploy. Every push to `main` redeploys automatically.

Or from the CLI: `npx vercel` (preview) / `npx vercel --prod`.

## Run locally

```
python3 -m http.server 8000
# open http://localhost:8000
```

## Shipping updates

When you change any cached file, bump `VERSION` in `sw.js` (e.g. `v1` → `v2`) so installed copies pick up the new version.
