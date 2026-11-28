# Proposal

## Why

The course demo (1 and 8 December 2026) is a five-minute talk from five slides, opened from
`esst-prog2.github.io/<repo>/slides/` on one shared computer. The order is fixed by the session 10
slide: for whom and why; the demo from a real run; why it works (a check that shows I was in control,
not the agent); what I learned (one concrete moment from the repository); what's next; then a closing
slide with the link. Today the published site has only the promo page and the app, so the slides need
a place in it, and the published-site spec has to say so.

## What Changes

- A reveal.js presentation in one HTML file, `promo/slides/index.html`, published at
  `https://esst-prog2.github.io/RepoScout/slides/` by the existing assembly (which copies `promo/` to
  the site root), so the build script and the workflow don't change.
- reveal.js vendored at an exact version in `promo/slides/vendor/` (no CDN), like the app's libraries.
- The talk's content, as decided by the user:
  1. For whom, and why: people about to build; the promise and the question.
  2. The demo: the 26 October 2026 screenshots (the same images as README §1 and the promo page).
  3. Why it works: the shared test fixture `tests/fixtures/rules.json`, checked by both the Python CLI
     and the website, and the drift check that turned it red.
  4. What I learned: the HW4 spike (`pushed_at` is not the last commit; 5 of 50 change group) and what
     it changed.
  5. What's next: from the open issues.
  Then a closing slide with the links.
- Speaker notes on each slide, with nothing private in them (they are visible on the shared computer).
- Tests: the slides are published, have the five slides plus the closing one, load no external
  script or stylesheet, and use only images that exist.

## Capabilities

### New Capabilities
- `presentation-slides`: the five-slide demo talk at `/slides/`: order, real-run evidence, offline-safe
  loading, public speaker notes, and the closing link.

### Modified Capabilities
- `pages-publishing`: the "Published layout" requirement now includes the slides at `slides/`.

## Impact

- New: `promo/slides/index.html`, `promo/slides/slides.css` (if the styles don't fit in the page),
  `promo/slides/vendor/reveal/` (reveal.js dist + licence), tests in `tests/test_build_pages.py`.
- Changed: `openspec/specs/pages-publishing/spec.md` (via this change), `docs/USER_MANUAL.md` (one line
  with the slides' address), `PROCESS.md`, `AGENTS.md`.
- Unchanged: the CLI, the app in `site/`, the promo page, `scripts/build_pages.py`, the Pages workflow.
