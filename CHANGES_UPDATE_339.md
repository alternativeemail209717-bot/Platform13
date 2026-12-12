# UPDATE 339 - YEAR GUESS: plenty more events

Only YEAR GUESS changed. Scoring, timer, answer display and every other game are exactly as in 338.

## What is new
- **463 new events (532 in total, was 69).** Easy (events from 1700 on), Medium (from 1400 on) and Hard (all) all have far more to draw from, and no event comes back until every event of the chosen topic and difficulty has been asked.
- **Five topics**: World history & politics, Malaysia & Southeast Asia, Science / inventions & space, Sports, Culture / entertainment & technology.
- **New setting "Topic"** (Settings > YEAR GUESS): All topics (mixed, default) or just one topic. Saved settings keep working; the default is the same mixed play as before, only with many more events.
- Events are written so the answer is one clear year (no disputed dates) and the same wording never has two answers (e.g. each Olympic Games is told apart by a detail).

## Files
New: `server/arcade/games/year-data-more.js` (the new events, one list per topic; add a line `[year, "The event"]` to add more).
Changed: `server/arcade/games/pack-year.js` (topic setting, loads the new list). `year-data.js` (the original 69) is untouched.
No new dependencies, no new environment variables, no other game touched.

## Checked
- 10,800 simulated rounds over every topic x Easy / Medium / Hard: no empty or invalid round, no event with an invalid year, no duplicate event.
- Not tried: a live TikTok session.
