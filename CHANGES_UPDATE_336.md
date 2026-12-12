# UPDATE 336 - PEEKABOO: even more pictures (485 -> 761) and a 6th category

Only PEEKABOO's picture list changed (`server/arcade/games/peekaboo-data.js`). Gameplay, scoring, settings screens and every other game are exactly as in 335.

## What was added
- **276 more pictures**, each with alternative names. Total 761 (platform 11 had 229).
- **New category BODY & CHARACTERS (90 pictures):** eyes, ear, tooth, brain, skull, ghost, alien, robot, clown, wizard, fairy, vampire, mermaid, ninja, princess, hand signs (thumbs up, clap, peace, handshake ...), faces (heart eyes, crying, mind blown ...).
- More in the old categories - animals 118 (was 99), food and drink 123 (was 99), vehicles and places 101 (was 69), nature and weather 68 (was 53), objects and sports 261 (was 165): e.g. jellyfish, feather, ramen, chopsticks, fondue, tuk-tuk, pickup truck, temple, lotus, coral, bubbles, magic wand, crystal ball, boomerang, curling stone, ballet shoes.
- The new category shows up by itself in Settings -> Categories ("Category on: BODY & CHARACTERS", on by default); it can be switched off like the others.
- Pictures that look too much like one already in the game (moon / earth variants, front-view trains and cars, colour-only book variants) and anything not suitable for a family stream were left out. A picture or answer name already in the game is never added twice, and an alternative name never belongs to two pictures (checked: 0 clashes).

## Files
Changed: `server/arcade/games/peekaboo-data.js` (`app.pack` differs from 335 in this one file).

## Checked
- The 229 platform 11 pictures and the 256 from 335 are unchanged.
- Counts per category as listed; 761 pictures, no repeated emoji, no clashing answer names.
- The game was started in the platform 13 engine and a round played through (picture covered, tiles open, wrong answer wrong, right answer wins 5 points).
