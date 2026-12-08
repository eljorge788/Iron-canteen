# Iron Canteen

Chris's water and drink tracker, a sister app to Arc & Iron, published with GitHub Pages at
https://eljorge788.github.io/Iron-canteen/ (repo name has a capital I; Pages paths are case-sensitive)

## Layout
- `index.html`: the whole app (markup, CSS and JS in one file, no build step). Four views (`#v-today`, `#v-log`, `#v-awards`, `#v-set`) switched by the bottom tab bar (`showTab()`); only one is visible at a time. Today: canteen, add water, bottle picker, today's workout, other drinks, pace. Log: today's entries, Forgot to log a drink? (`#missF`), last 7 days, past days list (`drawDays()`). Awards: streaks and badges. Settings: Is my goal right? guide, sweat-rate test, goal calculator, settings, backup, install help, drink notes.
- `sw.js`: service worker. Network-first for the page so updates reach phones on next open. Bump `CACHE` when changing icons or the manifest.
- `manifest.webmanifest` and `icons/`: home-screen install. `icons/badge.svg` is the master logo, a round patch badge matching Arc & Iron and Iron Soul (copper ring, "IRON CANTEEN" on top, "HYDRATE · TRACK · TRAIN" below, steel canteen with copper cap, leather strap, aqua water); the PNGs have the lettering baked in; PNGs are exported from it with rsvg-convert (icon-192/512 transparent; maskable = badge at 80% and apple-touch = badge at 92% on #1B2328).

## Data
Everything lives in localStorage under `ironcanteen`: `{v:1, days:{"YYYY-MM-DD":{mode:'train'|'rest', goal, entries:[{oz, ts, drink?, raw?, caf?}]}}, set:{bottles:[{id,name,oz}], defB, curB, bottle, goalT, goalR, dayGoal?:[7 oz-or-null, 0=Sun], train:[weekday numbers, 0=Sun], times:["HH:MM"...], theme, profile?}}`.
- Each day stores the `goal` it started with (`goalFor(mode, weekday)`); older saves get one stamped on load. `goalOf(d)` reads it. Switching Training/Rest updates today's goal only.
- `set.dayGoal` comes from the goal calculator (per-weekday training goals); editing the training goal by hand clears it.
- Bottles: `fixBottles()` migrates the old single `set.bottle` into `set.bottles` and keeps `set.bottle` equal to the default bottle's size (used for pace and fill marks). `curB` is the bottle picked for logging. Water entries from a bottle carry `b` (id), `bn` (name at the time) and `part` ('full'|'half'). Bottle names are user text: always pass them through `esc()` before they go into HTML.
- `oz` is the amount credited as water. For drinks, `raw` is the size drunk, `drink` an id from `DRINKS`, `caf` mg of caffeine.
- Keep the key and record shapes backward compatible so updates never wipe anyone's history. Never remove a `DRINKS` id; old entries refer to it.
- New days take their mode from `set.train`; changing settings never rewrites past days.
- Editing: every entry row (`entLi()`, today and past days) has a time field and Remove; past-day removes need a second tap. Changing a time keeps the first time in `ts0` (set once) and clamps to now; `entsChanged(k)` re-sorts a day by `ts`, so entry arrays are always in time order. `undoLast()` removes `lastAdded`, not the last array item. Forgot to log a drink? adds an entry to any day up to now (creating the day with `dayOf(k)`). `openDays` keeps past days open across redraws; the minute timer skips `render()` while a field in the log, form or sweat test has focus (`busy()`).
- Backup files use `app: "iron-canteen"`; restore merges entries (dedupes on ts+oz, and on ts0+oz for edited entries) instead of replacing; sweat tests merge by `ts`, and a test running on this phone stays running.

## Achievements
`ACH` lists badges ({id, n, d, t tier, g glyph, v(ctx), need}); `achCtx()` counts everything from the log. `checkAch()` runs on every render and stores the earn time in `S.ach[id]`; earned badges are never taken away and ids must never change. The first run credits past history silently. Streaks are recounted from the log (`curStreak()`, `bestStreak()`); a day counts when `total >= goalOf(day)`. Today's unfinished day doesn't break the current streak.

## Drink factors
From the beverage hydration index research: Maughan et al. 2016 (AJCN 103:717) found cola, diet cola, coffee, tea, juice, sparkling water and sports drinks no different from water over 4 h, milk better. Millard-Stafford et al. 2025 (Nutrients 17:2913) found high-caffeine energy drinks around 0.92 of water, so they count at 0.9. Caffeine per oz values are typical label amounts.

## Goal calculator
`calc(profile)` in index.html. Base = half the IOM 2005 drinks AI (men 101 oz, women 74 oz) + half of 28 mL/kg body weight (adjusted at BMI 30+: Devine ideal weight + 0.4 x excess). Pregnancy +4 oz, breastfeeding +31 oz (AI 2.3 L / 3.1 L from drinks). Climate +0/8/16 oz, altitude 8,000 ft+ +16 oz. Each activity adds sweat replaced 1:1: `ACTS` rate (L/h, moderate, cool, 75 kg) x intensity (0.7/1/1.3) x conditions (1/1.25/1.5) x body size (kg/75, 0.75-1.5), capped at 2 L/h (ACSM range 0.5-2). "Use these goals" sets goalR, goalT (average of training days), dayGoal and train. Profile is stored in `set.profile`; never add a profile field that a backup restore would need to drop.

## Sweat-rate test
Settings `#sweatBox`, drawn by `drawSweat()`. Tests are `set.sweat` [{ts, act (ACTS id), int, cond, min, u 'us'|'metric', pre, post, drank oz}]; a running test is `set.sweatOn` {ts?, act, int, cond, u, pre} (no ts = entering a past workout), and Today shows `swCard()` while one runs. Sweat = (pre - post) lb x 15.34 oz + drank (the real volume, `raw` for drinks, logged since the start), per hour. Refill shown as 20-24 oz per lb lost. `calc()` uses `swMeasured()` for any activity with a test: the average measured L/h, same conditions if tested else scaled by COND, intensity scaled by INT, capped at 3 L/h. Tests with no sweat or over 3.5 L/h are refused. Badge `sweat` (Know your sweat).

## Today's workout
Today card `#wkCard` (`drawWork()`, run by `render()`). Logging a workout stores `d.work` [{ts, act (ACTS id), int, cond, min, oz, m (1 = rate from a sweat test)}] and `d.base` (the rest goal at the first one) on today, makes it a training day, and sets `d.goal = wkGoal(d)` = base + every session's oz. `sessionOz()` uses `swMeasured()` when a test exists, else the calculator's estimate (ACTS x INT x COND x body size from the profile weight, 75 kg if none). While workouts exist, Rest is refused and `refreshToday()` moves `base` to the new rest goal; removing the last one deletes `work`/`base` and returns the day to its normal mode and goal. The form defaults to the calculator activity planned for today's weekday, else `set.lastWork`, else the first activity. Restore merges workouts by `ts`. Past days list their workouts. There is no automatic link to Arc & Iron: installed iPhone web apps each get their own storage even on the same origin (tested Dec 2026), so Iron Canteen can't read Arc & Iron's log.

## Backups
Backups (IronBackup, shared with the sister apps; keep the three copies the same): an inline `<script>` before the main one holds the module and its `IronBackup.init({...})` config. On the first open of each day, before the app runs, it copies the app's own localStorage keys into IndexedDB (`<app>-snapshots`, store `snaps`, keyed by day): the last 7 days, one per week for 5 more weeks, and always the largest copy, so a wipe can't push good copies out. Restoring a copy (two taps, Settings backup section `#ibPanel`) replaces the app's keys and reloads; the data it replaced is kept as `undo` ("Before your last restore"). Save backup hands the normal backup file (`bkData()`) to the share sheet (Save to Files → iCloud Drive), falling back to a download; meta in localStorage `ib-<app>` `{last, every (days, 0 = off, default 7), snooze}`. When `last` is older than `every` and there is data, `[data-ib-card]` shows a Time for a backup card. A web app can't write to iCloud on its own, so the off-phone copy always takes the user's tap. Restore from a backup file is unchanged (merges). The card sits at the top of Today; `own` is the `ironcanteen` key; saving off the phone sets `set.backedUp` for the Safe keeping badge (`bkSaved()`).

## Working on it
- Test changes before pushing (a jsdom smoke test: log water and a drink, reload, check the entries survive, restore a backup).
- Pushing to `main` publishes the site within a couple of minutes.
- `[hidden]{display:none!important}` is global, because `.row`, buttons and other classes set display and would otherwise show hidden elements.
- Keep the copy plain; it is a tracking aid, not medical advice.
