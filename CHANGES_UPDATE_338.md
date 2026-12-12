# UPDATE 338 - QUICK ESTIMATE: plenty more questions

Only QUICK ESTIMATE changed (`server/arcade/games/pack-quickestimate.js`; `app.pack` differs from 337 in this one file). Scoring, timer, answer display and every other game are exactly as in 337.

## What is new
- **23 more kinds of sum**, each at Easy / Medium / Hard: squares, cubes, square roots, fractions of a number (3/8 of 2,400), big subtractions, "a + b - c" chains, "a x b + c", brackets "(a + b) x c", three-number products, averages, discounts (35% off $480), tips ($84 + 18% tip), time units (seconds in 7 hours), speed x time, circle area, % increase, "x is what % of y?", factorials, 1 + 2 + 3 + ... + n, powers of 2, five-number sums, a % of a % of a number, and divisions at every level (before only Hard had one).
- **About 110 real-world number questions** (the viewers estimate a fact): heights of mountains and towers (Everest, Petronas Towers, KL Tower, Mount Kinabalu ...), river and canal lengths, distances to the Moon and Sun, year lengths on other planets, the human body, piano / chess / Scrabble / Sudoku numbers, sports records, unit conversions (feet in a mile ...), alphabets, pi / e / sqrt 2. Each question shows its unit, e.g. "Height of Mount Everest (in metres)", and the end screen shows the answer with the unit ("8,849 metres"). Easy uses the well-known ones, Hard the harder ones. A question is not asked again before the others of its level were used.
- **Mix:** the three old kinds together, the 23 new sums and the real-world questions are dealt about 3 : 3 : 2, and the same new sum never comes twice in a row.
- **Two new switches** in Settings: "Other sums" and "Real-world number questions" (both on). The old Multiplication / Percentage / Adding-dividing switches work as before.
- **Typing estimates is more forgiving and more exact:** units no longer confuse the number ("110km" was read as 110 thousand, "300 metres" as 300 million - now 110 and 300), `5mil` and `2bn` work, and in a question about metres a lone `m` means metres, not million. `13.7k`, `1.2m`, `13,700` work as before.

## Files
Changed: `server/arcade/games/pack-quickestimate.js`. No new data file, no new dependencies, no new settings keys other than `useMore` and `useFacts` (saved settings keep working; both default to on).

## Checked
- 18,000 simulated rounds over Easy / Medium / Hard and every combination of the switches: no empty, NaN or zero answers; about 9,700 different questions came up.
- Scoring checked on a real-world round: exact answer 6 points, 2nd closest 3, 3rd 2, as before; ordinary chat ignored; metres / km / mil / k parsing as listed above.
- Not tried: a live TikTok session. The real-world answers are the commonly quoted figures (some are rounded, e.g. the Nile at 6,650 km); because the closest estimate wins, small differences in a source do not matter.
