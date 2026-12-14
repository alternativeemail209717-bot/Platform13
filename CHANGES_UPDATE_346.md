# UPDATE 346 - the whole platform is locked behind a password

The first thing anyone sees when they open the platform is now a blurred, dimmed screen with ONE box: "Password required". Nothing else is visible or reachable until the right password is entered.

**Password: `Eleanor0419`** (it is stored only as a salted scrypt hash, never as readable text; see "Change the password" below).

## What is locked
- **Everything**: the homepage, every game page, every script / image / file, every `/api/...` call and every live Socket.IO connection is refused without the password. A visitor who types a game address directly (for example `/wordle/`) gets the same lock screen.
- **The blurred background is only decoration** (blurred coloured tiles). No real page, game name or data is sent before the password is correct, so nothing can be read from the page source either.
- Only `/healthz` and `/api/startup-status` stay open, so the host service's health check and the keep-awake ping keep working.

## The password box (safe for live streaming)
- The field is a masked password field: every typed character shows only as a dot.
- Copy, cut, paste, drag, select and right-click are blocked on it, there is no "show password" eye, and the field clears itself after every try, so a viewer of the live stream cannot read or copy the password.
- Wrong password: the box shakes and says "Wrong password". 6 wrong tries from one address lock that address out for 5 minutes.
- Right password: the browser is unlocked for 30 days (a signed, HttpOnly cookie) and the platform works exactly as before. `/__access/logout` locks the browser again.

## Change the password (without touching the code)
On the host service (Render > Environment) add `ACCESS_PASSWORD` = the new password and redeploy. Everyone is logged out when the password changes. Other optional variables (all documented in `.env.example`): `ACCESS_GATE=off` (switch the lock off, for testing only), `ACCESS_DAYS` (how many days a browser stays unlocked, default 30), `ACCESS_OPEN_PATHS` (path prefixes that stay open), `ACCESS_SECRET`.

## Good to know
- **OBS browser sources / other tools that open the platform by themselves** have their own cookies: open the page once in OBS (right-click the source > Interact), type the password once, and it stays unlocked for 30 days. If a page must never ask, add its path prefix to `ACCESS_OPEN_PATHS`.
- Use the platform over HTTPS (Render does this by itself) so the password is not sent in clear text.

## Files
New: `server/shared/access-gate.js`. Changed: `server.js` (two lines: the gate is the first middleware and guards the live connections), `.env.example`. No game touched, no new dependency.

## Checked
- Without the password: `/`, `/wordle/`, `/records.html`, scripts, images and the Socket.IO endpoint are all refused (lock page or 401); `/healthz` answers.
- A wrong password is refused (401), the 7th try in a row is locked out (429, even with the right password), the right password sets the cookie and every page, script and live connection then works. A game (RIDDLE NIGHT) loads and connects after unlocking.
- In a real browser: the lock screen is blurred with one box at desktop and phone width, typing shows dots, copy is blocked, a wrong password shakes and clears the field, Enter unlocks and opens the homepage.
- The password does not appear in the lock page that is sent out, and not as readable text in the code.
- Not tried: OBS Interact and a live TikTok session.
