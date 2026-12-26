# disappear-site

Public pages for the game disappear, served by GitHub Pages:

- `/` home; `preview.png` is its link preview (Open Graph, 1200x630)
- `/privacy/` privacy policy (the URL for App Store Connect, Google Play and the in-game Settings link)
- `/support/` support page (App Store support URL)
- `/imprint/` imprint (Impressum, § 5 DDG): one click away from every page, so a new page needs the link in its footer too. The address is the public one; no other address belongs in this repository.
- `/daily/` the page a shared Daily result links to (`?n=20261123` shows "Daily #20261123", the Daily's day; other values keep "Today's Daily"): what the game is and where to get it; `preview.png` is the link preview (Open Graph, 1200x630). The store buttons say "coming soon" until the game is live; the comment in the page has the links to put in.
- `/d/` the page a friend duel's link opens (`#3…`, up to 0.7.31 `#DU2-…` and `#DU1-…`; everything about the duel stands behind the `#` and stays in the browser): who challenges whom, the score, the run to beat, a button that opens the duel in the game (on phones, from game version 0.7.41 on, through the address `com.favr.disappear:/duel/…`), one that copies it, and where to get the game. On a phone that knows the game the link opens the game itself and this page is never seen; for that the domain answers in its own repository, `favr-studio.github.io` (`/.well-known/`). The format is written by the game (`game/scripts/duel_code.gd`); if a rule changes there (`HIT_STEP` in `duel_store.gd`), change it here too. `preview.png` is the link preview.
- `/duel/` where those links led up to 0.7.31; it hands them on to `/d/`.

## The look

The pages wear Sunset hills, the look of the game since 0.7.33: every page is one of the game's worlds by day, and the same place at night on devices in dark mode. The class on `<html>` picks the world (`home`, `hills`, `duel`, `forest`, `ocean`), and `style.css` holds its colors. A new page needs a world, a `<header class="sky">` with the wordmark and the title, and the head of any other page.

- `look/` holds the landscapes (`-day` and `-night`), the browser's icon and the iPhone's home screen icon.
- Those, the maze in `index.html` (between the two `maze` comments) and the three `preview.png` are drawn by `tools/look/site.js` in the game's repository, with the game's own drawings. Change them there, not by hand: `node site.js <this folder>`.
- Home plays one round of the game in 15 seconds: day with walls, night without them. For people who asked their device for less motion it stands still.

Plain HTML and CSS, no build step, nothing loaded from other sites. The font is Gabarito (SIL Open Font License 1.1, see `fonts/OFL.txt`), the same as in the game.
