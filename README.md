# disappear-site

Public pages for the game disappear, served by GitHub Pages:

- `/` home
- `/privacy/` privacy policy (the URL for App Store Connect, Google Play and the in-game Settings link)
- `/support/` support page (App Store support URL)
- `/daily/` the page a shared Daily result links to (`?n=20261123` shows "Daily #20261123", the Daily's day; other values keep "Today's Daily"): what the game is and where to get it; `preview.png` is the link preview (Open Graph, 1200x630). The store buttons say "coming soon" until the game is live; the comment in the page has the links to put in.
- `/d/` the page a friend duel's link opens (`#3…`, up to 0.7.31 `#DU2-…` and `#DU1-…`; everything about the duel stands behind the `#` and stays in the browser): who challenges whom, the score, the run to beat, a button that copies the duel for the game, and where to get it. The format is written by the game (`game/scripts/duel_code.gd`); if a rule changes there (`HIT_STEP` in `duel_store.gd`), change it here too. `preview.png` is the link preview.
- `/duel/` where those links led up to 0.7.31; it hands them on to `/d/`.

Plain HTML and CSS, no build step. The wordmark uses Gluten ExtraBold (SIL Open Font License 1.1, see `fonts/OFL.txt`).
