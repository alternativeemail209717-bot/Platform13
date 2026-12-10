# UPDATE 234 (includes UPDATE 233 and earlier)

## MEMORY: board lifted so the TikTok comments do not cover the bottom row
- The tile board is moved up a little (28 px of extra space is kept under it, 18 px on short screens), so during a LIVE session the lowest row of tiles stays clear of the TikTok comment section.
- Only the board moves. Scoreboard, host console and every other game are unchanged.
- To adjust: change `--memory-lift` at the end of `server/memory/public/memory-platform.css` (bigger = board higher; `0px` = old position).
