# UPDATE 237 (includes UPDATE 236 and earlier)

## CIPHER CRACK
- **Bigger round instruction:** the line that explains the round is now larger, in normal sentence case (not tiny capitals) and fully opaque, so it is easy to read on a phone and on a stream. It also explains the step to take ("Move each one 3 back to decode").
- **A-Z keyboard:** 26 keys in two even rows of 13 (A-M, N-Z). Letters of the coded word light up so viewers can count shifts; under the keys the number cipher shows A=1 ... Z=26 and the vowel cipher shows A=1 E=2 I=3 O=4 U=5. When the round ends the letters of the answer turn green.
- **More questions - 8 cipher types instead of 2** (Settings > Cipher; Mixed plays all of them):
  - Caesar shift forward (existing) and **Caesar shift backward** (new)
  - **ROT13** (new)
  - Alphabet flip A<->Z (existing)
  - **Letter numbers** A=1 ... Z=26 (new)
  - **Number vowels** A=1 E=2 I=3 O=4 U=5 (new)
  - **Zig-zag split**: odd letters first, then even letters (new)
  - **Backwards + shifted** two-step code (new, hard)
- **No repeated words:** the last 400 answers are skipped, so the same word does not come back soon (words still come from the 89 Word Shuffle categories, about 7,000 words).
- Code: `server/arcade/games/pack-words.js` (Cipher Crack), `server/arcade/public/games/generic.js` (keyboard + label class), `server/arcade/public/arcade.css` (end of file).
