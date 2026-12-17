# UPDATE 349 - MINEDLE word length defaults

- **MINEDLE** plays a **random word length of 4-6 letters by default** (the "Random length each round" switch is ON and the range reads From 4 to 6 the moment Settings opens, before and after the server answers).
- When the host switches random length off, the **fixed length is 5 letters by default**. Before this update the fixed-length box showed the length of the round that was just played (4 or 6) instead of 5, and saving Settings then locked that length in by accident. MINEDLE now keeps the host's fixed length separately (`fixedLength`, default 5) from the length of the current round.
- A fixed length or a 4-6 range the host picks is still respected exactly as before.

Files changed: server/minedle/minedle-server.js, server/minedle/public/minedle-game.js, server/minedle/public/minedle-index.html.

## Also in 349 - TOWNDLE legend
- **TOWNDLE**: the default legend now looks exactly like CITYDLE's picture: the same 6 entries in 3 rows x 2 columns (✓ green; # yellow; # orange; # grey; ↗ direction; KM distance), same chip look, same title "What the colors, arrow and distance mean". It used to be 11 long entries in one column (it also listed the newest-row, list, score, starter and floating-window lines; those are gone from the default).
- Wording follows TOWNDLE's real rules: ✓ Right town; # Right state, Wrong town; # Neighbouring district, Wrong town (orange wins over "right state", exactly as the game colours it); # Wrong state, Wrong town; ↗ Direction toward the secret town; KM How far the guessed town from the secret town.
- A host who already saved legend settings keeps them. The colors are still linked to the TOWNDLE color settings.
File changed: public/shared/legend.js.

## Also in 349 - WORDLE word length
- **WORDLE** plays a **random word length of 4-7 letters by default** (was 4-6): the "Random length each round" switch is ON and the range reads From 4 to 7 as soon as Settings opens.
- When the host switches random length off, the **fixed length is 5 letters by default**. Same bug as MINEDLE fixed: the fixed-length box used to show the length of the round just played; WORDLE now keeps the host's fixed length separately (`fixedLength`, default 5).
- A fixed length or a range the host picks is respected as before. Word length panel and "N letters" badge stay hidden by default (unchanged from 348).
Files changed: server/wordle/wordle-server.js, server/wordle/public/wordle-game.js, server/wordle/public/wordle-index.html.

## Also in 349 - LINEDLE defaults
- **Word length**: random **4-7 letters by default** (was Fixed 5, range 4-8). The "Random length each round" switch is ON and the range reads 4 to 7 when Settings opens. When the host switches random off, the **fixed length is 5 letters** (kept separately as `fixedLength`, so it no longer shows the last round's length).
- **Starter word**: OFF by default (confirmed; a host's saved choice is kept).
- **Wave panel look** new defaults (a host who already saved a look keeps it; "Reset" goes back to these):
  - Pillars: width **10%**.
  - Horizontal letter lines: line thickness **0.25 px**.
  - Letters on the left side: letter strength **20%**, letter size **10 px**.
  - Light-blue wave (the secret word): line thickness **4 px**, dot size **7 px**.
  - White wave (the guess): line thickness **4 px**, dot size **7 px**.
  - The two wave sections have no "letter strength / letter size" controls of their own; the only letter strength / size settings are the ones under "Letters on the left side".
Files changed: server/linedle/linedle-server.js, server/linedle/public/linedle-game.js, server/linedle/public/linedle-index.html, server/shared/linedle-wave-store.js.

## Also in 349 - BETWEENDLE defaults
- **Word length**: random **4-15 letters by default** (was 4-12). The "Random length each round" switch is ON and the range reads 4 to 15 when Settings opens (the fixed row used to show first by mistake). When the host switches random off, the **fixed length is 5 letters** (kept separately as `fixedLength`, so it no longer shows the last round's length).
- **Card design**: "Stitched" is the default design (confirmed, unchanged).
- **Colors**: "Card color" = **#ADC5DB**, "Hidden-word card color" = **white** (#FFFFFF). "Border / accent color" = **white** (#FFFFFF). A host who already saved a card look keeps it; "Reset" returns to these defaults.
Files changed: server/betweendle/betweendle-server.js, server/betweendle/public/betweendle-game.js, server/betweendle/public/betweendle-index.html, server/shared/betweendle-settings-store.js.

## Also in 349 - NUMBER BLINDLE defaults and legend
- **Number length**: random **4-5 digits by default** (was 5-8). The "Random length each round" switch is ON and the range reads 4 to 5 when Settings opens. When the host switches random off, the **fixed length is 5 digits** (kept separately as `fixedLength`, so it no longer shows the last round's length).
- **Legend** now looks like the host's picture: title "What the colors mean", three "#" chips in 2 columns - green "Digit in correct position", yellow "Digit in wrong position" on the first row, red "Digit not in secret number" on the second. (It used to show "7" chips with long "Green — ..." sentences.) A host who already saved legend settings keeps them; the chip colors stay linked to the game's color settings.
Files changed: server/numberblindle/numberblindle-server.js, server/numberblindle/public/numberblindle-game.js, server/numberblindle/public/numberblindle-index.html, public/shared/legend.js.

## Also in 349 - COLORDLE and COLORBLINDLE keyboard arrangement
- The on-screen keyboard keys are **arranged by color every round**, like the host's example picture. **Every color is split across BOTH rows** (about half of its letters on the top row, the rest on the bottom row) and each row reads left to right: **red, yellow, blue, purple** (red is always at the far left of both rows). Both rows always hold 13 keys; a color with an odd number of letters gives its extra key to the top row, then the bottom row, then the top row again, and so on (as in the example).
- Inside each color the letters keep the server's shuffled order, so every round gives a different arrangement (not the same keys in the same places).
- **Nothing else about the keyboard changed**: the same keys, sizes, colors, shades, fonts, spacing and look. Only the position of the keys moves.
- Before a round starts, or when the host switches "Auto-color keyboard keys" off, the keys stay in plain A-Z order (grouping by color would give the colors away while the keys are plain).
- To change the left-to-right color order later, edit `KEY_COLOR_ORDER` near the top of the keyboard code in each game's page script.
Files changed: server/colordle/public/colordle-game.js, server/colorblindle/public/colorblindle-game.js.

## Also in 349 - COLORDLE and COLORBLINDLE legend forced hidden (one time)
- Both games already started with the legend hidden (update 348), but a host who had saved the legend as "shown" kept seeing it. This update **forces the legend hidden once** for COLORDLE and COLORBLINDLE:
  - **Server**: the first start after this update switches the saved legend of these two games to hidden and leaves a small marker file (`data/legend-force-hide-349.json`) so it never runs again.
  - **Browser**: each browser (host panel, OBS, viewers) does the same once for its own remembered copy.
- After that the host's choice is respected again: switching "Show the legend" on stays on, also after restarts. Other games are not touched. All other legend settings (position, texts, colors...) are kept.
Files changed: server/shared/legend-hub.js, public/shared/legend.js.
