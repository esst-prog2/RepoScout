# RepoScout User Manual

RepoScout searches GitHub for the repositories that best match a keyword, ranks them by stars, classifies each by recent activity, and gives you both a quick terminal summary and a CSV you can open in a spreadsheet.

## Quick Start

```
pip install .
reposcout search "expense tracker"
```

First run with no token set up will prompt you to paste one in (leave blank to skip — it'll still work, just with a lower rate limit). Results print in your terminal, and a `expense-tracker-report.csv` file appears in your current folder.

That's it. Read on below for details on tokens, `--refresh`, and where files are stored.

## Installation

RepoScout requires Python 3.10 or newer.

From the project directory, install it with:

```
pip install .
```

This registers `reposcout` as a command you can run from anywhere in your terminal — you don't need to be in the project directory afterward, and you don't need to type `python` in front of it.

To uninstall later:

```
pip uninstall reposcout
```

## Providing a GitHub token

GitHub's search endpoint — the one RepoScout uses — limits how many requests per *minute* you can make: 10/minute without credentials, 30/minute with a free personal access token. This limit resets every minute, so if you hit it, waiting briefly is often enough on its own — but a token still makes repeated searching more comfortable if you're searching a lot in a short span.

There are two ways to provide one:

**Option 1 — set the `GITHUB_TOKEN` environment variable** (best if you already know how):

```
# macOS/Linux
export GITHUB_TOKEN=ghp_your_token_here

# Windows PowerShell
$env:GITHUB_TOKEN = "ghp_your_token_here"
```

**Option 2 — let RepoScout ask you.** The first time you run a search without `GITHUB_TOKEN` set and without a token saved from before, RepoScout will prompt you to paste one in. Typing or pasting shows `*` for each character (so you can see something was received, without ever revealing the token itself) — the same idea as a typical password field. If you provide one, it's saved locally so you're never asked again. If you just press Enter without typing anything, RepoScout remembers that too, and won't ask again — it'll just use the lower, unauthenticated rate limit until you decide to add a token later.

You can create a personal access token at **github.com → Settings → Developer settings → Personal access tokens**. No special permissions/scopes are required for public repo search.

If RepoScout ever tells you your saved token is invalid or expired, it will immediately offer to let you enter a replacement — you don't need to find or edit any files by hand.

If the invalid or expired token comes from the `GITHUB_TOKEN` environment variable instead, RepoScout won't prompt or save anything (the variable would override a saved replacement on the next run anyway). It tells you to update or unset `GITHUB_TOKEN`, and stops with exit code `1`.

## Searching

The basic command is:

```
reposcout search "<keyword>"
```

For example:

```
reposcout search "expense tracker"
```

This prints a table of the 50 repositories that best match your keyword (GitHub's own relevance ranking), shown ranked by stars, plus a one-line summary, and writes a CSV report. So you get the most popular of the on-topic repos, not just the most popular repos that happen to mention your words somewhere.

GitHub matches each word of your keyword separately: every word has to appear somewhere in a repository's name, description or topics, in any order. Two tricks, passed straight to GitHub, let you narrow that down:

- **Exact phrase:** GitHub needs the double quotes themselves, so they must survive your shell. Only repos containing those words in that order match, and unusual phrases may return 0 results.
  - macOS/Linux (bash, zsh) or Git Bash: `reposcout search '"expense tracker"'`
  - Windows PowerShell: `reposcout search --% "\"expense tracker\""` (the `--%` stops PowerShell from removing the inner quotes)
  - Windows Command Prompt: `reposcout search "\"expense tracker\""`
- **GitHub qualifiers:** e.g. `reposcout search "expense tracker language:python"` to limit to Python projects.

Repeat searches for the same keyword are served from a local cache for 24 hours, so they return instantly and don't use up your GitHub request quota. If you want to force a fresh fetch before the cache expires (for example, if you know something changed recently), add `--refresh`:

```
reposcout search "expense tracker" --refresh
```

You'll almost never need `--refresh` in everyday use — it's just there for the rare case you want current data right now.

## What the output looks like

**Terminal table** — one row per matching repository, ranked by stars:

```
#  Repository        Stars  Last Push    Language  Bucket
1  someuser/repo-a    1204  2026-08-30   Python    active
2  someuser/repo-b     980  2025-11-02   JS        stale
```

Each repository is classified into one of three activity buckets, based on how long ago it was last pushed to:

- **active** — pushed within the last 3 months
- **slowing** — pushed 3–12 months ago
- **stale** — pushed 12 or more months ago

Below the table, a one-line verdict summarizes the results, for example:

```
42 repos found, 6 active in the last 3 months — most recent entrant pushed 2 weeks ago
```

The "pushed … ago" time is always rounded down, never up: for example, 16 days shows as "2 weeks ago" (not "a month ago"), and anything under 3 months is shown in days or weeks, so an active repo is never described as "3 months ago".

If GitHub reports more matches than the 50 RepoScout fetches, the verdict says so explicitly (e.g. "Showing the 50 best-matching of 3,241 repos...") rather than implying the 50 shown is everything that matched.

**CSV export** — a file named after your search keyword, written in the directory you ran the command from. For example, searching `"expense tracker"` produces `expense-tracker-report.csv` in your current folder. Characters that can't be used in filenames (`< > : " / \ | ? *`) are replaced with hyphens, so `"c++/qt"` produces `c++-qt-report.csv`; a keyword with nothing usable left (e.g. `"???"`) produces `search-report.csv`. It contains the same rows and columns as the terminal table, plus a repository URL column, ready to open directly in Excel, Google Sheets, or Numbers.

## Website

RepoScout also has a web page that does the same search in your browser and adds a picture of the results, the **heartbeat strip**.

**Online:** the page is published on GitHub Pages, so it needs no installation.

- **https://esst-prog2.github.io/RepoScout/** is the promo page: what RepoScout is for, who it is for, and how to try it.
- **https://esst-prog2.github.io/RepoScout/app/** is the search page itself.
- **https://esst-prog2.github.io/RepoScout/slides/** is the five-minute demo talk (reveal.js; arrow keys to move, `F` for full screen, `S` for the speaker notes).

The site is republished automatically after every change to the `main` branch, once all the tests pass.

**Start it on your own computer** (from the project folder, in PowerShell or any terminal):

```
cd site
python -m http.server
```

Then open **http://localhost:8000** in your browser. Keep the terminal open while you use the page; press `Ctrl+C` there to stop it. (Opening `index.html` by double-clicking doesn't work: browsers only run the page's scripts when they come from a server like this one.)

**Using it:** type a topic and press **Scout**. You get:

- the same one-line summary as the command-line tool;
- the **heartbeat strip**: one dot per repository, bigger for more stars, placed by how long ago it was last pushed to, across three zones: *stale* (over a year), *slowing* (3–12 months) and *active* (last 3 months). Hover or tap a dot to see its name, stars and last push date. A cluster on the right means a lively topic; dots fading to the left mean a graveyard;
- a table of the same repositories ranked by stars, and a **Download CSV** button that saves the same file the command-line tool writes (same columns, same filename rule).

**No token needed.** The page never asks for or stores a GitHub token, so it works with GitHub's limit for anonymous searches: 10 per minute. If you reach it, the page tells you the time after which you can search again. Repeating a search within 24 hours is answered from your browser's memory and doesn't count against the limit. (The command-line tool keeps using your token as before.)

**If something goes wrong,** the page says so in plain words instead of going blank: no internet, the rate limit, an error from GitHub (with its error number), or a response it doesn't understand (this can happen on a Wi-Fi with a login page: sign in there first). If the chart can't be drawn, the summary and table still appear.

**Preview the whole published site** (promo page and search page together, exactly as GitHub Pages will show them):

```
python scripts/build_pages.py --serve
```

Then open **http://localhost:8000**: the promo page is at the root and the search page under `/app/`. The command assembles the site into a `_site` folder, which is not committed; press `Ctrl+C` to stop it. The promo page's own files are in `promo/`, but serving `promo/` alone doesn't work, because its font comes from the app's folder.

**Running the tests.** The page follows exactly the same rules as the command-line tool, checked by one shared set of test cases. Run both test commands from the project folder, separately; both must pass:

```
pytest
node --test "tests/js/*.test.mjs"
```

## Where your data is stored

RepoScout stores two small files outside the project folder, in locations standard for your operating system (handled automatically — you shouldn't need to find these yourself in normal use):

- **Cached search results** — one file per search keyword, kept for 24 hours, so repeat searches don't re-query GitHub.
- **Your saved GitHub token** (if you provided one) — kept in a separate local config file, not inside the cache.

Both live under your user profile (for example, under `AppData` on Windows, or `~/.cache` and `~/.config` on Linux/macOS) and are private to your account. Nothing is ever sent anywhere except to GitHub's own API.
