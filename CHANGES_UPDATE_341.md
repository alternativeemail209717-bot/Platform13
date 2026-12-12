# UPDATE 341 - HOW FAR?: plenty more questions

Only HOW FAR? changed (`server/arcade/games/pack-howfar.js`). Scoring, timer, answer display and every other game are exactly as in 340 (YEAR GUESS keeps its 532 events from 339, NORTH TO SOUTH its new rounds from 340).

## What is new
- **Six kinds of question instead of one**: City to city (as before), ROUND TRIP (A -> B -> A, type the total there and back), a TRIP OVER THREE CITIES (A -> B -> C, type the total of the two legs), and how far a city is from the EQUATOR, the NORTH POLE or the SOUTH POLE. All are straight-line (great-circle) kilometres, the same maths as the old question.
- **A far bigger city pool**: besides the 157 big famous cities, about 6,000 more towns and cities from the CITYDLE city book (a name that exists twice in the same country is left out, so no city is ambiguous).
- **Two new switches in Settings**:
  - "Kind of question": All kinds (default), City to city only (as in 340), or any single kind.
  - "Cities": Big cities and many more towns (default; about 3 of 5 cities are big famous ones), Big famous cities only (157, as before), or Every city and town (harder).
- Easy / Medium / Hard and "Distances" still set how far apart the cities are (for the trips, how long each leg is). A city almost on the Equator is never asked about the Equator, and the same question does not come back for about 80 rounds.
- Typing works as before ("9500", "9,500 km", "9.5k"); scoring unchanged (closest 5 points, 2nd 3, 3rd 2, within 10 % 1, +1 exact - all editable).

## Files
Changed: `server/arcade/games/pack-howfar.js`. No new data file, no new dependencies; new settings keys `kind` and `pool`.

## Checked
- 1,296 simulated rounds over every kind x pool x difficulty x distance range: each answer was recomputed independently from the real coordinates and matched; no empty round; about 1,140 different questions came up. One full round scored end to end (exact answer 6 points, 20 % off 3 points, chat ignored).
- Not tried: a live TikTok session.
