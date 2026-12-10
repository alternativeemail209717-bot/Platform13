# UPDATE 239 (includes UPDATE 238 and earlier)

## SIMON CHAT: 20 more question types (37 in all, plus the plain "type the pattern" round)
After the colours flash, the game asks something about the pattern. New questions:
- **Parts of the pattern:** first 2, last 2, first 3 backwards, last 3 backwards, last colour then first colour, every 3rd flash, odd flashes backwards, first half, second half.
- **Each colour once:** type each colour only once, in the order it first flashed.
- **Counting:** how many DIFFERENT colours flashed; how many flashes in total.
- **Which colour?** the one exactly in the middle; the one that flashed exactly twice; the one that flashed twice in a row; the one right AFTER the first <colour>; the one right BEFORE the last <colour>; the first to flash a second time.
- **YES / NO** (new answer type): "Were the first and the last colour the same?" and "Did <colour> flash more than once?" (answers: yes / y / no / n).
- Questions only appear when the pattern is long enough and suits them (for example "middle colour" needs an odd length, "first half" an even length), and they are dealt from a shuffled bag so none repeats until all have been asked.
- Settings > Pattern > Question types still chooses Mixed / Questions only / Plain pattern only; its label now shows the number of question types.
- Code: `server/arcade/games/simonchat.js`, one line in `server/arcade/public/games/simonchat.js`.
