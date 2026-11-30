# CRAFT platform (compact deploy build of UPDATE_183)

Same 6-file layout as before: `package.json`, `start.js`, `app.pack` (the whole platform, 100 games), `.env.example`, `.gitignore`, `README.md`.

## Deploy (Render)
1. Upload these files to GitHub (replace the previous files).
2. Render: Build Command `npm install`, Start Command `npm start`. Environment variables are unchanged.
3. First start prints `[launcher] unpacked 481 files`, `[TEAMARENA] Mounted ... 36 formats`, `[HANGMAN] Mounted ...` and 66 `[...] Mounted at /<game>` lines. Saved settings under `app/data/` are never overwritten.

## What's new in 183
- **One display size on every Android phone (HONOR X9D / X9B / 600S and others).** A shared `device-fit.js` (loaded first on every game, the HOME page and the shell) gives every phone the same layout: same proportions whatever the screen shape or Android "Display size", and the same compact / roomy layout mode in every game. One viewport tag everywhere (no pinch-zoom or shrink-to-fit), and the shell no longer changes scale 1.5 s late. Landscape, tablets and computers are unchanged; if a browser ignores the fixed width the old behaviour comes back by itself.
  Host tools (add to the address once): `?fitdebug=1` shows a small size read-out on the phone, `?fitw=400` forces the layout width (smaller = bigger game), `?fitw=auto` resets, `?fit=off` / `?fit=on` switch it off / on. Use the in-game full-screen button and keep Chrome's "Desktop site" OFF for the most consistent result. Details: `CHANGES_UPDATE_183.md`.

## Still included from 182
- **Riddle Night: 326 riddles, now also in Bahasa Melayu (Malaysia).** 197 English riddles (was 55) and 129 new Malay riddles (Malaysian food, places, folk tales, traditions, word play and logic). No two riddles share an answer, nothing repeats until the whole bank has been used, and three challenge tiers (fair / tricky / hard) follow the Difficulty setting. New **Riddle language** setting: English / Bahasa Melayu / Both. Malay answers accept *-lah* and *seekor / si / sebuah*. Details: `CHANGES_UPDATE_182.md`.

## Still included from 181
- **Simon Chat: 18 question types.** After the pads flash, the game asks something about the pattern - type it backwards, only the last 3, which colour flashed most, how many times red flashed, which colour never flashed... Patterns are never trivial and never repeat; new **Question types** setting (Mixed / Questions only / Plain). Details: `CHANGES_UPDATE_181.md`.

## Still included from 180
- Speed Typer: 319 unique phrases (see `CHANGES_UPDATE_180.md`).

## (older) What's new in 180
- **Speed Typer: 319 unique phrases** (was 39) - tongue twisters, sayings, fun facts, tricky spellings, numbers, pangrams, palindromes and live-chat lines. No duplicates or near-copies, mostly 6-12 words, apostrophes no longer matter. Details: `CHANGES_UPDATE_180.md`.

## Still included from 179
- **Math Frenzy: many more questions and operations.** 17 question families (about 135 question shapes) instead of just + - x /: powers, roots and factorials, percentages and fractions, brackets / order of operations, missing numbers and algebra, number theory and counting (primes, HCF, LCM, remainders), geometry, negative numbers, averages and series, and word problems - plus 22 number-pattern types. Every family scales over Easy / Medium / Hard / Insane, answers are always whole numbers, and the new **Question types** setting lets the host pick one family or Mixed. Default round time for new installs is 25 s. Details: `CHANGES_UPDATE_179.md`.

## Still included from 178
- **Odd One Out: 283 hand-made questions, no overlapping words, three challenge tiers (fair / tricky / hard) that follow the Difficulty setting, and the answer window now explains why the word is the intruder.** Details: `CHANGES_UPDATE_178.md`.

## Still included from 177 (175 build + Hangman improvements from the 176 package)
- **Rope fixed**: the rope hangs straight down from the beam onto the head of the figure, in Hangman and in the Team Arena "Hangman Showdown" format.
- **48 new Hangman categories, 3,332 new answers**, and **no overlap**: an answer lives in exactly one category (160 playable categories, 0 shared answers). Host-made "My Puzzles" are untouched.
- **Emoji Decoder**: 388 new / rebuilt puzzles in 14 categories - emojis that make sense but never give the answer away (think-sideways style). Details in `CHANGES_UPDATE_178.md`.
- **Missing Vowels**: 45 new categories / 1,687 new words, no answer repeated under two categories, never a one-letter giveaway.
- Everything from 175 is kept: rebuilt Customize section for Hangman and the 66 arcade games, real Odd One Out difficulty, and the browser-tested host buttons / Team Arena host panel / result windows.

Details: `CHANGES_UPDATE_179.md` and `CHANGES_UPDATE_178.md` (in `app/` after the first start).
