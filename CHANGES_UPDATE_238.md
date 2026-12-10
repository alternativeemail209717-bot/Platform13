# UPDATE 238 (includes UPDATE 237 and earlier)

## SIMON CHAT
- **Glowing outlines:** while a coloured box flashes, its outline now lights up in that box's own colour (bright ring plus a soft halo), so the flash is easier to see on stream.
- **Flashes per round (host setting):** Settings > Pattern > "Flashes per round (pattern length)". Pick **4 to 20 flashes** for every round, or leave it on "Grows every few rounds" (the old behaviour, still controlled by "Pattern length in round 1", "gets 1 longer every" and "Longest pattern").
- Patterns of 10+ flashes get a few extra seconds to type (1.5 s per flash above 9), so a 20-flash round is still fair.
- Code: `server/arcade/games/simonchat.js` (new setting `fixedLen`) and the end of `server/arcade/public/arcade.css`.
