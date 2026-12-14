# UPDATE 347 - the password is asked once, at the homepage, once every day

Change to the password lock of update 346 (password unchanged: `Eleanor0419`).

## What changed
- **Asked once, at the homepage.** The password box is the first thing shown when the platform is opened. After the right password, every page, game and feature opens freely: nothing asks again.
- **A direct link cannot get around it.** Someone who opens a game link (for example `/wordle/`, `/ludo/`, `/records.html`) without having entered the password is sent straight to the homepage lock screen, and after the password they land on the homepage. A game's live connections and files stay refused as before.
- **Once every day.** The unlock now lasts 24 hours from the moment the password was typed (it was 30 days). The next day the homepage asks for it again. The lock screen also breaks out of any game frame, so an expired session always ends on the homepage box.
- The time can be changed with `ACCESS_HOURS` on the host service (default 24). `ACCESS_DAYS` from 346 is replaced by it.

## Good to know
- The 24 hours count from the password entry, not from midnight, so a live session started late in the evening is never cut at midnight. A live game that is already running keeps working after the 24 hours; only a reload / reconnect after that asks for the password again.

## Files
Changed: `server/shared/access-gate.js`, `.env.example`. Nothing else.

## Checked
- Without the password, `/`, `/wordle/`, `/riddlenight/` and `/records.html` all end on the homepage lock screen (game links answer with a redirect to `/`).
- Right password: the cookie lives 86,400 s (24 h). In a real browser: a direct game link opens the lock screen at `/`, the password opens the homepage, and WORDLE, RIDDLE NIGHT, LUDO LETTERS and TEAM ARENA then open one after another without asking again.
- Not tried: waiting a real 24 hours, OBS Interact, a live TikTok session.
