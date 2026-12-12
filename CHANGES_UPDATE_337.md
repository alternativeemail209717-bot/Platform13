# UPDATE 337 - SPOT THE DIFFERENCE: many more rounds, much harder

Only SPOT THE DIFFERENCE changed (`server/arcade/games/pack-spotdiff.js` and its screen file `server/arcade/public/games/spotdifference.js`). Scoring, hint timing, the settings screens and every other game are exactly as in 336.

## What is new
- **Six kinds of round** (before: always "one position is different"):
  - **1 difference** (classic).
  - **2 differences** and **3 differences** - viewers type ALL the numbers in one message, in any order: `3 11`, `3, 11` or `3 and 11`.
  - **Swapped tiles** - two tiles of row B traded places; type both positions.
  - **Two grids** - A and B become two grids side by side (12 / 20 / 30 tiles by difficulty); Hard grids have two differences.
  - **Row B backwards** - row B is printed in reverse, but each tile keeps the number of row A, so viewers must match them up the "wrong way round" (Hard: two differences).
- **60 look-alike families** (was 8): hearts, moon phases, clocks, coloured circles and squares, angry / sad / sleepy / sick faces, cats, bears, birds, bugs, planes, balls, drinks, hand signs, arrows, weather, books, medals ... and **80 very different emojis** (was 12) for Easy. Families are dealt from a shuffled deck, so none comes back before all 60 were used.
- **Harder Hard:** rows of 16-24 (was 16), only 2-3 kinds of look-alikes per row, and the odd tile is often a kind that is already in the row.
- **Fair time:** extra differences, grids, backwards rows and long rows automatically get more seconds (e.g. 2 differences = 1.35 x the round time, 3 = 1.7 x). Difficulty still scales time as before.
- **Mixed (default)** picks the kind by difficulty and never the same kind twice in a row: Easy = mostly classic (plus a few swaps / small grids), Medium = everything, Hard = mostly multi-difference rounds, grids and backwards rows.
- Hints work for several differences: 1st "1 in the first half, 1 in the second half" (or "All of them are in ..."), 2nd "They are in rows 1 and 3". At the end every different position lights up green.

## New settings (Settings -> Puzzle)
- **Round type:** Mixed (default) / 1 difference / 2 differences / 3 differences / Two swapped tiles / Two grids / Row B backwards.
- **Rounds get harder the longer the game runs** (off by default): every 8 rounds the difficulty goes up one step, until Hard.
- Emojis per row now goes up to 24 (was 20). Difficulty, How alike and the other settings are unchanged; saved settings keep working (new ones default to Mixed / off).

## Files
Changed: `server/arcade/games/pack-spotdiff.js`, `server/arcade/public/games/spotdifference.js` (`app.pack` differs from 336 in these two files only).

## Checked
- 3,780 simulated rounds over all difficulties, round types and "how alike" settings: row A and row B always differ in exactly the announced positions (swap rounds: exactly the two swapped tiles; backwards rows compared by their printed numbers), the right numbers win in any order and with `,` / `and` separators, a missing or extra number is wrong, ordinary chat is ignored, and the answer is never in the data sent to the screen. 0 failures.
- Hints and the end-of-round marks checked for 1, 2 and 3 differences, grids and backwards rows.
- The screen file was run on its own: numbered tiles, side-by-side grids, backwards numbering and several green marks draw correctly.
- Not tried in a real browser here: how the side-by-side grids (up to 5 x 6) look on your phone / TikTok screen. Worth a quick look in Test mode; if they feel cramped, set "Emojis per row" lower (grids use it as their size too).
