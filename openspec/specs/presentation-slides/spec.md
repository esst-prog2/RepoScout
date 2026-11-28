# presentation-slides Specification

## Purpose
The five-minute demo talk for the course, as reveal.js slides published with the promo page at
`/slides/`, so they open from one link on a shared computer and every claim on them can be traced to
the repository.

## Requirements

### Requirement: Five slides in the course's order, then the link
The presentation SHALL have exactly five content slides, in this order: "For whom, and why"; "The
demo" (the program from a real run); "Why it works" (a check that shows the author was in control, not
the agent); "What I learned" (one concrete moment from the repository); "What's next". A closing slide
SHALL follow with the promo page's address and the app's address. Every slide SHALL use few words: short
labels next to the picture they explain, not sentences to be read aloud.

#### Scenario: Stepping through the talk
- **WHEN** a presenter opens the slides and presses the right arrow key five times
- **THEN** the five content slides appear in the course's order, and the next key press shows the closing slide with `esst-prog2.github.io/RepoScout/` and `esst-prog2.github.io/RepoScout/app/`

### Requirement: Real runs and repository evidence only
The demo slide SHALL use the 26 October 2026 screenshots already in the repository (the same images as
README §1 and the promo page), never new ones, and its numbers SHALL match README §1. "Why it works"
SHALL show the shared test fixture (`tests/fixtures/rules.json`) checked by both the Python tests and the
JavaScript tests, with the drift check recorded in `AGENTS.md` (a rule changed on one side only turned
the other side's tests red). "What I learned" SHALL show the HW4 spike's measured result from
`spike/pushed_at_drift.csv` (5 of 50 repositories change activity group because `pushed_at` is not the
last commit) and what it changed. No account name that can be a person's name SHALL be readable on any
slide.

#### Scenario: Numbers traced to the repository
- **WHEN** the numbers on the slides are compared with README §1, `AGENTS.md` and `spike/pushed_at_drift.csv`
- **THEN** every number matches its source

### Requirement: Opens offline-safe from one link
The presentation SHALL be one HTML file at `slides/index.html` in the published site. reveal.js SHALL be
loaded from a copy vendored at an exact version in the repository, not from a CDN, and the page SHALL
load no external script, stylesheet or font. It SHALL be usable with the keyboard alone (arrow keys,
space, `F` for full screen).

#### Scenario: Shared computer on the demo day
- **WHEN** the slides are opened from `esst-prog2.github.io/RepoScout/slides/` on a computer the presenter has never used
- **THEN** they load completely from the site itself, and the arrow keys move through the slides

### Requirement: Public speaker notes
Each content slide SHALL carry speaker notes with what to say. The notes SHALL contain nothing private
(no personal data, no grades, no private remarks), because anyone at the shared computer can open them.

#### Scenario: Notes opened by someone else
- **WHEN** someone at the shared computer presses `S` to open the speaker view
- **THEN** they see only the talk's own wording and sources
