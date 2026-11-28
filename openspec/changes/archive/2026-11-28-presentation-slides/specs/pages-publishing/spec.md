# Spec Delta

## MODIFIED Requirements

### Requirement: Published layout
The published site SHALL serve the promo page at its root address, the RepoScout web app under `app/` and the demo presentation under `slides/`, together with the images the promo page and the slides use. It SHALL contain nothing else from the repository: no CLI source, tests, planning files, design notes, `.impeccable/` files, logs or configuration. The app's own files SHALL be published unchanged apart from cache-busting suffixes.

#### Scenario: Root and app addresses
- **WHEN** the site is published
- **THEN** `https://esst-prog2.github.io/RepoScout/` shows the promo page and `https://esst-prog2.github.io/RepoScout/app/` shows the working search page

#### Scenario: Slides address
- **WHEN** the site is published
- **THEN** `https://esst-prog2.github.io/RepoScout/slides/` shows the demo presentation

#### Scenario: Only intended files
- **WHEN** the assembled folder is listed
- **THEN** it contains only the promo page and its assets (including `slides/` and its vendored reveal.js), the `app/` folder (the contents of `site/`) and the promo images, and no file such as `AGENTS.md`, `PRODUCT.md`, `pyproject.toml` or anything from `tests/`, `openspec/`, `reposcout/` or `.impeccable/`

#### Scenario: No personal data in any published text file
- **WHEN** every text file in the assembled folder (HTML, CSS, JavaScript, licence files) is searched for e-mail addresses and local paths (`C:\`, `/home/`, `/Users/`)
- **THEN** nothing is found
