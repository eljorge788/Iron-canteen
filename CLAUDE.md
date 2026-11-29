# Iron Canteen

Chris's water and drink tracker, a sister app to Arc & Iron, published with GitHub Pages at
https://eljorge788.github.io/Iron-canteen/ (repo name has a capital I; Pages paths are case-sensitive)

## Layout
- `index.html`: the whole app (markup, CSS and JS in one file, no build step).
- `sw.js`: service worker. Network-first for the page so updates reach phones on next open. Bump `CACHE` when changing icons or the manifest.
- `manifest.webmanifest` and `icons/`: home-screen install. `icons/badge.svg` is the master logo (steel canteen, leather strap, aqua water); PNGs are exported from it with rsvg-convert (maskable = the badge scaled to 80% on the same ground).

## Data
Everything lives in localStorage under `ironcanteen`: `{v:1, days:{"YYYY-MM-DD":{mode:'train'|'rest', entries:[{oz, ts, drink?, raw?, caf?}]}}, set:{bottle, goalT, goalR, train:[weekday numbers, 0=Sun], times:["HH:MM"...], theme}}`.
- `oz` is the amount credited as water. For drinks, `raw` is the size drunk, `drink` an id from `DRINKS`, `caf` mg of caffeine.
- Keep the key and record shapes backward compatible so updates never wipe anyone's history. Never remove a `DRINKS` id; old entries refer to it.
- New days take their mode from `set.train`; changing settings never rewrites past days.
- Backup files use `app: "iron-canteen"`; restore merges entries (dedupes on ts+oz) instead of replacing.

## Drink factors
From the beverage hydration index research: Maughan et al. 2016 (AJCN 103:717) found cola, diet cola, coffee, tea, juice, sparkling water and sports drinks no different from water over 4 h, milk better. Millard-Stafford et al. 2025 (Nutrients 17:2913) found high-caffeine energy drinks around 0.92 of water, so they count at 0.9. Caffeine per oz values are typical label amounts.

## Working on it
- Test changes before pushing (a jsdom smoke test: log water and a drink, reload, check the entries survive, restore a backup).
- Pushing to `main` publishes the site within a couple of minutes.
- Keep the copy plain; it is a tracking aid, not medical advice.
