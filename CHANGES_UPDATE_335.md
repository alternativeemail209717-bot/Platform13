# UPDATE 335 - PEEKABOO: many more pictures (229 -> 485)

Only PEEKABOO's picture list changed (`server/arcade/games/peekaboo-data.js`). Gameplay, settings and every other game are exactly as in 334.

## What was added
- **256 new pictures** in the same 5 categories, each with alternative names (BUNNY-style): animals 99 (was 63), food and drink 99 (was 53), vehicles and places 69 (was 29), nature and weather 53 (was 22), objects and sports 165 (was 62). Total 485.
- New examples: llama, gorilla, T-rex, lobster, waffle, bubble tea, bullet train, parachute, tornado, cherry blossom, backpack, skateboard, saxophone, chess pawn ...
- The 229 original platform 11 pictures are untouched (same emoji, same answers). The category rotation keeps working: a picture does not come back until every picture of its category has been asked, so rounds now go much longer before any repeat.
- A picture or an answer name that is already in the game is never added twice, and an alternative name never belongs to two pictures.

## Files
Changed: `server/arcade/games/peekaboo-data.js` (`app.pack` differs from 334 in this one file).

## Checked
- Original 229 pictures compared with platform 11: identical (HOT DOG's duplicate "hotdog" alternative was dropped - it already matches).
- Counts per category listed above; no repeated emoji and no repeated answer name.
- The game was started in the platform 13 engine and a round played through (same checks as 334).
