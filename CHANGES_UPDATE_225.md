# UPDATE 225

## TRIVIA RUSH - first answer only, 5 points for the first, 1 point for everyone else
- **Only each viewer's FIRST answer counts.** Once a viewer has sent an answer in a round (right or wrong), everything else that viewer types in that round is ignored: no changing the answer, no spamming other answers, no points, no line in the answer feed. The next round starts fresh for everybody. (Names are compared without capital letters, so `Bob` and `bob` are the same viewer.)
- **New scoring:** the **first viewer with the right answer gets 5 points**; **every other viewer who answers right in the same round gets 1 point each**. No speed bonus or streak bonus is added on top, so the points are exactly 5 and 1.
- **The round now runs until the timer ends** (it no longer stops after 3 winners), so every viewer with the right answer scores. The result window shows the first winner and the next ones with their points.
- **Settings > Scoring & fairness:** two new settings, "Points for the FIRST correct answer" (default 5) and "Points for every other correct answer" (default 1). The old "How many winners a round has", "Points for a win", speed-bonus and streak settings are not shown for Trivia Rush any more.
- Only Trivia Rush uses this. Every other game keeps its own scoring and still lets a viewer try again.
- The game card, the how-to window and the Autopilot hint now describe the new rules.
(`server/arcade/arcade-engine.js` - new `rushScoring` option, `server/arcade/arcade-page.js`, `server/arcade/games/pack-geo.js`, `public/index.html`, `server/autopilot/autopilot-config.js`)
