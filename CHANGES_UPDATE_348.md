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
- **SHAPEDLE**: random 4-6 letters by default (fixed length defaults to 5); starter word off; every symbol set ticked (including Audience profile pictures); "One set per round"; "Use ticked pictures automatically" and "Use ticked pictures first in every round" unticked. Each round now uses exactly ONE full set: sets are never topped up from other sets, audience profile pictures are only ever used with other audience pictures (a set, or the audience set, that has fewer symbols than the word has different letters is skipped that round), and the Settings preview no longer mixes them.
- **COMPARABLE**: random 4-6 letters by default (fixed length defaults to 5); word length panel and the "N letters" badge hidden; starter word off.
  - **Full screen fix**: the blue / orange round tiles, the signs between them and the arrows inside them used to shift slightly to the left after entering full screen (they were drawn from a size measured before the full-screen layout settled). They are now positioned from where the letter tiles really are on screen and re-aligned after every redraw, resize and full-screen change (also a few times while the full-screen layout settles), so the symbol row sits exactly above the letters in and out of full screen.
  - **Legend**: all 10 entries in 5 rows x 2 columns, exactly as in the host's picture (green / grey / blue / orange chips show "#", then < > = and the three arrows inside a blue tile), shown directly below the floating message window and directly above the keyboard. A host who already saved legend settings keeps them.
- **FIXLE**: random 4-15 letters by default (host can change it); word length panel and the word length badge hidden; legend hidden by default; the guess tiles (rows) are slightly larger (about 80% of the original size instead of 65%).
- **CITYDLE**: the legend now shows exactly the 6 entries of the host's picture in 3 rows x 2 columns (✓ Right city; # Right country, Wrong city; # Right continent, Wrong country; # Wrong continent, Wrong country; ↗ Direction toward the secret city; KM How far the guessed city from the secret city). A host who already saved legend settings keeps them.
