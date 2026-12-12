# UPDATE 340 - NORTH TO SOUTH: plenty more rounds

Only NORTH TO SOUTH changed (`server/arcade/games/pack-northsouth.js`). Scoring, timer, hint, answer display and every other game are exactly as in 339 (YEAR GUESS keeps its 532 events from 339).

## What is new
- **Five kinds of round instead of two**: NORTH to SOUTH, SOUTH to NORTH, WEST to EAST, EAST to WEST, and a new one: sort from CLOSEST to FURTHEST FROM THE EQUATOR. The hint names the first city of whichever order is asked, and the end screen shows each city's degrees (for example "Quito (0° S)").
- **A far bigger city pool**: besides the 157 big famous cities, about 6,000 more towns and cities from the CITYDLE city book. A town whose name exists twice in the same country is left out, so no city is ever ambiguous.
- **Two new switches in Settings**:
  - "Kind of round": All kinds (default), North->South and West->East only (as in 338), or any single kind.
  - "Cities": Big cities and many more towns (default; about 3 of 5 cities are big famous ones), Big famous cities only (157, as before), or Every city and town (harder).
- Easy / Medium / Hard, "Cities to sort" (3-6) and the no-repeat rule (the same set does not return for about 60 rounds) work as before.
- Saved settings keep working: an old saved "North<->South and West<->East" choice now plays all five kinds; pick "North->South and West->East only" to get the old behaviour.

## Files
Changed: `server/arcade/games/pack-northsouth.js`. No new data file, no new dependencies; new settings keys `pool` and the extra values of `axis`.

## Checked
- 4,725 simulated rounds over every kind x pool x difficulty x 3 / 4 / 6 cities: the right order was recomputed independently from the real coordinates every time and matched; no empty round and no ambiguous city name; every round had a different set of cities (about 4,950 different cities came up).
- Not tried: a live TikTok session.
