# UPDATE 226 (includes UPDATE 225)

## 1. GEO DETECTIVE = COUNTRY DETECTIVE + MYSTERY CITY (one game)
- The two clue games are now **one game: 🕵️ GEO DETECTIVE**. Every round is a **mystery country or a mystery city**; the card on the screen says which ("Mystery country" / "Mystery city" with a 🌍 / 🏙️ tag).
- Same play as before: clues appear one by one (continent, size / position, country or capital letter, name length...), 50 seconds, and the earlier you name it, the more points you get. Countries accept the same alternative names as before.
- **New setting "Mystery type"** (Settings > Puzzle): `Mixed - countries and cities` (default, about half and half), `Countries only` or `Cities only`. "Continent" now applies to the country rounds and "Cities" (famous / all) to the city rounds.
- The Home page, Autopilot list, Customize, Records and the stage page show ONE card now (Geo Detective) instead of two.

## 2. WORD CLASH = WORD BOMB + ALPHABET CATEGORY (one game)
- The two free-for-all word games are now **one game: 💣 WORD CLASH**. Every round is either **letters inside** ("type real words that contain ING") or **letter + category** ("name ANIMALS that start with B").
- Same rules as before: every answer can be claimed once, the viewer with the most answers wins the round and the round points. In letters-inside rounds words of 7+ letters score double; category rounds end early if every answer was found.
- **New setting "Round type"** (Settings > Puzzle): `Mixed` (default, about half and half), `Letters inside only` or `Letter + category only`. Language and "Shortest word" apply to the letters-inside rounds, "Category" to the category rounds.

## Old links and saved settings keep working
- The old web addresses `/countrydetective/`, `/mysterycity/`, `/wordbomb/` and `/alphabetcategory/` now forward to `/geodetective/` and `/wordclash/` (query strings kept), so saved OBS / TikTok LIVE Studio browser sources do not break.
- A saved Autopilot setup that lists the old games is carried over to the merged games (enabled / minutes / rounds / weight / notes).
- Game count: 100 -> 98 games.
(`server/arcade/games/pack-geo.js`, `pack-words.js`, `server/arcade/arcade-mount.js`, `server/autopilot/autopilot-config.js`, home / engagement / customize / records / theme / sync lists, `public/index.html`, `public/home.js`)
