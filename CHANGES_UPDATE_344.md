# UPDATE 344 - PEEKABOO: 25-second rounds and 221 more pictures; HISTORY RUSH and SCIENCE RUSH error fixed

Only PEEKABOO, HISTORY RUSH and SCIENCE RUSH changed. Every other game is exactly as in 343.

## 1. PEEKABOO
- **Every round is now 25 seconds** (was 40). The tiles are still spread over 85 % of the round, so all 36 tiles are open after about 22 s (one tile every 0.625 s). The host can still change the time in Settings (10 to 180 seconds).
- **221 more pictures: 982 in total** (was 761), and a **7th category, PEOPLE & JOBS** (astronaut, chef, firefighter, doctor, teacher, farmer, pilot, scientist, programmer, runner, surfer, yoga, gymnast, fencer, juggler, shrug, facepalm, pirate flag, rainbow flag ...). The category shows up by itself in Settings > Categories ("Category on: PEOPLE & JOBS") and can be switched off like the others.
- More in the old categories too: the three wise monkeys, service dog, champagne, tamale, cruise ship, cable-car gondola, take-off / landing, monorail, ATM, oil barrel, moon phases, glowing star, explosion, hot springs, accordion, banjo, pinata, softball, atom, biohazard, hourglass, stopwatch, film projector, pager, trident, yin yang, spades, clubs, mahjong, red envelope (ang pao), muted speaker, signal bars, wheelchair symbols, prayer beads, cowboy / nerd / zany / shushing / monocle / yawning / angel faces, and more.
- A picture or an answer name that is already in the game is never added twice (4 new ones that already existed were skipped). Every picture has alternative names; no alternative name belongs to two pictures (0 clashes).
- Only pictures that exist on Android 11 and newer were used. Flat colour shapes (red circle, blue heart ...) were left out on purpose because one open tile would give them away.

## 2. HISTORY RUSH and SCIENCE RUSH: the error is fixed
**What was wrong:** the 360 extra history questions (update 312) and the 451 extra science questions (update 311) were stored as plain text lines (`question|answer/answer`), but the game needs `{ q, a: [answers] }` for every question (the original 30 + 40 questions were converted, the new ones were not). Every time the game picked one of the new questions (about 92 % of the questions) the round could not be built: SCIENCE RUSH threw `Cannot read properties of undefined (reading '0')` and fell back to a periodic-table question, HISTORY RUSH had no question or answer to show or accept.

**Fix:** `historyrush-extra.js` and `sciencerush-extra.js` now convert every line to `{ q, a: [...] }` the same way the original list is converted. After the fix HISTORY RUSH has 390 questions and the science part of SCIENCE RUSH has 491 (plus the periodic-table part).

**Also cleaned up:** 10 questions whose answer was already in the question text (for example "Which tree produces maple syrup?" -> maple, "Which Brooke family ruled Sarawak ...?" -> Brooke, "What was the Soviet Union also called, abbreviated?" -> soviet union) were reworded so that typing a word from the question no longer wins.

## Files
Changed: `server/arcade/games/pack-peekaboo.js` (25 s), `server/arcade/games/peekaboo-data.js` (new pictures and category), `server/arcade/games/historyrush-extra.js`, `server/arcade/games/sciencerush-extra.js`.
No new dependencies, no new environment variables, no other game touched.

## Note about saved settings
If you saved your own time for PEEKABOO earlier (for example 40 s) under `app/data/` on a persistent disk, that saved value wins over the new default: set "Seconds per round" to 25 once in PEEKABOO's Settings.

## Checked
- 6,000 simulated PEEKABOO rounds: no invalid round, every one of the 982 pictures came up, a right answer always wins, a wrong one never does; all 36 tiles open before the 25 s are over.
- 3,000 simulated rounds each of HISTORY RUSH and SCIENCE RUSH: 0 failed rounds, every answer accepted, no wrong answer accepted, 389 and 650 different questions seen. The same test on the 343 code fails (the error above).
- The whole platform was started: "52 steps ok, 0 failed", all games mounted, and 25 live rounds of each of the three games over Socket.IO showed real questions / pictures with no error in the log.
- Not tried: a live TikTok session.
