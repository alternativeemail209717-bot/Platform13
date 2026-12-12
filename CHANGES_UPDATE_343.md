# UPDATE 343 - YEAR GUESS: 15-second rounds and 531 more events

Only YEAR GUESS changed. Scoring, answer display and every other game are exactly as in 342 (HOW FAR?, NORTH TO SOUTH and the rest are included unchanged).

## What is new
- **Every round is 15 seconds.** The default time per round was 40 s; it is now 15 s. Before, Easy made the round 30 % longer (20 s) and Hard 20 % shorter (12 s); now **every difficulty gives exactly the time set** (15 s by default), so each round really is 15 seconds. The host can still change the time in Settings > Round timing (now from 5 to 300 seconds).
- **531 more events: 1,318 in total** (342 had 787, the first version 69). The new batch adds about 120 world-history events, Malaysia and Southeast Asia, science and space, sports (World Cups, European Championships, Wimbledon, F1, cricket and rugby finals ...), books, films, music and games, and famous births and deaths.
- **Two new topics** in the Topic setting:
  - **Disasters, exploration & discoveries** (earthquakes, eruptions, hurricanes, polar and ocean expeditions, famous finds).
  - **Everyday life, brands & inventions** (Coca-Cola, McDonald's, the ATM, the barcode, Lego, Siri, Meta ...).
- The topic that already existed (World history, Malaysia & SE Asia, Science, Sports, Culture, Famous people) simply have more events. Default stays "All topics (mixed)": no event comes back until every event of the chosen topic and difficulty has been asked (with all topics mixed that is more than 1,300 rounds).
- Every event has one clear year; events that come round again (a World Cup, a European Championship, a Rugby World Cup final ...) are told apart by a detail so a question never has two answers.

## Files
New: `server/arcade/games/year-data-more3.js` (the new batch, one list per topic; add a line `[year, "The event"]` to add more).
Changed: `server/arcade/games/pack-year.js` (15 s default, `timeScale: false`, merges the third batch and the two new topics).
No new dependencies, no new environment variables, no other game touched.

## Note about saved settings
If you saved your own time for YEAR GUESS earlier (for example 40 s) under `app/data/` on a persistent disk, that saved value is kept and wins over the new default: set "Seconds per round" to 15 in Settings once.

## Checked
- 32,400 simulated rounds over every topic (all 8 plus mixed) x Easy / Medium / Hard: no empty or invalid round, no year outside 100-2030, no duplicate event, round time 15 s on every difficulty; with all topics mixed no event repeats within the first 1,200 rounds.
- The new events were compared with the 787 existing ones: 37 that told an old event again were removed.
- Not tried: a live TikTok session.
