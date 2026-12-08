# tuxedosoftware.com

The website of Tuxedo Software LLC, served by GitHub Pages from this folder. Plain HTML and one stylesheet: no build step, no JavaScript, no fonts or anything else loaded from outside. Every page follows the phone's light or dark setting.

## What is where

```
index.html               home: the studio's line, one poster per game, the house rule, contact
404.html                 shown for any unknown address; its paths start with / because it is served from any path
assets/site.css          the whole look (colours, type, layout); pages hold no styles of their own
assets/bowtie.svg        the mark; favicon.svg and apple-touch-icon.png are the browser icons
assets/og.jpg            the studio's share picture (1200 x 630)
campmaze/index.html      a game's page
campmaze/support/        its support page (the game opens /campmaze/support/#report-an-ad)
campmaze/privacy/        its privacy policy
campmaze/images/         icon-512.jpg, icon-256.jpg, card.jpg (its home poster), og.jpg (its share picture), pictures
CNAME, app-ads.txt, .nojekyll    the domain, the list of ad sellers AdMob checks, and the GitHub Pages switch
```

Leave `CNAME` and `.nojekyll` as they are. Change `app-ads.txt` only when an ad network gives you a line to add.

Links inside the pages are relative (`../assets/site.css`), so every page also shows correctly opened from disk (double-click its `index.html`). Opened from disk, a link to a folder such as `campmaze/` shows the folder rather than its page; on the domain it opens the page.

## Add an app

The example uses the folder `newgame` (its address becomes `tuxedosoftware.com/newgame/`) and the name "New Game".

1. **Copy** the folder `campmaze` to `newgame`.
2. **Pictures**, in `newgame/images/`, with these names:
   - `icon-512.jpg` and `icon-256.jpg`: the icon, square, corners not rounded (the pages round them).
   - three to five pictures of the game, 540 x 960 JPEG. Rename them in `newgame/index.html`.
   - `card.jpg`: a 540 x 675 piece of one picture, for the home poster. Its foot fades into the poster's night (its right side, when it is the only poster), so keep what matters in its upper part.
   - `og.jpg`: the 1200 x 630 picture shown when the page is shared.
   Delete Camp Maze's pictures from the copy.
3. **Colours.** In the three pages of the copy (`newgame/index.html`, `newgame/support/index.html`, `newgame/privacy/index.html`), change the three values on the `<body>` line:
   ```html
   <body class="app" style="--accent:#f2a641;--accent-ink:#1b1530;--night:#1c1730">
   ```
   - `--accent`: the game's colour. It lights the page and fills its plates, so pick one that glows on a dark ground.
   - `--accent-ink`: the text on that colour. It must reach a contrast of 4.5:1 against `--accent`.
   - `--night`: the ground of its home poster, a very dark colour leaning toward the accent.
4. **Words**, in the same three pages:
   - Find and replace, in the three pages: "Camp Maze" with "New Game" (title, share lines, tabs, labels, footer), and `campmaze` with `newgame` (only the `canonical`, `og:url` and `og:image` addresses use it).
   - In `newgame/index.html`: the number plate (`<span class="num">02</span>`), the pitch (in the page and in its `description` and `og:description` lines), the line under the store plate (`iPhone · Free · Ages 13+`), the icon's and the pictures' `alt` text and captions, the story and the facts.
   - Write the game's own privacy and support text, each section an `<h2>` with an `id`, and their `description` and `og:description` lines. Keep `id="report-an-ad"` if the game links to it.
5. **Home page.** In `index.html`, paste this just above the `</ul>` that closes `<ul class="posters">` (that is, below the last poster's `<p class="poster-band">` line and its `</li>`), and fill in the capitals:
   ```html
   <li class="poster" style="--accent:#ACCENT;--accent-ink:#ACCENTINK;--night:#NIGHT">
   <div class="poster-art">
   <img src="newgame/images/card.jpg" width="540" height="675" alt="WHAT THE PICTURE SHOWS" loading="lazy">
   </div>
   <div class="poster-body">
   <img class="app-icon" src="newgame/images/icon-256.jpg" width="256" height="256" alt="" loading="lazy">
   <p class="kicker"><span class="num">02</span> <span>A game for iPhone</span></p>
   <h3><a class="stretch" href="newgame/">New Game</a></h3>
   <p class="poster-pitch">THE ONE-LINE PITCH</p>
   <ul class="pills" role="list">
   <li><a href="newgame/support/">Support</a></li>
   <li><a href="newgame/privacy/">Privacy</a></li>
   </ul>
   </div>
   <p class="poster-band">Coming soon to the App Store</p>
   </li>
   ```
   The colours are the same three as step 3. With one game the poster is a wide feature; from two games on, the posters sit side by side, up to three in a row, and a short last row is centred. Nothing in `site.css` changes.
6. **Check** the new pages opened from disk, on a phone in light and dark, and that the support and privacy links work.

## When a game launches

1. Download Apple's official "Download on the App Store" badge from Apple's marketing resources (App Store badges), as SVG, and use it unaltered. Save it as `campmaze/images/app-store-badge.svg`.
2. In `campmaze/index.html`, replace the line `<p class="store-spot">Coming soon to the App Store</p>` (a comment marks it) with the game's App Store link, using the real address from App Store Connect:
   ```html
   <p class="store-badge"><a href="https://apps.apple.com/app/idNUMBER"><img src="images/app-store-badge.svg" width="120" height="40" alt="Download on the App Store"></a></p>
   ```
   Keep `width` and `height` in the badge file's own proportions (the numbers in its `viewBox`).
3. On the home page, change the poster's band to `<p class="poster-band">Free on the App Store</p>`.
4. In `campmaze/index.html`, take "Coming soon to the App Store" out of the `description` and `og:description` lines.

## Once a year

Each page's footer says "© 2026". Change the year with one find-and-replace across the folder, or leave it as the year of first publication.
