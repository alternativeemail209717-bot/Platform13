# UPDATE 348 - new defaults for FLAGLE, BLINDLE, ORACLE, STRUCTLE, FINDLE, CROSSDLE, TWISTLE

- **FLAGLE**: every round is 30 seconds; the flag is fully clear when the countdown reaches 10 seconds left (host can still change both in Settings).
- **BLINDLE, ORACLE, STRUCTLE, TWISTLE**: the game now plays a random word length of 4-6 letters by default. If the host switches random length off, the fixed length defaults to 5 letters. Host can change either.
- **TWISTLE**: the legend panel is hidden by default (host can turn it on in the legend settings).
- **FINDLE**: difficulty defaults to Hard. The dashed letter-length strip now sits above the puzzle box (between the theme line and the box) instead of below it, so it never meets the floating message window.
- **CROSSDLE**: default word length is 5 letters (unchanged, confirmed). New "▶ Start" button on the top toolbar begins the game; it hides while a round is running.

Files changed: server/flagle.js, public/flagle/app.js, server/{blindle,oracle,structle}/*-server.js + public game js, server/twistle/twistle.js, public/twistle/app.js, public/shared/legend.js, server/findle/findle-server.cjs + findle-public (host, display, render), public/crossdle (index.html, app.js, style.css).

## Added later in 348
- **COLORBLINDLE, COLORDLE**: random 4-6 letters by default (fixed length defaults to 5), legend hidden by default, starter word OFF by default (host can switch each on).
- **TEXTLE**: random 4-15 letters by default (already so); the word length panel is now hidden by default (the "N letters" badge was already hidden).
- **RANGEDLE, CODEDLE, FORBACKLE**: random 4-6 letters by default (fixed length defaults to 5). RANGEDLE and CODEDLE: word length panel hidden by default. CODEDLE: starter word off by default.
- RANGEDLE and CODEDLE: the "N letters" toolbar badge is hidden too.
- **SHIFTLE, WORDLE**: random 4-6 letters by default (fixed length defaults to 5; the host can still pick up to 7+ in the range). Word length panel and the "N letters" toolbar badge hidden by default.
- **MINEDLE**: random 4-6 letters by default (fixed length defaults to 5); starter word off (unchanged); Strict fit now ON by default.
- **EXPANDLE**: legend hidden by default (host can switch it on).
