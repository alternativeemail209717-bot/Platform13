# UPDATE 240 (includes UPDATE 239 and earlier)

## CIPHER CRACK: 7 more cipher types (15 in all)
Settings > Cipher: "Mixed" plays all of them, or pick one.
- **Morse code** - dots and dashes, letters separated by "/"; the A-Z keyboard shows the Morse of every letter.
- **NATO alphabet** - words like LIMA ALPHA PAPA ... : take the first letter of each word.
- **Neighbour swap** - letters 1+2, 3+4, 5+6 ... swapped places.
- **Pig Latin** - first letter moved to the end plus AY.
- **Growing shift** - the 1st letter moved 1, the 2nd moved 2, the 3rd moved 3 ...
- **Vowel rotation** - every vowel became the next vowel (A to E to I to O to U to A).
- **Reverse numbers** - Z=1, Y=2 ... A=26 (the keyboard shows these numbers).
Still included: Caesar forward / backward, ROT13, alphabet flip, letter numbers, number vowels, zig-zag, backwards + shifted.
Words still never repeat soon (last 400 skipped) and come from the 89 Word Shuffle categories.
Code: `server/arcade/games/pack-words.js` (Cipher Crack), small additions in `server/arcade/public/games/generic.js` and `arcade.css`.
