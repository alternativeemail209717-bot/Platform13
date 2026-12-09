# UPDATE 228 (includes UPDATE 227, 226 and 225)

## MATH FRENZY: picture questions, many more questions, and NO difficulty levels by default

### 1. No levels, no bias (the new default)
- **Difficulty** (Settings > Problems) now defaults to `🎲 Mixed - no levels`: every round draws a random level (easy / medium / hard / insane, same chance each), so easy and hard questions are mixed together. Fixed levels (Easy ... Insane) are still available in Settings or with the level button (🎲 / 🟢 / 🟡 / 🟠 / 🔴) at the top.
- **Question types** defaults to `Mixed - everything, equal chance`: every question family (classic sums, powers, percentages, algebra, number patterns, clock math, picture questions, brain-teasers ...) has exactly the SAME chance. The old weights (order-of-operations and number-theory 2.5x, add/sub 0.8x ...) and the separate "Number patterns instead of sums (%)" setting are gone; patterns are now just one more family.
- The settings key changed from `level` to `difficulty`, so an old saved level (e.g. "medium") does not hide the new default. Saved settings of other games are untouched.

### 2. PICTURE QUESTIONS (33 figure types, all drawn by the server as SVG on a white panel, readable on any background)
- **Shapes & angles:** rectangle / square area and perimeter, right triangle (hypotenuse, missing side, area, perimeter), angles in a triangle, isosceles triangle, angles on a straight line, angles around a point, parallel lines (corresponding / alternate / co-interior), trapezium, parallelogram, circle (π = 3), L-shape area / perimeter, staircase perimeter, 3-D box volume / surface area, stacks of cubes.
- **Counting figures:** squares in a grid, rectangles in a grid, triangles in a subdivided triangle, count the dots (one or two colours).
- **Charts & number pictures:** number line (find ?, distance), bar chart (sum, difference, total, average, range), pie chart, Venn diagram (total, only A / only B, neither, both), magic square, number pyramid, wheel puzzle, shape-equation puzzle (triangle + square + circle), grid rule, function table, thermometer (negative temperatures), balance scale.
- **Clocks:** read an analog clock and add time (type 21:18), angle between the clock hands.
- Settings > Question types has a new `Picture questions only` entry; `Geometry`, `Averages, series & charts`, `Number & letter patterns` and `Clock math` also include their matching pictures.
- Picture questions get extra seconds automatically (x1.2 to x2.1 of Seconds-per-round).

### 3. MORE QUESTIONS (no picture)
- **Ratio sharing**, **mental tricks** (x9, x99, x25, x11, x15, squares of numbers ending in 5, 1000 minus, halve-and-double, decimals), **binary <-> decimal**, **Roman numerals** (also Roman sums), **brain-teasers** (overlapping groups, two-dice outcomes, coin sequences, podiums, function machines, inequalities, exponent laws, counting digits, "all but N", rates, work rate, journey time, calendar days), **digit puzzles** (units digit of powers, units digit of a product, largest multiple below N, digit-sum counting, number + its reverse).
- New `Brain-teasers (ratio, binary, Roman, chance, tricks)` entry in Question types.

### Not changed
- Answers are still typed in chat; whole numbers except where the question says otherwise (time 12:35, fraction 3/4, letters BDACE, cents 3.50). Old links, saved records, autopilot setups and the other 82 games are untouched.
(`server/arcade/games/mathfrenzy.js`, `server/arcade/games/mathfrenzy-figures.js` (new), `server/arcade/public/games/mathfrenzy.js`, `server/arcade/public/arcade.css`)
