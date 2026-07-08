# CamChess — deploy guide

Everything in this folder is the finished website. Nothing to build.

## Files
- `index.html` — the whole game (PWA-wired)
- `manifest.webmanifest` — install metadata (name, colors, icons)
- `sw.js` — service worker (offline play vs AI, instant loading)
- `icons/` — lotus seal at 512, 192, 180 (apple-touch), 32 px

## Deploy with GitHub + Netlify (recommended, same as CarTaxKH)

In Terminal, inside this folder:

    git init
    git add .
    git commit -m "CamChess v1"
    git branch -M main
    git remote add origin https://github.com/monith79/camchess.git   # create the empty repo on GitHub first
    git push -u origin main

Then on https://app.netlify.com:
1. Add new site → Import an existing project → GitHub → pick `camchess`
2. Build command: (leave empty) · Publish directory: `/`
3. Deploy. Site settings → Change site name → `camchess` → you get https://camchess.netlify.app

Every future `git push` redeploys automatically.

## Fastest possible alternative (no git)
Drag this whole folder onto https://app.netlify.com/drop — live in ~30 seconds.

## Verify the PWA
1. Open the site in Chrome → DevTools → Lighthouse → run the PWA audit (should pass installable).
2. On Android Chrome you'll get "Add to Home screen"; on iOS Safari: Share → Add to Home Screen.
3. Airplane-mode test: the app should still open and play vs AI (online mode needs internet).

## Notes
- Online play, chat, and voice use PeerJS's free public broker — no server of yours.
- When you update `index.html`, bump `camchess-v1` in `sw.js` (v2, v3, …) so players get the new version.
- This same folder is what PWABuilder will wrap for the Play Store (next step).
