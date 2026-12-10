# UPDATE 241 (includes UPDATE 240 and earlier)

## SIMON CHAT
- The default time per round is now **40 seconds** (was 20). It is the time to type the pattern after the flashing ends; the host can still change it in Settings > Round timing (8 to 120 seconds). A host setup that was already saved keeps its saved value.

## CIPHER CRACK
- The A-Z keyboard (2 rows of 13) now sits **directly under the round timer** at the top of the play area; the instruction, the coded word and the answer boxes are centred below it.
- Code: `server/arcade/games/simonchat.js`, `server/arcade/public/games/generic.js`, end of `server/arcade/public/arcade.css`.
