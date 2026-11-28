# Tasks

## 1. Tests first

- [ ] 1.1 Add tests to `tests/test_build_pages.py` (real site): `slides/index.html` is published; it has six `<section>` slides (five + closing) with the five course headings in order and both links on the last; every script and stylesheet it loads is relative (no `http`), and the files exist; every image it uses exists; every number it states appears in its source (14,067 and 10 active in README §1; 5 of 50 in the spike CSV). Run them and see them fail.

## 2. reveal.js

- [ ] 2.1 Vendor reveal.js 6.0.2 from the npm package into `promo/slides/vendor/reveal/` (`reveal.js`, `reveal.css`, `plugin/notes/notes.js`, `LICENSE`). Check the files contain no e-mail address or local path.

## 3. The slides

- [ ] 3.1 `promo/slides/index.html`: the five slides and the closing slide as in design.md, few words, speaker notes on each, RepoScout's look, Archivo from `../app/vendor/fonts/`.
- [ ] 3.2 Build the site, open `/slides/` in a browser at 1280×720 and 1920×1080, step through with the keyboard, look at every slide, and fix what doesn't read. Run both test suites.

## 4. Docs and log

- [ ] 4.1 `docs/USER_MANUAL.md`: one line with the slides' address. `PROCESS.md` row, `AGENTS.md` entry.
- [ ] 4.2 Push the branch for the user's PR; after the merge, open the live address and confirm it works.
