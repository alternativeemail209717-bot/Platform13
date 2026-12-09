# UPDATE 227 (includes UPDATE 226 and 225)

Three groups of games are now ONE game each. Game count: 98 -> 83 games.

## 1. SCIENCE RUSH = SCIENCE RUSH + ELEMENT RUSH (one game: 🔬 SCIENCE RUSH)
- Every round is a **science question** (biology, chemistry, physics, space) **or a periodic-table question** (symbol -> name, name -> symbol, atomic number -> name).
- **New setting "Round type"** (Settings > Puzzle): `Mixed` (default), `Science questions only` or `Periodic table only`. "Periodic table question style" keeps the old Element Rush choices.
- Hint letters still appear as time runs down in the science rounds.

## 2. MATH FRENZY = MATH FRENZY + PATTERN MASTER + CONVERT IT + TIME WARP + PERCENT POWER + FRACTION FUN + PRIME TIME + ORDER IT + MAKE CHANGE (one game: ➕ MATH FRENZY)
- Math Frenzy keeps everything it had and gets the missing question types. **Settings > Question types** has new entries (all included in `Mixed - everything`):
  - **Unit conversion & temperature** (Convert It: km -> m, hours -> minutes, °C <-> °F)
  - **Clock math (24-hour time)** (Time Warp: "10:40 + 5 h 30 min", "how many minutes from ... to ...")
  - **Fractions (add, multiply, simplify)** (Fraction Fun: type 3/4 or 0.75)
  - **Find the prime number** (Prime Time: four numbers, one is prime)
  - **Order numbers smallest -> biggest** (Order It: type the letters, e.g. BDACE)
  - **Shopping & change (cents)** (Make Change: type 3.50)
- **Pattern Master**: the number patterns (22 kinds) were already in Math Frenzy; letter patterns (A, C, E, G, ?) are now mixed in too. **Percent Power**: percentages were already there; "discount - what is the new price?" questions were added.
- Most answers are still whole numbers; only the question types above ask for a fraction, a time, letters or cents - the question and the hint line under it say exactly what to type. Normal chat is ignored for those types, a wrong answer shows as a wrong guess.
- Questions that need more thinking (fractions, clock math, ordering, change) automatically get more seconds than the Seconds-per-round setting.

## 3. WORD WORKOUT = SPELL CHECK + TYPO HUNTER + MISSING PIECE + RIGHT WORD + OPPOSITES + SYNONYM RUSH + MIRROR WORDS (one new game: 🏋️ WORD WORKOUT)
- Every round is one of the seven short word challenges: fix the spelling, find the wrongly spelled word of four, find what is missing from a set (numbers / letters / months), pick the right look-alike word (their / there / they're), type the opposite, type a synonym, or read a word written backwards.
- **New setting "Challenge"** (Settings > Puzzle): `Mixed - all seven` (default) or one challenge only. "Category", "Shortest word" and "Longest word" apply to the Mirror Words rounds; Difficulty applies to Right Word, Opposites, Synonyms and Missing Piece.
- Hint letters appear as time runs down in the rounds where a word is asked (opposites, synonyms, mirror words).
- FRACTION FUN was in your list twice (the math list and the word list): it is part of MATH FRENZY (fractions are maths).

## Old links and saved settings keep working
- The old web addresses (/elementrush/, /patternmaster/, /convertit/, /timewarp/, /percentpower/, /fractionfun/, /primetime/, /orderit/, /makechange/, /spellcheck/, /typohunter/, /missingpiece/, /rightword/, /opposites/, /synonymrush/, /mirrorwords/) forward to /sciencerush/, /mathfrenzy/ and /wordworkout/ (query strings kept), so saved OBS / TikTok LIVE Studio browser sources do not break.
- A saved Autopilot setup that lists the old games is carried over to the merged games (enabled / minutes / rounds / weight / notes). If it lists several old games of one group, the merged game's own entry wins, otherwise the first old entry is used.
- The merged games keep the saved settings of Science Rush and Math Frenzy; Word Workout starts with default settings.
- The Home page, Autopilot list, Customize, Records and the stage page show ONE card per merged game.
(`server/arcade/games/pack-extra.js`, `mathfrenzy.js`, `pack-math.js`, `pack-words.js`, `pack-geo.js`, `_util.js` (new `mergedAnswerGame` helper), `server/arcade/arcade-mount.js`, `server/autopilot/autopilot-config.js`, home / engagement / customize / records / theme / sync lists, `public/index.html`, `public/home.js`, `public/home-views.js`)
