# Viram

A calm morning app: one interesting fact from an area you pick, plus angle puzzles with diagrams, and slow puzzles (number grid, word search, number path, lights out, pattern tiles, jigsaw, unscramble, mandala, connect the dots). No feeds, no scores, works offline once opened.

## What is in this folder

- `index.html` is the whole app.
- `manifest.webmanifest`, `sw.js` and the four `.png` icons make it installable and let it work offline.

Everything is plain files, so any static web host can serve it. Keep the files together in one folder.

## Put it online for free

Any of these work. Pick one.

**GitHub Pages**
1. Create a free GitHub account and a new public repository.
2. Upload every file in this folder (there are no sub-folders), commit, then open Settings, Pages, and publish from the main branch.
3. GitHub shows your web address after a minute or two. Public means anyone with the address can see the files. This app holds no personal data.

**Cloudflare Pages**
1. Create a free Cloudflare account and open Workers and Pages.
2. Create a Pages project using direct upload, and upload this folder.
3. You get a web address ending in `.pages.dev`.

Other static hosts such as Netlify work the same way. Free plans and their limits change, so check the host's pricing page before you sign up. This app is a handful of small files.

## Add it to an iPhone

1. Open your web address in Safari.
2. Tap Share, then Add to Home Screen, then Add.
3. Open it from the new icon. It runs full screen and works without a connection after the first load.

On iPhone the home screen icon keeps its own saved facts, separate from Safari. Send the web address to friends and each person adds their own icon.

## Updating later

If you change any file, edit `sw.js` and bump the cache name (for example `viram-v23` to `viram-v3`), then upload again. Phones pick up the new version the next time the app is opened online.
