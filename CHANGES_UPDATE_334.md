# UPDATE 334 - PEEKABOO now plays exactly like platform 11

Only the PEEKABOO game was touched (2 files). Every other game is exactly as in 333.

## What was wrong in 328 and is fixed now
- **The picture and the tile grid were never drawn.** The game was registered without its own screen (`renderer`), so the platform loaded the plain text screen instead of `public/games/peekaboo.js`. It is now wired to its own screen.
- **Tiles open like platform 11:** 2 open at the start, then one every (round seconds x 0.85 / closed tiles) seconds, never faster than one per 0.6 s, counted from the round's start. The host's "+15 s" and the Difficulty setting no longer change the speed (platform 11 had no difficulty for this game, so the round is exactly "Seconds per round", 40 by default).
- **Points like platform 11:** 5 with almost no tile open down to 1 with all open (both editable), rounded the same way; the first right viewer wins and ends the round, every tile then opens.
- **Answer matching like platform 11:** capitals, accents, spaces and punctuation do not matter (ICE CREAM = icecream = ice-cream), alternative names work (HEN, BUNNY ...), "the / a / an" is optional only at the start of the ANSWER.
- **Letter boxes like platform 11:** empty boxes with the word spaces; they never fill in. The answer is shown in the result window (when someone wins, and after a time-out if "Show the answer when nobody gets it" is on). Before, the boxes filled in and leaked the answer after a time-out even with that switch off.
- **Categories like platform 11:** a category is chosen first (a different one every round, never the same twice in a row), then a picture of it that has not been asked yet. New "Categories" section in Settings: switch each of the 5 categories on or off, order (Random / One after another) and "Change the category every N rounds". This replaces the single "Category" drop-down of 328.
- The extra "N letters" line under the boxes is gone (platform 11 did not have it).

## Unchanged
Same 229 pictures with the same alternative names, same web address (`/peekaboo/`), same HOME card, Autopilot entry, records and leaderboards. No new files, no new dependencies, no new environment variables.

## Files
Changed: `server/arcade/games/pack-peekaboo.js`, `server/arcade/public/games/peekaboo.js` (so `app.pack` differs from 333 in exactly these two files).

## Checked
- The real platform 13 game engine was started with the new game: the picture and covered tiles are sent, the answer is not in the screen data, tiles open at one per second (2 at the start), a wrong answer is wrong, the right answer (any capitals) wins 5 points, every tile opens and the boxes stay empty.
- Tile timeline and points were compared with platform 11's own code: same moment for every tile (first at 1 s, last at 34 s with the defaults) and the same points at 2, 10, 18, 30 and 36 tiles open (5, 4, 3, 2, 1).
- Category order tested: random (never the same twice), one after another, every 3 rounds, and only one category on.
- The page now loads `games/peekaboo.js` (before: `games/generic.js`).
- If you saved PEEKABOO settings on your server they are kept; the old "Category" choice is simply ignored and all 5 categories are on.
