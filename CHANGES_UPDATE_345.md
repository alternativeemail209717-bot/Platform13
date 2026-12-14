# UPDATE 345 - one LANGUAGE button and one DIFFICULTY button on the top toolbar of every game that has them

The host can now pick the language or the difficulty level straight from the top toolbar, without opening Settings. Same choices as in Settings, applied at once.

## What every game now has
- **Difficulty button** (shows the current level as a colour icon, tap to choose Easy / Medium / Hard ...) in every game that has difficulty levels.
- **Language button** (shows EN / MS / ID / MIX, tap to choose English, Bahasa Melayu, Bahasa Indonesia or a mix) in every game that has a language other than English.

Most games already had these buttons from updates 317 and 318 (all arcade games, the Wordle-style games, TWISTLE, SUDOKU, MEMORY, BLOSSOM and the puzzle games with their own level button). A check of all 96 game pages found three games that still needed them, and they now have them:

| Game | Difficulty button | Language button |
|---|---|---|
| LUDO LETTERS | Easy / Medium / Hard / Mixed | English, Melayu, Indonesian and the mixes |
| FINDLE | Easy / Medium / Hard | English, Melayu, Indonesian and the mixes |
| TEAM ARENA | shown for the games that have a Difficulty option (tug of war, territory, relay, boss, rumble, findle, sudoku); hidden for the others | always shown (every word game uses it) |

The other games have no language and no difficulty setting (HANGMAN, WORD SHUFFLE, PEEKABOO, FLAGLE, TRAVLE, CONTEXTO, THIS OR THAT, MEMORY LANE, NUMBERBLINDLE); BOXDLE and CROSSDLE already have their language button.

## How it behaves
- LUDO and FINDLE: picking a choice does the same thing as changing it in Settings (applied at once, counts for the next word / puzzle).
- TEAM ARENA: like in Settings, a difficulty change counts from the next game. The language is the global "Word language".
- The button is hidden in TEAM ARENA's autopilot (viewer) mode, like Settings.
- Escape, a tap outside or a window resize closes the menu. Works on phone width.

## Files
New: `public/shared/toolbar-choice.js` (one shared button + menu, used by the three games above).
Changed: `server/ludo/public/index.html`, `server/findle/findle-public/findle-host.html`, `server/teamarena/public/index.html`, `server/teamarena/public/arena.js`.
No other game touched, no new dependencies, no new environment variables.

## Checked
- A browser test of all 96 game pages found the three games above (and that the others already have their buttons).
- LUDO, FINDLE and TEAM ARENA in a real browser at 1100 px and 390 px: both buttons appear, the menus list the right choices with the current one marked, picking one changes the button and the setting, no page overflow.
- The existing buttons in RIDDLE NIGHT, WORDLE, MATH FRENZY and TWISTLE still open their menus.
- Not tried: a live TikTok session.
