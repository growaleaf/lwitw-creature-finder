# Little Witch in the Woods: Creature Finder

Static page. A "by material" lookup lets you type the one item your potion needs and see which creature gives it, its region, area and time of day. A full sortable, searchable table of all 34 creatures sits below it, filterable by region and time of day.

## Data

Parsed from `../source.txt` (bloxodes.com, "All 34 Creatures and Where to Find Them in Little Witch in the Woods", https://bloxodes.com/wiki/little-witch-in-the-woods/creatures, fetched 2026-12-08; page itself says "Updated on November 1, 2026") via `../parse.py` into `../parsed.json`, then embedded in `data.js`.

34 creatures parsed across Green Forest (9), Cloud Valley (10), Starlit Cave (11) and Special Creatures (4), matching both the source's own per-section counters and its title, "All 34 Creatures". Bush Bug has 4 listed areas; six rows (Pumpkin Terrier, Sprout Bird, Cotton Doggy, Peanut Bat, Ritoring, Mimic Jelly) had a "Read more" link on the source page and are flagged `truncated: true` in the data — their "How to Collect" text may be abbreviated and is marked with an asterisk on the page. Two Special Creatures (Gaga Bird, Honey Bear) are not harvested and carry a literal `"None"` material, taken verbatim from the source rather than left blank or guessed.

## Files

- `index.html` — the page
- `data.js` — the 34 creatures' region/area/time-of-day/material/how-to-collect data (also usable from Node via `module.exports`)
- `test.js` — known-answer tests, run with `node test.js`

## Caveat

Single source. Verify in game.
