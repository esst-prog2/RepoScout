# Design

## Context

The site is assembled by `scripts/build_pages.py`, which copies `promo/` to the site root, the app
(`site/`) to `app/`, adds `?v=<commit>` to relative stylesheet and script links in every published HTML
page, and refuses e-mail addresses and local paths in published text files. The session 10 slide fixes
the talk's order and length (five slides, five minutes, then a closing link).

## Decisions

1. **Where:** `promo/slides/index.html` → published `slides/index.html`. Putting the slides inside
   `promo/` means the existing assembly publishes them; no build or workflow change. Alternative
   (a top-level `slides/` folder copied by the build) rejected: more code, same result.
2. **reveal.js 6.0.2, vendored** in `promo/slides/vendor/reveal/` (`reveal.js`, `reveal.css`, the notes
   plugin, licence), copied from the npm package. Pinned exact version, released 10 Sep 2026. No CDN:
   the shared computer and the course network are unknown, and the app already vendors its libraries.
   Vendored files sit under a `vendor` folder, so the build leaves their own JS untouched (only the
   `<script>`/`<link>` tags in the HTML get `?v=`).
3. **Look:** RepoScout's own world (DESIGN.md): oxblood title band, paper ground, Archivo from
   `../app/vendor/fonts/`, trace red only for "active" and the one thing to look at. reveal.js's own
   themes are not loaded; a small inline stylesheet sets the look. 16:9, 1280×720 design size.
4. **Pictures, not sentences:** each slide is one picture with short labels on it.
   - Demo: `../img/lead-mcp-server.png` and `../img/lead-angularjs-directive.png` (alive vs graveyard)
     with their verdicts, and `../img/result-verdict-strip.png` for the main search (14,067 / 10 active).
     All are crops of the 26 Oct screenshots already published with the promo page.
   - Why it works: a small diagram drawn in HTML/CSS: `rules.json` in the middle, arrows to "Python CLI
     · pytest" and "website · node --test", and the drift check result ("threshold 90 → 200 in the
     website only: 5 JavaScript tests red; in Python only: 3 Python tests red").
   - What I learned: the spike's numbers as a picture: one real repository's two dates
     (`wisnukurniawan/Compose-Expense`: pushed 23 Sep 2026 → "active", last commit 5 May 2026 →
     "slowing") and the result "5 of 50 changed group", then what it changed (column renamed to
     "Last Push", the limit stated on the page). Repository names here are public metadata already in
     the committed CSV; this one is shown because it is the documented HW5 test case.
   - What's next: three items from the open issues: dated report files (snapshots over time), an
     optional real last-commit check for the 5-of-50 problem, a lock file for all dependencies.
5. **Repeat the main point:** the promise on slide 1 ("one search tells you if an idea's corner of
   GitHub is alive") comes back on the demo slide and the closing slide.
6. **Speaker notes** in `<aside class="notes">`, public wording only.

## Risks / Trade-offs

- The shared computer may have a different screen size → reveal.js scales the 1280×720 design.
- Browser cache after an update → the `?v=` suffix the build already adds.
- Account names on images → only crops already checked for the promo page are used (the table crop is
  not needed here).
