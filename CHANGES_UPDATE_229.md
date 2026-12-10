# UPDATE 229 (includes UPDATE 228 and earlier)

## SURVEY SAYS: 290 new questions (31 -> 321)
- New banks `server/arcade/games/survey-extra-1/2/3.js`: food and drink, home and household, daily life, school and work, animals, travel and places, festivals (Hari Raya, Chinese New Year, Deepavali, Merdeka ...), entertainment, apps and brands (Shopee, Lazada, Grab ...), money, feelings, habits, kids and family.
- Every question has up to 8 board answers, each with several accepted spellings / alternative names (e.g. "ice cream / gelato", "tv / television").
- Questions are now dealt from a shuffled deck: none repeats until all 321 have been asked.
- The answer matcher is more forgiving: capitals, "the / a / an", plural <-> singular ("fry" = "fries"), spaces and hyphens are ignored, and 2-letter answers such as "TV" now count (they used to be ignored).

## NAME IT
1. **Round recap with every viewer's words.** When a round ends, the result window lists each viewer with the number of words they found and the words themselves (most words first, with medals), the total found, and a few answers nobody found. The same list stays on the stage after the window closes. The result window now stays 15 s by default (was 6 s; changeable in Settings > Round timing).
2. **Valid answers are properly accepted.**
   - New data layer `nameit-data.js` + `nameit-extra-1/2.js`: thousands of missing valid answers added (many obvious ones were missing: DOG and CAT in ANIMALS, RED in COLORS ...). In a check of 549 obvious answers across 21 categories, 0 are missing now (about 15% were before). 15,864 answers in total across 89 categories.
   - Alternative names: USA / US / America, UK / Britain, UAE, Korea, Holland, Burma, Ivory Coast, RM / MYR for Ringgit, USD, GBP, KL, NYC, Spiderman / Spider-Man, T-Rex ...
   - Typed answers are forgiven for capitals, "the", spaces, hyphens, accents, plural <-> singular (including mice, geese, wolves, teeth ...) and a one-letter typo on words of 7+ letters when only one answer fits.
   - Wrong entries removed: e.g. MIDNIGHT, MYSTERY, SANDCASTLE, ROLLER COASTER from HOUSEHOLD OBJECTS; DRAGON and UNICORN from ANIMALS; unusable historical entries from CURRENCIES.
   - "Taken" messages now say who got the word first.

Files: `server/arcade/games/{pack-geo,nameit,nameit-data,nameit-extra-1,nameit-extra-2,textmatch,survey-extra,survey-extra-1,survey-extra-2,survey-extra-3}.js`, `server/arcade/{arcade-page.js,public/arcade.js,public/arcade.css,public/games/nameit.js}`. The other games and saved settings are untouched.
