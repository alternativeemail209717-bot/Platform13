# UPDATE 342 - YEAR GUESS: even more events and a new topic

Only YEAR GUESS changed. Scoring, timer, answer display and every other game are exactly as in 341 (NORTH TO SOUTH from 340 and HOW FAR? from 341 are included unchanged).

## What is new
- **About 255 more events: 787 in total** (339 had 532, the first version 69). The new batch adds many events from 1700 on (so Easy has far more to draw from) in every topic.
- **A sixth topic, FAMOUS PEOPLE**: births, deaths and famous firsts (Leonardo da Vinci is born, Elvis Presley dies, the first woman in space, Hillary and Tenzing on Everest, P. Ramlee, Tunku Abdul Rahman, Mahathir, Bruce Lee, Messi, Taylor Swift ...). The Topic setting now offers: All topics, World history & politics, Malaysia & Southeast Asia, Science / inventions & space, Sports, Culture / entertainment & technology, Famous people.
- More films, books, music, games and TV (The Godfather, Tetris, Super Mario Bros, Friends, Game of Thrones, Squid Game ...), more sports finals, Olympics and records, more Cold War, Asia and Africa history, more space missions, and more Malaysia and Southeast Asia events (TV in Malaysia, Proton, TV3, Vision 2020, MEASAT-1, the 13th general election ...).
- Two Olympic Games with the same city now read differently (Los Angeles 1932 / 1984), so a question never has two answers.

## Files
New: `server/arcade/games/year-data-more2.js` (the new batch, one list per topic; add a line `[year, "The event"]` to add more).
Changed: `server/arcade/games/pack-year.js` (loads the second batch, adds the People topic), `year-data-more.js` (one wording).
No new dependencies, no other game touched.

## Checked
- 12,600 simulated rounds over every topic x Easy / Medium / Hard: no empty or invalid round, no invalid year, no duplicate event; with all topics mixed no event repeats before all 787 have been asked.
- Not tried: a live TikTok session.
