# AGENTS.md — Planning Log

This file tracks planning decisions and progress for RepoScout across sessions. Append new entries at the bottom; don't rewrite history.

## 2026-09-22

- Repo currently contains only `README.md` (the project spec) — no code yet.
- README defines the first-useful-version scope: a CLI (`reposcout search "<keyword>"`) that queries GitHub's Search API, fetches stars/last-commit-date/primary-language per repo, buckets repos by activity (active/slowing/stale), prints a terminal summary, exports a CSV, and caches results per keyword for 24 hours.
- Explicitly out of scope this term: browser UI, AI-generated summaries, saved-search tracking/alerts, cross-referencing other sources, cloning repos, multi-user auth.
- Next step (not yet started): scaffold the project (language/framework choice, GitHub API client, CLI entrypoint, cache layer, CSV writer).

## 2026-09-22 (later)

- Verified Node.js (v24.21.0) and npm (11.19.0) were already installed — no install needed.
- Installed [OpenSpec](https://openspec.dev) CLI globally via npm. First attempt (`npm install -g openspec`) pulled an unrelated placeholder package (empty, v0.0.0, no binary) — uninstalled it. Correct package is `@fission-ai/openspec@latest`; installed that instead (CLI v1.13.1).
- Ran `openspec init --tools claude` in the repo root. This created:
  - `openspec/config.yaml` (schema: spec-driven) plus `openspec/specs/` and `openspec/changes/archive/` directories
  - `.claude/commands/opsx/*.md` and `.claude/skills/openspec-*/SKILL.md` — Claude Code slash commands/skills for the OpenSpec workflow (propose, update, apply, archive, explore, sync)
- Nothing committed yet — `openspec/`, `.claude/`, and `AGENTS.md` are untracked in git.
- Next step: decide whether to start the actual project scaffold via OpenSpec's proposal workflow (`/opsx:propose`) or scaffold directly, then commit the OpenSpec setup files.

## 2026-09-24 — Design decisions from `/opsx:explore` session

Worked through the full design for the first-useful-version tool (README §3), plus a deliberate set of extras beyond the README's literal wording, chosen because the goal is a tool the user and a friend will actually keep using, not just a one-off class submission. Nothing has been built yet — this is a decision record to carry into `/opsx:propose`.

**Language & core libraries**
- Python (required by the course), minimum version **3.10+**.
- GitHub API access via raw `requests` calls directly against the REST API — no wrapper library (e.g. not PyGithub) — chosen so API call counts are fully controllable and observable (needed to satisfy the README's "verified by a logged call count" cache test).
- Per-repo "last commit date" uses the `pushed_at` field already returned by GitHub's Search API response, **not** a separate per-repo commits-endpoint call. This cuts API usage from ~51 calls/search down to ~1, which also defuses most of the README's rate-limit risk (§5).
- CLI argument parsing: **typer**.
- Terminal table rendering: **tabulate**.
- Relative time phrasing (e.g. "2 weeks ago") for the verdict line: **humanize**.
- Cross-platform user cache/config directory resolution: **platformdirs**.
- Testing: **pytest** + **responses** (mocks GitHub API responses in tests, and lets tests assert exact call counts) + typer's built-in `CliRunner` (no extra dependency) for invoking the CLI in tests.
- Distribution: installable via `pyproject.toml` with a console-script entry point, so `reposcout search "..."` works as a real command from any directory after `pip install .` — not a plain script invoked via `python reposcout.py`.
- Package/command name: `reposcout` (matches the README's demo command).

**Caching**
- Cache key = normalized query string: casefold + trim + collapse internal whitespace. Deliberately does *not* collapse hyphens and spaces together (e.g. `"expense tracker"` and `"expense-tracker"` stay distinct cache entries), to avoid silently merging searches that could be meaningfully different.
- Storage: **one JSON file per query** (not a single shared file, not SQLite), in the **OS user-level cache directory** (via `platformdirs`) — not a project-local folder — so the cache works consistently no matter what directory the command is run from.
- Each cache file stores the **raw fetched fields per repo** (stars, `pushed_at`, language, name, url) plus a `fetched_at` timestamp. Activity bucketing (active/slowing/stale) and ranking are recomputed fresh on every read, not stored pre-computed — keeps "what we fetched" separate from "how we currently interpret it."
- A `--refresh` CLI flag bypasses the cache read on demand and overwrites the entry, for when a user wants current data before the 24h window expires.
- A corrupted/unreadable cache file is treated as a cache miss (silently refetch and overwrite) rather than surfaced as an error — self-healing, since it's an internal implementation detail the user shouldn't have to deal with.

**GitHub token handling** (extends beyond the README's literal "read from an environment variable" wording)
- Checked in order: `GITHUB_TOKEN` env var first, then a token saved from a prior run.
- If neither is present, the CLI prompts interactively (masked input via stdlib `getpass`, not echoed, not saved to shell history) and saves the token to a config file in the OS user-level config directory (via `platformdirs`), with file permissions set to `0600` on Unix where supported.
- The prompt can be **skipped** (left blank) — the tool then proceeds using GitHub's unauthenticated rate limits. This choice is **remembered**, so the user isn't asked again on every run.
- If/when an unauthenticated rate limit is actually hit, the error message explicitly tells the user to provide a token to raise the limit.
- If a saved token turns out to be invalid/expired (GitHub returns an auth error), the CLI offers to re-enter a new token on the spot, overwriting the bad one, rather than requiring the user to find and edit the config file manually.
- Any GitHub rate-limit-exceeded response is caught and reported with a clear message (including when the limit resets), rather than crashing with a raw stack trace.

**Output shape**
- Terminal table columns: `# | repo name | stars | last commit | language | bucket`. URL is deliberately dropped from the terminal view for readability.
- CSV columns: same as above, plus `url`.
- CSV filename: normalized keyword slugified (lowercase, spaces → hyphens) + `-report.csv`, written to the current working directory. Note: this slugification means `"expense tracker"` and `"expense-tracker"` would produce the *same* filename even though they're distinct cache entries — accepted as a rare, low-stakes edge case; the second write silently overwrites the first.
- Verdict line honesty: when the total matching repos is ≤ 50, the count shown is exact and exhaustive (matches the README's demo wording). When GitHub reports more than 50 total matches, the wording switches to make the cap explicit (e.g. "Showing top 50 of 3,241 matching repos") rather than implying the 50 shown is the full result set. The active/slowing/stale counts in the verdict are always scoped to only the repos actually fetched, never extrapolated to the full match count.
- Export format stays **CSV**, not `.xlsx` — matches the README's explicit spec and acceptance criteria (§3, §4), and CSV already opens natively in Excel/Sheets/Numbers, so the main practical benefit of `.xlsx` (native spreadsheet double-click) is already covered without an extra dependency.

**Noted but deliberately out of scope for this build**
- A proper user manual / usage documentation doesn't exist yet — flagged during the session as something to write once the tool is built, not before.
- The user mentioned a possible future direction of using this tool as a data-collection instrument for a master's thesis in Survey Statistics and Data Analytics (e.g. survival-analysis-style research on repo activity/abandonment patterns). Noted as context for why raw fetched data is kept rather than only computed summaries, but this is not part of the current build scope.

**Next step:** run `/opsx:propose` to turn this decision record into buildable OpenSpec artifacts (proposal, design, specs, tasks).

## 2026-09-24 (later) — Proposal generated, then updated to include a user manual

Ran `/opsx:propose`, which created the OpenSpec change `reposcout-first-version` (`openspec/changes/reposcout-first-version/`) with `proposal.md`, three spec deltas (`repo-search`, `search-cache`, `github-auth`), `design.md`, and `tasks.md` — all validated (`openspec validate --strict` passes). Committed as `62c1442`.

Decided not to push to `origin/main` yet — will push once the first working version exists, rather than syncing partial/planning-only state.

The user then asked for a user manual to be built alongside the code, which had been deliberately deferred during the explore session (see the previous entry's "Noted but deliberately out of scope" note). Ran `/opsx:update` to fold this back in before implementation starts: added task group 9 (`docs/USER_MANUAL.md`, covering install/token setup/search command/`--refresh`/output/cache-config locations, plus linking it from `README.md`) to `tasks.md`, a matching bullet to `proposal.md`'s "What Changes", and corrected a now-stale line in `design.md`'s Migration Plan that had said the manual was tracked separately. Re-validated successfully after the edit.

**Next step:** run `/opsx:apply` to start implementation.

## 2026-09-24 (later) — First version implemented (33/33 tasks)

Ran `/opsx:apply`. Built the full `reposcout` package (`cli.py`, `github.py`, `cache.py`, `auth.py`, `bucketing.py`, `output.py`), `pyproject.toml` with a console-script entry point, and a 43-test `pytest` suite (including explicit acceptance tests mapping to README §4). Set up a local `.venv` for development and added `.gitignore`. Wrote `docs/USER_MANUAL.md` and linked it from `README.md`.

One real implementation finding along the way: Typer collapses a single-command app so it drops the subcommand name — fixed by adding an empty `@app.callback()`, which is Typer's documented way to keep `search` as an explicit subcommand (matching `reposcout search "<keyword>"` from the spec) instead of letting it collapse to `reposcout "<keyword>"`.

All 33 tasks passed except 8.4 (the manual live-API smoke test), which needed a real GitHub token I didn't have. The user generated a fine-grained personal access token (Public Repositories: read-only, no other permissions needed) and ran the smoke test themselves in their own terminal — using the interactive token prompt so the token was never typed into this conversation. It worked: a real search for "expense tracker" correctly returned "Showing top 50 of 234450 matching repos, 10 active among them — most recent entrant pushed 40 minutes ago", confirming the "top 50 of N" honesty wording works against live data. Task 8.4 marked done.

That live test also surfaced a genuine usability problem: the token prompt used stdlib `getpass`, which shows nothing at all while typing/pasting — giving no feedback on whether a paste worked. This directly caused a real paste-truncation issue during testing (the user's first two token attempts were silently corrupted and got rejected by GitHub as invalid). Fixed by switching to `pwinput`, a small drop-in replacement that echoes `*` per character (still never reveals the token) — updated `design.md`'s token-prompt decision, `proposal.md`'s dependency list, `docs/USER_MANUAL.md`'s wording, `auth.py`, and the corresponding tests. Full suite re-verified at 43/43 passing after the change.

Change `openspec validate --strict` still passes. Nothing pushed to `origin/main` yet (still deliberately deferred, per the earlier decision to push once a working version exists) — worth revisiting now that the tool is actually working end-to-end.

**Next step:** commit the implementation, consider pushing, and whenever ready, `/opsx:archive` to close out the change.

## 2026-10-03 — Housekeeping: first change archived (via a separate session)

A separate Claude Code session (running Claude Opus 5.5, outside this conversation) made two commits while this session was open: `8c3f964` ("Update user manual" — picked up this session's uncommitted Quick Start addition to `docs/USER_MANUAL.md` and committed it) and `a5dab7f` ("Archive reposcout-first-version and sync its specs" — ran `/opsx:archive`, moved the change to `openspec/changes/archive/2026-10-03-reposcout-first-version/`, and synced its three delta specs into `openspec/specs/github-auth/spec.md`, `openspec/specs/repo-search/spec.md`, and `openspec/specs/search-cache/spec.md`). Both commits are local only (not yet pushed to `origin/main`) as of this note.

This reverses the earlier decision (recorded above) to skip archiving since the assignment didn't require it — apparently decided otherwise in that other session. Noted here so this session's own record stays accurate; no action taken on it from here, just documented for continuity.

## 2026-10-03 (later) — Proposed: graceful API failure handling

The course instructor reviewed the project and suggested hardening it before the December demo: right now a GitHub rate-limit response or a network failure (no internet, DNS failure, timeout) hits code that expects a successful result, risking a crash with a raw traceback during a live, uncontrolled-network demo.

Ran `/opsx:propose` for a new, separate change `graceful-api-failure-handling` (deliberately not reopening the already-archived `reposcout-first-version`). Since the main specs now exist (per the housekeeping note above), this proposal correctly targets them as **Modified Capabilities** rather than writing fresh delta specs from scratch:
- MODIFIED the existing `github-auth` "Graceful rate-limit-exceeded handling" requirement to add a dedicated exit code (`2`), replacing the generic `1` it shared with other errors.
- ADDED a new `github-auth` requirement for network-failure handling (connection error or timeout, both explicitly — `requests.exceptions.Timeout` is not a subclass of `ConnectionError`, a real pitfall flagged in `design.md`), with its own exit code (`3`).
- Decided (user-approved) exit code scheme: `1` = generic error (e.g. invalid token), `2` = rate limit, `3` = network failure.

All 4 artifacts (`proposal.md`, `specs/github-auth/spec.md`, `design.md`, `tasks.md`) created and validated (`openspec validate --strict` passes). Nothing implemented yet.

**Next step:** run `/opsx:apply` to implement.

## 2026-10-03 (later, after apply) — Implemented, and HW4 begins

`/opsx:apply` completed all 8 tasks for `graceful-api-failure-handling`: added `NetworkError`, named exit codes (`2` rate-limit, `3` network failure, `1` generic), `network_error_message()`, wired both into `search`, and added CLI-level tests asserting the exact exit code for each. 47/47 tests passing. Committed (`e8fec34`) and pushed to `origin/main`.

A new assignment (HW4) followed: a "spike" — a time-boxed investigation producing an answer, not a feature — defined in a GitHub Issue titled "Your spike" in this repo. Before starting the formal spike work, the issue also flagged a real, separate bug worth a quick fix first:

**Rate-limit numbers were wrong in three places.** RepoScout only ever calls GitHub's *Search* endpoint, which has its own stricter, per-minute limits (10/minute unauthenticated, 30/minute authenticated) — distinct from the general "core" API's 60/hour and 5,000/hour limits, which RepoScout never actually hits. The code and docs had been using the core-API figures by mistake, meaning the unauthenticated rate-limit error message was telling users to go get a token when, since the real limit resets every minute, often just waiting briefly would have fixed it faster. Corrected in:
- `reposcout/auth.py`'s `rate_limit_message()` — unauthenticated branch now states 10/30 requests-per-minute correctly, and mentions that waiting briefly often resolves it, alongside the token option.
- `docs/USER_MANUAL.md`'s token section — same correction.
- `README.md` §5's "Rate limits" risk note — numbers corrected to the per-minute search-endpoint figures; left the rest of that paragraph (including the already-superseded "one follow-up call per repo" framing) untouched, since that reflects what was anticipated at the time the original spec was written, not a claim about the final build.

47/47 tests still passing after the fix.

**The actual spike** (separate from the above): "is `pushed_at` the last commit?" — `github.py` reads a repo's `pushed_at` from the Search API response and `output.py` prints it as "Last Commit," but these aren't guaranteed to be the same thing (the issue cites `twbs/bootstrap`, where `pushed_at` was 5 days newer than the actual last default-branch commit). Since the entire active/slowing/stale verdict rests on this field, the spike asks: across 50 repos from one live search, how often does `pushed_at` disagree with the real last-commit date (fetched via `/commits?per_page=1` per repo), and how many of those 50 change activity bucket as a result? Answer format: median drift in days + count of bucket flips. Evidence type: commit the script and the 50 rows of data.

**Next step:** fix committed, then start the formal spike workflow — `git switch -c hw4-spike`, log the question/answer-criteria, run the real experiment.

## 2026-10-03 (later) — HW4 spike: question and answer criteria (before running it)

On branch `hw4-spike`, created from `main` after the rate-limit fix above. Recording the question and what counts as an answer before doing the work, per the assignment's own instruction.

**Question:** How often does `pushed_at` (what `github.py` fetches and `output.py` labels "Last Commit") disagree with a repository's real last commit on its default branch, and how many repositories change activity bucket (active/slowing/stale, using the existing 90/365-day thresholds in `bucketing.py`) as a result of that disagreement?

**Method:** Take 50 repositories from one live GitHub search (reusing `reposcout`'s own search call). For each, fetch the real last commit via `GET /repos/{owner}/{repo}/commits?per_page=1` and record its commit date (using the committer date, i.e. `commit.committer.date` — the date the commit entered the branch — as the "real last commit" reference, rather than the author date, which can differ for rebased/amended commits). Record both `pushed_at` and the real last-commit date for every repo.

**What counts as an answer:** the median drift in days across the 50 repos (|pushed_at − real last commit|), and the count of repos (out of 50) whose activity bucket differs depending on which date is used.

**Evidence type (per the issue):** measured over data — commit the script and the 50 rows it produces.

This is not run yet. The actual numbers will be logged as a separate decision once the script has been run against live data.

## 2026-10-03 (later) — HW4 spike: the answer

Ran `spike/pushed_at_drift.py --fetch` against a live search for `"expense tracker"` (50 repos, `total_count=237753`), then analyzed the committed `spike/pushed_at_drift.csv`.

**Answer: median drift = 0.00 days. Bucket flips = 5/50.**

The distribution is bimodal, not smooth: 29/50 repos have `pushed_at` within seconds of the real default-branch last commit (a normal direct push), while 20/50 diverge by more than a day — and every one of those 20 diverges by more than 5 days, several by hundreds or thousands of days (worst case: `shamahoque/mern-expense-tracker`, 2,057 days ≈ 5.6 years). Nothing sits in between. The median lands at 0 because the near-zero cluster is the larger of the two, but that doesn't mean the field is reliable — it means a slim majority happen to push straight to their default branch, while a substantial minority have `pushed_at` reflecting push activity elsewhere in the repo (another branch, a bot, a tag) that has nothing to do with the default branch's real state.

This confirms the concern: `pushed_at` is not the same thing as "last commit," and for 10% of this sample the difference is large enough to flip the activity-bucket verdict RepoScout prints.

**Decision on what changes:** not the fetch strategy (switching to a real per-repo commit call would reintroduce the N+1-call cost the project deliberately avoided, and the drift pattern being bimodal — near-zero or huge — means no bucket-threshold tuning would catch the 5 flipped repos anyway). Instead, the measured number was added to README.md's existing "Activity is a proxy, not a fact" caveat, turning a previously vague acknowledgment into an evidenced one.

**Next step:** push `hw4-spike` and open the PR (merge commit, keep the branch).

**Follow-up considered and deferred:** whether to switch from `pushed_at` to a real per-repo commit-date fetch outright, now that it's clear the commits endpoint is a *core* API call (60/hour unauthenticated, 5,000/hour authenticated) rather than governed by the tight *search* API limits (10-30/minute). For authenticated users the extra 50 calls/search would be trivial (~1% of budget); for unauthenticated users it would consume ~83% of their hourly core budget in a single search, and every search would get noticeably slower (51 sequential calls vs. 1) regardless of auth. Decided this is a real architecture trade-off deserving its own separate, properly-weighed decision later — not something a single 50-repo sample should settle on its own — so it's noted as an open question in the PR rather than acted on now.

## 2026-10-09 — HW4 grading feedback: the spike exposed a labeling bug too

The spike PR was graded "Complete" — numbers reproduced exactly from the committed CSV. The feedback also flagged a real inconsistency the spike itself had surfaced but not fixed: `output.py` still labeled the `pushed_at` column "Last Commit," even though the spike had just proven that's often not true. Two fixes were offered (rename the column, or compute the real date); chose the rename (Option A) — the bigger fix (Option B, discussed above) stays deferred for the reasons already logged.

Renamed the column from "Last Commit" to "Last Push" in `output.py` (flows into both the terminal table and the CSV automatically, since the CSV headers are derived from the same list). Updated the matching test assertion (`tests/test_output.py`), the example output in `docs/USER_MANUAL.md`, and the "Terminal results table" requirement in the current main spec (`openspec/specs/repo-search/spec.md`) to say "last push date" instead of "last commit date" — edited that main spec file directly rather than going through a formal OpenSpec change/sync cycle, since this is a small accuracy correction to existing behavior, not new behavior, consistent with how the earlier README/docs rate-limit corrections were handled. Left the original README's narrative demo text (§1/§3) untouched, since "last commit date" there is colloquial description of the original plan, not the literal column header. 47/47 tests still passing.

Committed directly to `main` (no branch/PR) per the user's choice, matching how the earlier rate-limit fix was handled — the grading feedback didn't call for a formal branch workflow the way the original spike assignment did.

Final step per the feedback ("check one repo you know well against it"): verifying the displayed "Last Push" date for `EnhancedJax/Bagels` (a repo from the spike's own sample) against GitHub's own UI.

## 2026-10-09 — HW5: the sentence and the expected value (before the test)

On branch `hw5-usable`. Per the session-5 slide for this project ("What you found in Homework 4... 5 of 50 landed in the wrong group... A few projects it calls active may not really have changed lately. A test would go red if...").

**Finished sentence:** A test would go red if RepoScout labels a repo "active" while its real last commit is actually more than 90 days old.

**Expected value, decided before any test runs:** `wisnukurniawan/Compose-Expense`, one of the 50 repos from the HW4 spike sample.
- `pushed_at` (what RepoScout actually displays/uses) = `2026-09-23T23:48:39+00:00` — under 90 days before the spike's `fetched_at` reference (`2026-10-03T10:42:05.733837+00:00`), so RepoScout currently buckets it **active**.
- Real last commit (what's actually true) = `2026-05-05T04:09:48+00:00` — about 151 days before that same reference, so the correct bucket is **slowing**.

**Where this came from:** both dates are recorded verbatim in `spike/pushed_at_drift.csv`, fetched live from GitHub's API during the HW4 spike (`pushed_at` from the search response, the real commit date from `/commits?per_page=1`) — not computed or guessed from RepoScout's own code. The day counts (~10 and ~151) and resulting buckets (active, slowing) were worked out by hand from those two recorded dates, not by running `classify_bucket()` and reading off its answer.

**Next step:** write a test asserting that classifying this repo's real last-commit date (not its `pushed_at`) correctly returns "slowing" — this is the test that currently doesn't exist anywhere in the suite.

## 2026-10-09 (later) — HW5: red, then green

Added `test_real_repo_compose_expense_is_slowing_not_active` to `tests/test_bucketing.py`, encoding the expected value logged above. Ran it once as written first — passed cleanly (8/8 in `test_bucketing.py`), confirming the test is correctly written against today's code.

**Red:** changed one line in `reposcout/bucketing.py` — `ACTIVE_THRESHOLD_DAYS = 90` → `ACTIVE_THRESHOLD_DAYS = 200` — then ran `pytest tests/test_bucketing.py -v`:
```
FAILED tests/test_bucketing.py::test_classify_bucket_boundaries[90-slowing]
FAILED tests/test_bucketing.py::test_real_repo_compose_expense_is_slowing_not_active
  AssertionError: assert 'active' == 'slowing'
2 failed, 6 passed in 0.22s
```
The new test failed exactly as expected (real last commit, at ~151 days, now falls under the widened 200-day "active" window). One existing boundary test failed too as expected collateral, since it shares the same constant.

**Green:** reverted the line back to `ACTIVE_THRESHOLD_DAYS = 90`, ran the full suite:
```
48 passed in 0.34s
```
The broken value was never committed — only the before/after test runs are recorded here, per this step's instruction.

**Next step:** step 6 — use the program once for real, on a keyword the user actually cares about; write the expectation before running, then what actually happened.

**Ideas noted for later (not acted on now):**
- GitHub's search matches keywords loosely (space-separated words, not an exact phrase), so multi-word searches can return loosely-related repos rather than close matches — worth tightening later.
- Interest in a more user-friendly interface eventually, possibly accessible as a web page rather than CLI-only.

## 2026-10-09 (later still) — HW5 step 6: expectation, before running

About to run `reposcout search "repo activity research"` for real, on a topic the user actually cares about (tied to the research direction noted in the 2026-09-24 explore-session entry).

**Expectation, written before running:**
- Total matches: likely under 50 — a niche, academic-sounding phrase, not a common project category.
- Activity mix: likely mostly **stale or slowing**, not active — phrases like this tend to match one-off research/thesis/course projects rather than actively maintained tools, unlike "expense tracker," which matched many actively-developed apps.
- Top result: probably not a polished, high-star mainstream tool — more likely something academic or experimental.

**Next step:** run it for real, then log what actually came out.

## 2026-10-09 (later still) — HW5 step 6: what actually happened

Ran `reposcout search "repo activity research"` for real (no `--refresh`, fresh query). Result: `total_count=76`, 50 repos fetched and shown, bucketed **9 active / 5 slowing / 36 stale**. Top result: `molyswu/hand_detection` (282 stars, stale).

**Comparison against the expectation logged above:**
- Total matches (expected under 50): **wrong** — actual was 76. Not a code bug — several of the 50 results (`hand_detection`, the `fluxion` wifi-cracking tools, etc.) are clearly unrelated to "repo activity research" as a topic, matching only on stray individual words. This is the exact "GitHub matches loosely" issue already noted above as deferred work, now with concrete real-world evidence behind it.
- Activity mix (expected mostly stale/slowing): **correct** — 82% of results (41/50) were stale or slowing, only 9/50 active.
- Top result (expected not polished/mainstream): **correct** — 282 stars, stale, a research-adjacent tool, not a popular actively-maintained project.

Two of three predictions held; the one miss reinforces an already-known, already-deferred issue rather than surfacing a new one. Nothing about this run suggested a RepoScout bug — the tool behaved exactly as designed, the mismatch is in GitHub's search semantics vs. a strict phrase match, which this project doesn't currently try to fix.

**HW5 is now functionally complete** (steps 2-6 all done and logged in order). Remaining: push `hw5-usable` and open the PR.

## 2026-10-17 — HW6: whole-repo review, review 1 of N ("names that aren't in the spec")

On branch `hw6-review`. HW6 asks for specialised reviews of the whole repository (not a diff), one kind of problem per review, each review plus its fix in its own commit. Starting list = the session-6 slides.

**Review 1 — names that aren't in the spec.** Went through every module-level name, constant, exception, and user-visible behaviour in `reposcout/*.py` and checked each against `openspec/specs/*/spec.md` (then the archived `design.md` where the spec was silent).

Findings and what was done:
- **`NetworkError`, `RATE_LIMIT_EXIT_CODE = 2`, `NETWORK_ERROR_EXIT_CODE = 3`** were in the code but not in the main specs. Cause: the `graceful-api-failure-handling` change was fully implemented (8/8 tasks) but never archived, so its delta spec never reached `openspec/specs/github-auth/spec.md`. Fixed by archiving it (`openspec archive graceful-api-failure-handling -y` → `openspec/changes/archive/2026-10-17-graceful-api-failure-handling/`), which synced the exit-code-2 rate-limit requirement and the new network-failure requirement into the main spec.
- **SHA-256-hashed cache filenames** (`cache.py` `cache_path()`) — an agent-invented detail that's in neither the spec nor the design ("one JSON file per normalized query" said nothing about naming). Kept it, since using the raw keyword as the filename would break for keywords with `/`, `:`, `?` etc. (especially on Windows). Written into the `search-cache` spec's "Cache storage isolation per query" requirement so the behaviour is now specified instead of implicit.
- Checked and fine (already covered by spec or design): `PER_PAGE`, the thresholds, `BucketedRepo`/`CacheEntry`/`SearchResult`, `GitHubAPIError`, the `"skipped"` config key, `slugify_keyword`, 429 treated as rate limit.
- Left as-is (minor, not worth spec text): `timeout=30` in `github.py`, and the "GitHub rejected the request as unauthorized" branch for a 401 with no token.

**Noticed during this review but belonging to later reviews (not fixed here):**
- An invalid `GITHUB_TOKEN` *env var* goes through the "saved token" recovery path: the message says "Your saved GitHub token…", the replacement is saved to config, but the env var still wins on the next run, so the user is re-prompted every time. The spec only covers recovery for a *saved* token.
- `handle_invalid_token()` prints "Your saved GitHub token appears invalid or expired." and then the prompt repeats the same sentence.
- `slugify_keyword()` doesn't strip filename-unsafe characters, so e.g. `reposcout search "c++/qt"` would try to write `c++/qt-report.csv` into a non-existent subdirectory and crash.

Specs validate (`openspec validate --specs --strict`), 48/48 tests passing. No code changed in this review.

## 2026-10-17 — HW6 review 2: "patched where it broke, not where it's wrong"

**Looked at:** the git history first — no fix-on-fix chains (only five code commits, and each earlier fix, e.g. the rate-limit numbers and the "Last Push" rename, was made at the root and everywhere at once). The pattern was in the code instead: `github.py`'s error handling enumerated exactly the failure cases that had come up so far (401; 403 with `X-RateLimit-Remaining: 0`; 429; then `ConnectionError` and `Timeout` added by the graceful-failure change), and anything else fell through to `response.raise_for_status()` / `response.json()`. The actual rule, written in the first-version `design.md`, is "never let a raw `requests` exception or stack trace reach the user" — the code never implemented that rule, only its known instances.

**Evidence (probe run through the real CLI, HTTP mocked):** HTTP 422, HTTP 500, a 403 *secondary* rate limit (`Retry-After` header, remaining ≠ 0 — a real GitHub behaviour, plausible during a live demo), and a 200 with a non-JSON body (e.g. a captive-portal page) — all four crashed with a raw `HTTPError` / `JSONDecodeError` traceback.

**Fix (at the rule, not a fifth special case):**
- `_handle_error_response()` now translates *every* non-OK response into a typed error: 401 → `InvalidTokenError`, rate limit → `RateLimitExceeded`, anything else → base `GitHubAPIError("GitHub returned an error (HTTP <status>): <message>")`. No more `raise_for_status()`.
- Rate-limit detection moved into `_is_rate_limited()`, which states GitHub's actual rule: primary (remaining = 0) or secondary (403/429 with `Retry-After`). `_parse_reset_time()` uses `Retry-After` when present.
- A non-JSON success body raises `GitHubAPIError` too.
- `cli.py` catches `GitHubAPIError` (after the specific subclasses) → prints the message, exit code `1`.
- Network-error catching left as `ConnectionError` + `Timeout` (not broadened to `RequestException`) — that was a deliberate, documented decision in the graceful-failure design, not a symptom patch.
- Added the rule to `openspec/specs/github-auth/spec.md` as a new requirement.

Tests: +7 (secondary limit; 422/500/403/502 → `GitHubAPIError`; non-JSON body; CLI-level 422 → clean message, exit 1). 55/55 passing. Probe re-run: all four cases now end cleanly (secondary limit → exit 2, others → exit 1).

Note: the fix added a second copy of the `GitHubAPIError` handler to `cli.py`'s nested retry block, which already duplicated the rate-limit/network handlers — that duplication is for review 3 ("a copy instead of a change").

## 2026-10-17 — HW6 review 3: "a copy instead of a change"

**Looked for:** units that do almost the same job under different names, across all of `reposcout/`, `tests/`, and `spike/`.

**Found and merged (one kept, the copy removed):**
- **The CLI's error handling, twice.** `cli.py` handled `RateLimitExceeded` and `NetworkError` once for the first search and again, copied, in a nested `try` for the retry after a rejected token (and review 2 had just added a second copy of the `GitHubAPIError` handler there too). Moved the "search, and on a rejected token offer re-entry once and retry" logic into `_fetch_with_token_recovery()`, which turns both token failures into a `GitHubAPIError` with the same messages as before. `search` now has one set of handlers.
- **`APP_NAME = "reposcout"`** was defined separately in `auth.py` and `cache.py` (if one ever changed, the cache and config would land in differently named directories). Now defined once in `reposcout/__init__.py` and imported.
- **Keyword normalization, twice.** `output.slugify_keyword()` had its own regex for strip + collapse whitespace + `lower()`, next to `cache.normalize_query()` doing the same with `casefold()`. The `repo-search` spec says the CSV filename comes from the *normalized* keyword, so `slugify_keyword()` is now `normalize_query(keyword).replace(" ", "-")`. Only visible difference is casefold vs. lower for a few non-ASCII letters (e.g. `ß` → `ss`), which now matches the cache key's rule.
- **Table row vs. CSV row.** `render_table()` and `write_csv()` built the same six-field row separately (only the missing-language placeholder `-` vs. empty differs, plus the CSV's extra URL). Both now use one `_row()` helper, so a column change can't land in only one of them, which would have mattered for the "Last Commit" → "Last Push" rename.
- **Saving the token choice, twice.** `resolve_token()` and `handle_invalid_token()` each had their own "save the token, or remember the skip" code. Now one `_remember_choice()` does it.
- **The "invalid or expired" sentence, twice.** `handle_invalid_token()` printed it and then the prompt text repeated it, so users saw it twice in a row. The prompt now just says "Enter a replacement token (leave blank to skip): ".
- **Test fixtures, three copies.** `_search_payload`/`_payload` and `_item` were defined separately in `test_cli.py`, `test_github.py`, and `test_acceptance.py`. Now one copy in `tests/helpers.py`.

**Checked and deliberately left:** `spike/pushed_at_drift.py`'s `_fetch_real_last_commit()` builds its own auth headers and parses dates like `github.py` does. Left alone because it's the frozen HW4 evidence script that produced the committed CSV, and it already reuses `search_repositories()` and `classify_bucket()` for everything that touches RepoScout's own logic.

The rejected-token retry path in `cli.py` had no CLI-level test, so before refactoring it I ran a probe and then added 2 tests: replacement accepted (retried with the new token, message shown once) and replacement rejected (clean exit 1). 57/57 passing.

## 2026-10-17 — HW6 review 4: "errors that disappear"

**Looked for:** `except Exception`, bare `except: pass`, and code that returns `None` or `{}`, or falls back to a default, after something went wrong, across `reposcout/` and `spike/`. There's no `except Exception` or bare `except` anywhere. Every `except` names specific exception types, so the search turned to *fallbacks*: places where a failure quietly becomes a normal-looking value.

**Confirmed by probe through the real CLI (HTTP mocked) before fixing:**
1. **Corrupted config file → the saved token silently disappears.** `auth._load_config()` returned `{}` on any parse or read error. The user was then told "No GitHub token found", and if they pressed Enter, `{"skipped": true}` permanently overwrote the token they thought was saved. A config file holding valid JSON that isn't an object (e.g. `["x"]`) crashed on `.get`. **Fix:** still continue with an empty config, but print a warning to stderr naming the file and the reason. Non-object JSON is treated the same way.
2. **A 200 response without `items` → "0 repos found".** `github.py` read `payload.get("items", [])` and `payload.get("total_count", len(repos))`, so any unexpected success body looked like a real empty search (plus a header-only CSV). This is the slide's example almost exactly. **Fix:** the required fields are read with `[...]`, and a missing or wrong-typed field raises `GitHubAPIError("...response RepoScout doesn't understand...")`, which exits with 1. `item.get("language")` stays, because `null` is GitHub's normal value for "no language detected".
3. **GitHub's `incomplete_results: true` was dropped.** GitHub sets it when its search times out partway through. RepoScout showed the partial results as if complete. **Fix:** `SearchResult.incomplete` → a warning line after the verdict. The flag is stored in the cache entry (old entries without it read as complete), so the warning also appears on cache hits.
4. **A rate limit with no reset headers invented a reset time.** `_parse_reset_time()` fell back to `now`, so the message said "Resets at <right now>". **Fix:** `reset_at` is `None` when unknown, and the message says GitHub didn't say when it resets.

**Checked and deliberately kept:**
- `cache.read_cache()` returning `None` on a corrupted cache file. The `search-cache` spec *requires* this to be silent ("self-heals"). It loses nothing, since the data is just refetched.
- `_handle_error_response()` falling back to an empty detail when an error body isn't JSON. The error is still raised, with the HTTP status.
- The spike script crashes loudly on any error (`raise_for_status()`, `[0]`), which is correct for a one-off measurement.

Specs updated: `github-auth` (config warning; unknown reset time; malformed response counts as an API error) and `repo-search` (new "Incomplete search results are flagged" requirement). Tests: +9, 66/66 passing.

**Seen while probing, for a later review:** `humanize.naturaltime` rounds 16 days to "a month ago" in the verdict line.

## 2026-10-17 — HW6 review 5: "things nobody chose" — dependencies

The three questions from the slide, asked of every package in `pyproject.toml` (6 runtime, 2 dev, plus the `setuptools` build backend).

**1. Does it exist, and is it the real package?** Checked each name against PyPI's JSON API (`https://pypi.org/pypi/<name>/json`): all 9 exist and are the long-established projects their names suggest. Each has years of releases and a source repo under the expected owner: `psf/requests`, `fastapi/typer`, `astanin/python-tabulate`, `python-humanize/humanize`, `tox-dev/platformdirs`, `asweigart/pwinput`, `pytest-dev/pytest`, `getsentry/responses`, `pypa/setuptools`. None is a look-alike name.
- `pwinput` got a closer look: it's the smallest (4 releases), it was added by the agent mid-project (the `getpass` → `pwinput` switch), and it handles the GitHub token. Its author, Al Sweigart (*Automate the Boring Stuff*), is well known. Read the installed source (one 154-line file): it imports only `sys`, `msvcrt` / `tty` + `termios`, and `getpass`, and writes only to `sys.stdout`. No network, files, or subprocesses, so the token goes nowhere but back to RepoScout.

**2. Is it used?** Yes, all 8 non-build packages are imported by our code (`requests` in `github.py` and the spike, `typer` in `cli.py`, `tabulate` + `humanize` in `output.py`, `platformdirs` in `auth.py` + `cache.py`, `pwinput` in `auth.py`, `pytest` + `responses` in `tests/`). Nothing imported is undeclared: every other import is stdlib, `reposcout` itself, or the local `tests/helpers.py`.

**3. Is it pinned to one exact version?** **No** — every entry was `>=` (a minimum only), so a fresh `pip install .` would take whatever was newest that day: an untested version, or a compromised new release. **Fix:** pinned each with `==` to the exact version in the dev `.venv` that the 66 tests pass on: `requests==2.34.2`, `typer==0.27.2`, `tabulate==0.10.0`, `humanize==4.16.0`, `platformdirs==4.11.12`, `pwinput==1.0.3`, `pytest==9.1.1`, `responses==0.26.3`, and the build backend `setuptools==84.0.0`. Verified in a brand-new, throwaway venv: `pip install ".[dev]"` installed exactly those versions, 66/66 tests passed there, and the installed `reposcout --help` command ran.

**Not done, noted:** the packages *our* dependencies pull in (`urllib3`, `certifi`, `idna`, `charset-normalizer`, `rich`, `shellingham`, `colorama`, `markdown-it-py`, `mdurl`, `Pygments`, `annotated-doc`, …) are still chosen by those packages' own version ranges, not by us. Pinning those too means a lock file (ideally with hashes, e.g. via `pip-tools`' `pip-compile --generate-hashes`), which would add a new tool and a new install step. Left as a decision for later rather than slipped in here.

## 2026-10-17 — HW6 review 6: dead code

**Method:** listed every function, class, method, and module-level constant in `reposcout/`, `spike/`, and `tests/helpers.py`, and counted references to each name in app code and in tests separately. Since dead code also hides in fields nobody reads, parameters nobody passes, and files that no longer do anything, those were checked too.

**Only name with zero callers: `cli._main`. Not dead.** It's the empty `@app.callback()` that Typer calls itself. It keeps `search` an explicit subcommand (see the 2026-09-24 implementation entry). Every other name is used by app code, or by tests only where the name is itself a test helper.

**Removed:**
- **`__version__ = "0.1.0"`** in `reposcout/__init__.py`: read by nothing (no `--version` flag, `pyproject.toml` hardcodes its own `version = "0.1.0"`). Worse than unused, because it was a second copy of the version that would silently drift on the next release.
- **`CacheEntry.fetched_at`**: set on every cache read, never read by anyone. The `fetched_at` stored in the cache *file* is still used (the 24h expiry check inside `read_cache()`); only the dataclass field that passed it outward was dead.
- **`bucket_repos(..., now=...)` parameter**: never passed, by app or tests. (`classify_bucket`, `read_cache`, `write_cache`, and `format_verdict` keep their `now` parameters, because tests use them to pin the clock.)
- **`repo_item(..., language=...)` parameter** in `tests/helpers.py`: introduced in review 3 when merging the three copies, but no test passes it, so a dead option I'd just created.
- **`openspec/specs/.gitkeep` and `openspec/changes/archive/.gitkeep`**: placeholders `openspec init` creates so git keeps empty directories. Both directories now hold real content, so the files did nothing. (`openspec validate` / `openspec list` still work.)

**Checked and kept:**
- `if __name__ == "__main__": app()` in `cli.py`: nothing documents `python -m reposcout.cli` (the installed `reposcout` command is the entry point), but it's the standard two lines that make the module runnable directly. Harmless.
- The `token is None` branch in `_fetch_with_token_recovery()` (a 401 with no token sent): GitHub's search shouldn't return that, but it's a 2-line guard on an external API we don't control, and it produces a clean message instead of a confusing re-prompt.
- Exception message strings on `RateLimitExceeded` / `InvalidTokenError` / `NetworkError`: the CLI prints its own messages for these, so the strings aren't shown to users. They still appear in a traceback or a debugger, which is what exception messages are for.

66/66 tests passing, specs validate.

## 2026-10-17 — HW6 review 7: the same feature, built twice under different names

Review 3 merged *copied code* (near-identical functions). This review looked one level up: the same *behaviour or rule* implemented in two places, even where the code doesn't look alike.

**Found and fixed:**
- **The "active" rule, stated twice.** `bucketing.py` defines it as `ACTIVE_THRESHOLD_DAYS = 90`. `output.py` restated it in words, hardcoded, in the verdict: "active in the last 3 months". Evidence: re-ran the HW5 red experiment (threshold → 200) and the verdict read "1 repos found, 1 active in the last 3 months — most recent entrant pushed 5 months ago", contradicting itself. **Fix:** `bucketing.active_window_text()` derives the wording from the threshold ("3 months" for 90, "6 months" for 180, "200 days" when it isn't a whole number of 30-day months), and the verdict uses it. The README/spec demo wording ("active in the last 3 months") is unchanged at today's value. +3 tests.
- **Two README §4 acceptance criteria tested twice.** `tests/test_cli.py` had `test_second_search_within_cache_window_makes_zero_api_calls` and `test_zero_match_search_prints_message_and_writes_headers_only_csv`, which test exactly what `tests/test_acceptance.py` already tests (same CLI invocation, same mocks, same assertions) under different names. Kept the `test_acceptance.py` versions, because they quote the README criterion they encode, and removed the `test_cli.py` copies.

**Two implementations, deliberately both kept (now documented):**
- **Sorting by stars happens twice:** GitHub's `sort=stars&order=desc` in `github.py`, and `rank_by_stars()` locally. They aren't the same job. GitHub's sort decides *which* 50 repos are fetched (it can't be dropped). The local sort owns the *display* order, so the ranks shown always agree with the star counts shown, whatever order the API or an old cache entry returned. Added that explanation to `rank_by_stars()`'s docstring so the next reader doesn't "fix" it.
- **Two error texts per API error** (each exception's own message vs. `auth.rate_limit_message()` / `auth.network_error_message()`): one is for debugging/tracebacks, the other for users. Reviewed in review 6, not repeated here.
- **The spike's own commit fetch** (`spike/pushed_at_drift.py`): calls a different endpoint (`/commits`), and it's frozen HW4 evidence (see review 3).

Test count: 66 − 2 duplicates + 3 new = 67, all passing.

## 2026-10-17 — HW6 review 8: the quiet default

**Looked for:** every `.get(key, default)`, `x or default`, default parameter value, and `os.environ` lookup in `reposcout/`. For each one, asked: is a missing value really allowed here, or is it a bug that the default turns into a decision nobody made?

**Fixed (default → required, so a mistake becomes an error):**
- **`search_repositories(keyword, token=None)`**: a caller that forgot the token silently ran *unauthenticated*, at GitHub's 10-requests-per-minute limit instead of 30, with no sign of why. All app callers passed it, but 5 tests relied on the default without saying so. Now `token` must be passed (still `str | None`: `None` means "deliberately unauthenticated", stated by the caller). The tests now say `token=None` explicitly, and a test checks that omitting it is a `TypeError`.
- **`payload.get("incomplete_results", False)`** and **`item.get("language")`**: GitHub's search schema always sends both keys (`language` is *null* when no language is detected, which stays allowed). A missing key means the response isn't what we think it is, so both are now read with `[...]` and fall into review 4's "response RepoScout doesn't understand" error. Tests: missing key → `GitHubAPIError`; `language: null` → still fine.
- **`incomplete` defaulting to `False` in four places**, all added by me in review 4: `SearchResult.incomplete`, `CacheEntry.incomplete`, `write_cache(..., incomplete=False)`, `_emit_results(..., incomplete=False)`. Each default meant a future caller that forgot the flag would silently report partial results as complete, the exact silence review 4 removed. All four are now required. Also `raw.get("incomplete", False)` when reading the cache: an entry missing the key was *assumed* complete. Now that's a cache miss, so the entry is refetched instead of guessed (costs at most one API call per pre-today entry, and those expire within 24h anyway). +1 test.
- While in the error path: `response.json().get("message", "")` would crash with `AttributeError` if an error body was JSON but not an object (e.g. a list). Now guarded. The message stays optional, since the HTTP status is the actual error. +1 test.

**Checked and kept, because the value really is optional:**
- `os.environ.get("GITHUB_TOKEN")`, `config.get("token")`, `config.get("skipped")`: the spec defines "not set" as a normal state for each.
- `response.headers.get("Retry-After" / "X-RateLimit-Reset" / "X-RateLimit-Remaining")`: GitHub sends these only sometimes. Missing → reset time reported as unknown (review 4), never invented.
- `now = now or datetime.now(timezone.utc)` (4 places): `None` explicitly means "the real clock". Tests pass a fixed time.
- `b.repo.language or missing_language`: a display placeholder for a legitimately null value, and the placeholder is a required keyword argument.
- `prompt_for_token(prompt_text=PROMPT_TEXT)`, `--refresh` defaulting to off: ordinary, intended defaults.
- `timeout=30` in `requests.get`: an explicit value, not a fallback (the opposite of the slide's `timeout=0` example).

73/73 tests passing.

## 2026-10-17 — HW6 review 9: what should not be in git

Checked the **whole history** (all branches, every commit), not just the current tree, because a `git rm` leaves a file in every earlier commit and getting it out means rewriting history (e.g. `git filter-repo`).

**Findings: nothing that shouldn't be there was ever committed, so no history rewrite was needed.**
- **Large / raw data files:** listed every path ever added and the size of every blob in history. The biggest object is `AGENTS.md` itself (~52 KB). Never committed: `.venv/`, `__pycache__/`, `*.egg-info/`, `build/`, the generated `*-report.csv` files (all were already in `.gitignore`), and RepoScout's cache and token config (which by design live outside the repo, in the OS user cache/config dirs via `platformdirs`).
- **Keys / tokens:** searched every diff in history for GitHub token formats (`ghp_`, `gho_`, `ghu_`, `ghs_`, `ghr_`, `github_pat_`), other common key shapes (`sk-…`, AWS `AKIA…`, `BEGIN … PRIVATE KEY`), and any `token`/`password`/`secret`/`api_key` assigned a literal. No match for a real key. The only literals are test fakes (`"bad-token"`, `"ghp_abc"`, `"saved-token"`) and the placeholder `ghp_your_token_here` in the manual. The real token the user created for the HW1 smoke test was entered only through the interactive prompt, never typed into a file or this conversation (see the 2026-09-24 entry), and it isn't in history.
- **Real people's data:** no email addresses in any file content. Commit authors use GitHub `noreply` addresses. No personal file paths (`C:\Users\…`, `/home/…`). `spike/pushed_at_drift.csv` contains 50 public GitHub repo names (`owner/repo`) and their public push/commit dates. Kept: it's public metadata, it's the HW4 evidence the grader re-runs, and it holds nothing beyond what github.com shows anyone. `AGENTS.md` mentions the user's possible master's-thesis direction, which is project context the user chose to record, not personal data.

**Fixed, as prevention:** `.gitignore` only covered build output and reports. A `.env`, a private key, or Claude Code's per-user `.claude/settings.local.json` (created when permissions are approved locally) would have been picked up by an ordinary `git add -A`, as used throughout this project. Added `.env`, `.env.*`, `*.pem`, `*.key`, `id_rsa*`, `id_ed25519*`, `.claude/settings.local.json`. Verified with `git check-ignore` that these are now ignored, that files which belong in git (`spike/pushed_at_drift.csv`, `openspec/config.yaml`, the shared `.claude/skills/…`) are not, and (`git ls-files -ci --exclude-standard` → empty) that no already-tracked file is newly matched.

## 2026-10-17 (later) — HW6: pushed, PR opened by the user

All 9 reviews done (one commit each, `23a34d4` … `4180892`). Final state: 73/73 tests passing (up from 48), `openspec validate --specs --strict` passes, no active OpenSpec changes.

Pushed `hw6-review` to `origin`. The PR couldn't be opened from this session because the GitHub CLI (`gh`) isn't installed on this machine. The user opens it in the browser (title "HW6: whole-repo review", with a description table summarising the 9 reviews) and merges it themselves with **"Create a merge commit"**, keeping the branch, as with HW4/HW5. (Optional for next time: `winget install GitHub.cli` + `gh auth login` would let the agent open PRs directly.)

**Open issues carried forward (found during the reviews, outside their scope, not fixed):**
- An invalid `GITHUB_TOKEN` env var goes through the *saved*-token recovery: the message says "saved", the replacement is saved to config, but the env var still wins next run, so the user is re-prompted every time.
- `slugify_keyword()` doesn't strip filename-unsafe characters: `reposcout search "c++/qt"` tries to write into a non-existent `c++/` directory and crashes.
- `humanize.naturaltime` rounds 16 days to "a month ago" in the verdict.
- Transitive dependencies (`urllib3`, `rich`, `certifi`, …) aren't locked. That would need a lock file, e.g. `pip-compile --generate-hashes`.
- Still open from HW5: GitHub's loose (non-phrase) keyword matching, and the idea of a friendlier/web interface.

**Next step:** user opens and merges the PR. Then pick from the open issues above.

## 2026-10-25 — Proposed: invalid `GITHUB_TOKEN` env var handling (open issue #1 from HW6)

HW6 PR merged into `main`. New branch `fix-env-token-recovery` from the updated `main`.

Fixing the first carried-forward issue: a rejected token from the `GITHUB_TOKEN` env var went through the *saved*-token recovery (wrong "saved" message, replacement saved to config, env var still wins next run → re-prompted every run). The fix changes specified behaviour, so it goes through a full OpenSpec loop (propose → apply → archive), unlike the earlier no-behaviour-change corrections (rate-limit numbers, "Last Push" rename) that edited the spec directly. No explore step: the only open decision was settled in conversation.

**Decision (user chose option A):** when the rejected token came from `GITHUB_TOKEN`, don't prompt and don't save anything. Print that the token in `GITHUB_TOKEN` is invalid or expired and to update or unset it, then exit `1`. Rejected: B (prompt for a one-run replacement, which would still ask every run until the variable is fixed) and C (make the saved token outrank the env var, which reverses the spec's resolution order, more than this bug needs). Saved-token recovery stays as is.

Ran `/opsx:propose` → change `env-token-invalid-handling` with `proposal.md`, a MODIFIED `github-auth` delta (new scenario on the "Invalid or expired saved token recovery" requirement), `design.md` (`auth.token_from_env()` instead of changing `resolve_token()`'s return type; report via the existing `GitHubAPIError` → exit `1` path), and `tasks.md` (reproduce with a failing test first). `openspec validate --strict` passes. Nothing implemented yet.

**Next step:** `/opsx:apply`.

## 2026-10-25 (later) — Implemented: invalid `GITHUB_TOKEN` env var handling

`/opsx:apply` completed all 6 tasks for `env-token-invalid-handling`.

**Red first:** added `test_rejected_env_var_token_says_fix_the_variable_without_prompting` (`tests/test_cli.py`) and ran it on the unchanged code. It failed for the expected reason: the prompt was invoked (`AssertionError('prompt should not have been invoked')`).

**Fix:** `auth.token_from_env()` + `auth.invalid_env_token_message()`, and one branch in `cli._fetch_with_token_recovery()` that raises `GitHubAPIError` with that message when the rejected token came from the env var (→ exit `1`, no prompt, nothing written to config, one API call). The two existing saved-token recovery CLI tests now clear `GITHUB_TOKEN` so they don't depend on the machine's environment. One paragraph added to `docs/USER_MANUAL.md`.

76/76 tests passing (+3), `openspec validate --strict` passes.

**Next step:** `/opsx:archive` (writes the new scenario into `openspec/specs/github-auth/spec.md`), then push and open a PR.

## 2026-10-25 (later) — Archived: `env-token-invalid-handling`

`/opsx:archive`: all 4 artifacts and 6/6 tasks done. Synced the delta into `openspec/specs/github-auth/spec.md` (the "Invalid or expired saved token recovery" requirement now covers the env-var case, with a new scenario). Verified the main spec's requirement matches the delta exactly, and `openspec validate --specs --strict` passes. Change moved to `openspec/changes/archive/2026-10-25-env-token-invalid-handling/`. No active changes left.

Open issue #1 from the HW6 list is closed. Remaining: #2 `slugify_keyword()` unsafe filename characters, #3 `naturaltime` rounding, #4 transitive-dependency lock file, #5 loose keyword matching, #6 friendlier/web interface.

**Next step:** push `fix-env-token-recovery` and open a PR.

## 2026-10-25 (later) — Proposed: safe CSV filenames (open issue #2)

PR #7 (`fix-env-token-recovery`) merged by the user. New branch `fix-csv-filename-chars` from the updated `main`. Going forward: one branch and one PR per issue, each branched from `main` after the previous PR is merged (both append to `AGENTS.md`, so parallel branches would conflict there).

**Probe on the current code (Windows), before planning:** `csv_filename("c++/qt")` → `c++/qt-report.csv` → `FileNotFoundError` (raw traceback). `csv_filename("c#: tools")` → `c#:-tools-report.csv`, which "succeeds" but leaves only a file named `c#`: the `:` makes NTFS write the CSV into a hidden alternate data stream.

**Decisions (agreed with the user, no explore needed):** (1) unsafe = characters invalid on Windows (`< > : " / \ | ? *`) + control characters; letters (incl. non-ASCII), digits, `+ . _ -` kept. (2) Each run of unsafe characters/whitespace → one hyphen, collapse `--`, trim `-`/`.` at the ends (`"c++/qt"` → `c++-qt-report.csv`). (3) Nothing left (`"???"`) → `search-report.csv`. Silent overwrite on filename collision stays, as the spec already accepts.

Ran `/opsx:propose` → change `safe-csv-filename` (MODIFIED `repo-search` "CSV export" requirement with 3 new scenarios). `openspec validate --strict` passes. Nothing implemented yet.

**New open issue #7 (raised by the user, deliberately not part of #2):** dated or versioned report files, so re-running a search doesn't overwrite the earlier report. The user suggested `v1`/`v2`. Suggested instead: a date stamp (`expense-tracker-report-2026-10-25.csv`), possibly behind an opt-in flag so the README's default `expense-tracker-report.csv` stays. Trade-offs: files pile up in the working directory; it changes spec/README-defined behaviour; re-runs within 24h come from the cache, so a new file would often duplicate the last one. It would also suit the thesis idea (snapshots over time). A good candidate for `/opsx:explore`, since there's a real design question.

**Next step:** `/opsx:apply`.

## 2026-10-25 (later) — Implemented: safe CSV filenames

`/opsx:apply` completed all 5 tasks for `safe-csv-filename`.

**Red first:** a CLI test (`"c++/qt"` → `c++-qt-report.csv` in the working directory, no `c++/` folder) failed with the same `FileNotFoundError` as the probe, and 6 of the 8 new `slugify_keyword()`/`csv_filename()` unit cases failed. The tab and Hungarian cases already passed; they're kept as guards so the fix can't break them.

**Fix:** `slugify_keyword()` in `reposcout/output.py` still builds on `normalize_query()`, then replaces each run of Windows-invalid characters, control characters, and whitespace with one hyphen, collapses `--`, trims `-`/`.` at the ends, and falls back to `"search"`. One sentence added to the CSV paragraph of `docs/USER_MANUAL.md`.

Re-ran the Windows probe: `c++-qt-report.csv`, `c#-tools-report.csv`, `search-report.csv` are all written as normal visible files (no more hidden NTFS stream for `:`). 85/85 tests passing (+9), `openspec validate --strict` passes.

**Next step:** `/opsx:archive`, then push and open a PR.

## 2026-10-25 (later) — Archived: `safe-csv-filename`

`/opsx:archive`: all 4 artifacts and 5/5 tasks done. Synced the delta into `openspec/specs/repo-search/spec.md` (the "CSV export" requirement now states the filename-safety rule and the `search-report.csv` fallback, with 3 new scenarios). Verified the main spec's requirement matches the delta exactly, and `openspec validate --specs --strict` passes. Change moved to `openspec/changes/archive/2026-10-25-safe-csv-filename/`. No active changes left.

Open issue #2 closed. Remaining: #3 `naturaltime` rounding, #4 transitive-dependency lock file, #5 loose keyword matching, #6 friendlier/web interface, #7 dated/versioned report files.

**Next step:** push `fix-csv-filename-chars` and open a PR.

## 2026-10-25 (later) — Proposed: verdict time rounded down (open issue #3)

PR #8 (`fix-csv-filename-chars`) merged by the user. New branch `fix-verdict-time-rounding` from the updated `main`.

**Probe on the current code:** `humanize.naturaltime` rounds to the *nearest* unit, often up: 15 days → "15 days", 16 days → "a month ago", 46 days → "2 months", 89 days → "3 months", 364 days → "a year", and under a day too (119 s → "2 minutes", 23h59m → "a day"). Two consequences beyond inexactness: (a) the verdict can contradict itself, since an 89-day-old repo is *active* and a 100-day-old one isn't, but both print "3 months ago" (so `0 active in the last 3 months — most recent entrant pushed 3 months ago` is possible); (b) the spec/manual example "pushed 2 weeks ago" can't happen, because humanize never says weeks.

**Decision (user chose option A, no explore needed):** always round down, with natural units: "just now" < 1 min, minutes, hours, days < 14 days, weeks < 90 days, 30-day months < 365 days, then years + months. Rejected B: exact days under a year (precise but less natural). Because it never rounds up, an active repo never shows "3 months". Our own ~20-line function replaces humanize (it has no round-down option), so `humanize` is removed from the dependencies.

Ran `/opsx:propose` → change `verdict-time-round-down` (MODIFIED `repo-search` "One-line verdict summary" requirement, 3 new scenarios). `openspec validate --strict` passes. Nothing implemented yet.

Side question from the user, answered in conversation: subagents can be used as small "teams" (each reports back to the main agent; they don't freely discuss). Most useful here: a fresh reviewer agent for a finished change, a spec-only test writer, parallel research on independent questions (e.g. #4 and #5), a devil's advocate during explore (#7). Not worth it for small, clear fixes.

**Next step:** `/opsx:apply`.

## 2026-10-25 (later) — Independent review of the plan, then implemented: verdict time rounded down

**First use of a reviewer subagent.** At the user's request, before applying, a fresh general-purpose agent (no access to this conversation, read-only) reviewed the `verdict-time-round-down` plan and searched the repo for anything else the change must touch. It found no blocking problems and verified every expected value in `tasks.md` by hand. Its findings, all folded into the plan before applying (commit `061fc67`):
- The spec said "years plus any remaining whole months" while design/tasks capped the months at 11 → spec now says "(at most 11)", with a new 729-day scenario.
- `format_verdict()` already had a local variable named `time_ago`, which would shadow the new function (`UnboundLocalError`) → renamed to `pushed_ago`.
- The proposal didn't mention the smaller wording changes ("a day ago" → "1 day ago"; 14–15 days → "2 weeks ago") → added.
- Missing boundary tests (plurals for minutes/hours, flooring inside an hour, a 395-day month boundary, −1 s, 13 d 23 h) → added. The 400-day case already passed under humanize, so it's noted as a guard, not evidence.
- Singular forms and the clock-skew → "just now" rule were only in design.md → added to the spec.
- Outside the plan: the gitignored `reposcout.egg-info/` still listed humanize, and a stale gitignored `build/` copy still imported it → refreshed with `pip install -e ".[dev]"` and removed `build/`.

**Implementation (`/opsx:apply`, 6/6 tasks):** red first. The 16- and 89-day verdict tests failed on the old code ("a month ago" / "3 months ago"; 100 days already read "3 months ago" and stays as a guard), and the boundary tests failed at import. Added `time_ago()` (+ a `_count()` singular/plural helper) in `reposcout/output.py`, removed `humanize` from `output.py` and `pyproject.toml`, and added one note to `docs/USER_MANUAL.md`. A whole-repo grep finds `humanize` only in this change's planning docs. The installed `reposcout --help` works. 115/115 tests passing (+30), `openspec validate --strict` passes.

**Next step:** `/opsx:archive`, then push and open a PR.

## 2026-10-25 (later) — Archived: `verdict-time-round-down`

`/opsx:archive`: all 4 artifacts and 6/6 tasks done. Synced the delta into `openspec/specs/repo-search/spec.md` (the "One-line verdict summary" requirement now states the round-down rule, singular forms, and clock skew → "just now", with 4 new scenarios). Verified the main spec's requirement matches the delta exactly, and `openspec validate --specs --strict` passes. Change moved to `openspec/changes/archive/2026-10-25-verdict-time-round-down/`. No active changes left.

Open issue #3 closed. Remaining: #4 transitive-dependency lock file, #5 loose keyword matching, #6 friendlier/web interface, #7 dated/versioned report files.

**Next step:** push `fix-verdict-time-rounding` and open a PR.

## 2026-10-25 (later) — Decision: open issue #4 (lock file) deferred

PR #9 (`fix-verdict-time-rounding`) merged by the user. New branch `fix-keyword-matching` from the updated `main`.

Discussed #4 (indirect dependencies aren't locked) with the user. The direct dependencies are pinned with `==`, but they declare ranges for their own dependencies (e.g. `requests` → `urllib3>=1.26,<3`, `certifi>=2023.5.7`; `typer` → `rich>=13.8.0`), so a fresh install takes the newest allowed versions on that day (today's `.venv`: `urllib3 2.8.0`, `certifi 2026.7.22`, `rich 15.0.0`, not recorded anywhere). A lock file (`pip-compile --generate-hashes` from `pip-tools`) would pin every package with hashes. Only the developer needs `pip-tools`; users would run plain `pip install -r requirements.lock`. That makes the environment match the lock exactly (downgrading e.g. a newer `rich`), which is fine in a project-specific venv but intrusive in a system-wide Python.

**Decision (user): deferred.** Benefit small for a project this size (direct deps pinned; indirect ones are large, well-maintained packages) vs. a new tool, an extra install step, and a file to regenerate on every update. Ranked below #5 and #7, which change what users actually see. Stays on the open-issues list. The user also asked whether an agent could help decide. Not needed here, since the answer was already clear; debate-style agents are better spent on #5/#7.

Remaining open issues: #4 (deferred), #5 loose keyword matching (next, starting with `/opsx:explore`), #6 friendlier/web interface, #7 dated/versioned report files.

## 2026-10-25 (later) — Explore + propose: search by relevance (open issue #5)

**Clarification from the user (important for future sessions):** RepoScout is a class project, not thesis work. The 2026-09-24 entry's note about a *possible future* thesis use was over-weighted in this session's reasoning (it was cited as a reason for decisions). Don't treat it as a goal or a constraint.

**Explore findings (live GitHub probes via PowerShell; Python `requests` in the agent's sandbox fails TLS verification, likely the sandbox proxy):**
- GitHub repo search matches when every word appears *somewhere* in name/description/topics: any order, any distance, word forms too ("activities" for "activity"). It is **not** phrase matching.
- `"repo activity research"` (exact phrase) → **0** results; `"expense tracker"` → 232,773 vs 244,832 without quotes, identical top 5. So phrase-by-default fails on the motivating case.
- The junk repos (`molyswu/hand_detection`, a TensorFlow hand detector; `hackcrypto/fluxion`, a Wi-Fi phishing tool) pasted their whole README into the description, so the three words appear thousands of words apart.
- Root cause: `sort=stars` picks the most-starred loose matches. Without `sort`, GitHub's relevance ("best match") ranking applies: for "repo activity research" (80 matches) **none of the five junk repos from the HW5 run is in the relevance top 50**; for "expense tracker" the relevance top results are all real expense trackers.
- Quotes and qualifiers (`language:python`) already work today, since the keyword is passed through unchanged; they're just undocumented.

**Decisions (user):** default = the 50 most on-topic matches (GitHub relevance), displayed ranked by stars ("most-on-topic matches by default and among those the most popular ones"). No exact phrase by default. No `--by-stars` flag for now. More-than-50 verdict wording becomes "Showing the 50 best-matching of N repos, …". The manual gets a tip on quotes/qualifiers. README left unchanged (original course spec).

Ran `/opsx:propose` → change `search-by-relevance`: MODIFIED `repo-search` ("Keyword search against GitHub", "One-line verdict summary") and `search-cache` ("Cache hit avoids GitHub API calls": entries without `"selection": "best-match"` are a miss, so no star-picked results are served after the update). Design: omit `sort`/`order` (the documented default) rather than send an undocumented `sort=best-match`. `openspec validate --strict` passes. Nothing implemented yet.

**Next step:** `/opsx:apply`. Task 3.4 is a live smoke test the user runs in their own terminal.

## 2026-10-25 (later) — Implemented: search by relevance (11/12 tasks, live smoke test pending)

`/opsx:apply` for `search-by-relevance`. **Red first:** the request-params test (no `sort`/`order`), the new verdict wording, and the old-format cache entry → miss all failed on the old code. The display-order guard (GitHub returns 5/300/40 stars → table shows 300, 40, 5) already passed, confirming `rank_by_stars()` owns the display order.

**Implementation:** `github.py` drops `sort`/`order` (GitHub's documented default is best match); `cache.py` writes `"selection": "best-match"` and treats entries without it as a miss; `output.py`'s more-than-50 verdict says "Showing the 50 best-matching of N repos"; `bucketing.py`'s `rank_by_stars()` docstring updated. Found during implementation: the new `raw.get(...)` check would raise `AttributeError` on a cache file holding non-object JSON (previously a caught `TypeError`), breaking the "corrupted cache self-heals" spec. Added `AttributeError` to the caught exceptions, plus a test.

**User manual:** fetch description, verdict example, and a tip on exact phrases / qualifiers. The exact-phrase quoting was **verified per shell** before documenting, because the first draft was wrong: in Windows PowerShell 5.1, `'"expense tracker"'` loses the quotes and `'\"expense tracker\"'` splits into two arguments. Working forms: bash/zsh/Git Bash `'"expense tracker"'`; PowerShell `--% "\"expense tracker\""`; Command Prompt `"\"expense tracker\""`.

119/119 tests passing (+4), `openspec validate --strict` passes. A grep finds no remaining claims that the 50 are chosen by stars outside the main spec lines the archive step will replace.

**Pending:** task 3.4, a live smoke test the user runs in their own terminal (the agent's Python can't verify GitHub's TLS certificate in its sandbox).

## 2026-10-25 (later) — Live smoke test passed: search by relevance (12/12 tasks)

The user ran `.\.venv\Scripts\reposcout search "repo activity research" --refresh` in their own PowerShell (first attempt without the leading `.\` failed: PowerShell treats `.venv\...` as a module name; explained). Result: `Showing the 50 best-matching of 80 repos, 14 active among them — most recent entrant pushed 1 day ago`.
- None of the five HW5 junk repos (`molyswu/hand_detection`, `hackcrypto/fluxion`, `82goober82/fluxionwpacrack`, `Sfedfcv/redesigned-pancake`, `ManojKumarPatnaik/Major-project-list`) appears.
- Stars column descending (13, 7, 6, 5, 2, 1…, then 0s); 14 `active` rows match the verdict; newest push 2026-10-24 → "1 day ago" is correct.
- Honest limit, noted to the user: results now have the words close together (e.g. `human-walking-activities`, `my_research_activity`), but keyword search still can't tell meanings apart (e.g. `Sportswear_Market_to_Reach_Research_Report`). Exact phrases and qualifiers (documented in the manual) are the remaining tools.

Task 3.4 done; 12/12. **Next step:** `/opsx:archive`, then push and open a PR.

## 2026-10-25 (later) — Archived: `search-by-relevance`

`/opsx:archive`: all 4 artifacts and 12/12 tasks done. Synced 3 MODIFIED requirements into the main specs: `repo-search` "Keyword search against GitHub" (50 best-matching by GitHub relevance; keyword passed through unchanged) and "One-line verdict summary" (best-matching wording), and `search-cache` "Cache hit avoids GitHub API calls" (entries without the relevance-selection marker aren't served). Verified each matches its delta exactly, requirement counts unchanged (6 and 5), and `openspec validate --specs --strict` passes. Change moved to `openspec/changes/archive/2026-10-25-search-by-relevance/`. No active changes left.

Side note from the user's live run: a third-party repo `ly5566lyui/repo-scout` appeared in the results. Checked it out of curiosity: an AI "Agent Skill" (`SKILL.md`, no program code) that researches one given repo in depth. Same name, different problem (RepoScout scans many repos by keyword); complementary, not overlapping.

Open issue #5 closed. Remaining: #4 lock file (deferred), #6 friendlier/web interface, #7 dated/versioned report files.

**Next step:** push `fix-keyword-matching` and open a PR.

## 2026-10-25 (later) — Session 7 halftime: website UI explored, gstack installed, design approved

PR #10 (`fix-keyword-matching`) merged by the user. New branch `website-ui` from the updated `main`.

**Context (session 7 slides, 20 Oct):** halftime, "if you're done, make it bigger"; the project is the homework until the demos (1 and 8 Dec). HW7 (what moved forward, linked commits, + one question) and HW8 (re-read README §1 "The demo", update it via `propose` if it no longer fits) are both due 7 Nov; slides in the repo by 28 Nov. Course rules: plan with OpenSpec `propose`, a thin end-to-end path first, `main` never broken. The user later clarified the demo format: **a five-minute presentation with screenshots, not a live run.**

**Tools:** the user asked to install gstack (the slides recommend it). Installed globally only (not in the repo, no team mode): Bun 1.4.4 via `npm install -g bun`, gstack v1.91.216.0 cloned to `~/.claude/skills/gstack` (the sandbox's git needed `-c http.sslBackend=schannel`; `setup.ps1` reported a spurious PowerShell 5.1 stderr "error", but `./setup --status` and `gstack-doctor` confirmed 11 ok / 0 fail). Added the README's gstack section to the user's *global* `~/.claude/CLAUDE.md`. The user asked whether gstack is needed. Answer: not strictly (OpenSpec + agent cover planning/review); the useful pieces for this project are `/office-hours` (once) and `/qa` (drives a real browser) later. The user kept it for other projects. Impeccable not installed.

**Explore + `/office-hours` (builder mode, goal: class demo):**
- GitHub Pages hosts static files only; GitHub's search API allows browser calls (`Access-Control-Allow-Origin: *`; `Retry-After` and `X-RateLimit-*` exposed). Verified live.
- Ideas: the "heartbeat strip" (every repo a dot on a last-push axis, size = stars, shade = bucket) was chosen as the hero. Topic-vs-topic is a later "could".
- First direction (classmates on phones → prebaked JSON via a nightly GitHub Action + live box) was **dropped** when the user checked the assignment: the demo is screenshots.
- **Decision (user, D2): a static HTML+JS page in `site/`, run on localhost (`python -m http.server`), Pages-ready later; tokenless on the web; the CLI keeps its token.** Rejected: a Flask/FastAPI app (GitHub Pages can't run Python, so publishing later would mean a rewrite).
- Wireframe approved (title, search, verdict, heartbeat strip, table + CSV, state messages). It was first "approved" without the user seeing it (the image only rendered on the agent's side), so it was opened in their browser and re-confirmed.
- An independent second-opinion subagent flagged: the course org repo may not allow Pages/Actions; JS/Python rule drift (needs one shared test fixture); explain "Last Push" on the page. Rejected its "hollow dots for unreliable pushed_at" idea (the HW4 spike gives a rate, not which repos).
- gstack's adversarial spec review: round 1 = 7/10 with 5 blocking (dropped `incomplete_results`; only one rate-limit kind; linear time axis would shrink the 90-day zone to ~2%; CDN failure; Pages can't serve `site/` via the settings switch). All fixed (piecewise axis by bucket, vendored Plot+d3, CLI's rate-limit rule, incomplete warning + cache flag, publish via `docs/` move or a Pages workflow). Round 2 = PASS, 8/10, 10 minor points left for the OpenSpec tasks.
- Design doc **APPROVED**: `docs/designs/reposcout-website.md`.

**Next step:** `/opsx:propose` (includes the README §1 rewrite for HW8).

## 2026-10-25 (later) — Proposed: website-heartbeat-ui

Phone-width usability added to the approved design doc as a "should" (user decision, after asking whether the site would look good on phones: it wouldn't have by default, since the requirement had dropped out when the demo became screenshots).

Ran `/opsx:propose` → change `website-heartbeat-ui` with a **new capability `web-ui`** (9 requirements: static tokenless page; same selection/ranking as the CLI; verdict wording; heartbeat strip with piecewise axis + fallback; table + CSV; states incl. rate-limit rules and incomplete warning; browser cache; rules parity via a shared fixture; usable at 360 px). No existing capability is modified; the CLI is untouched. The 10 minor spec-review points from office hours are folded into the spec, design and tasks (rate-limit only on non-OK responses, Distribution wording, piecewise axis as a precomputed 0-3 position with custom ticks, dodge + capped sqrt radius, fuller fixture incl. normalization/slug/CSV, parity via recorded inputs, the exact test command `pytest && node --test tests/js/`, input handling, "two implementations, one shared test fixture"). 30 tasks in 8 groups, thin path (keyword → verdict on screen) first. `openspec validate --strict` passes.

**Next step:** `/opsx:apply`. Live checks (tasks 1.3, 4.4) are run by the user in their own browser.

## 2026-10-25 (later) — gstack /plan-ceo-review on website-heartbeat-ui (SCOPE REDUCTION)

The user ran gstack `/plan-ceo-review` (asked earlier whether 30 tasks was too much; the real count was 22, I had misreported it). Telemetry for gstack set to "community" at the user's choice.

Mode chosen: **SCOPE REDUCTION** (~17 files). Decisions (all by the user, one question each):
- R1: README §1 rewrite moved to task 1.4 (right after the thin path) so HW8 doesn't depend on the chart work.
- R2: browser cache **kept**. R7: phone width **kept**. R8: gstack `/qa` pass **kept**.
- R6: live rate-limit countdown replaced by a static "try again after HH:MM:SS" message (no timer).
- R3: "unexpected response" state for a garbage 200 (e.g. captive-portal HTML). R9: plus item-level checks like the CLI (`github.py:124-136`).
- R4: GitHub text and the keyword always inserted as plain text (`textContent`, never `innerHTML`).
- R5: latest search wins (an older, slower response can't overwrite newer results).

Outside voice: Codex not installed, so a native Plan subagent (5-minute bound) reviewed the plan: 12 findings. Verified before acting: the plan stated the CLI's rate-limit rule three different ways (any 429; 403 with Remaining 0 or Retry-After); `&&` is a parse error in PowerShell 5.1 and `node --test tests/js/` fails on Node 24 (the glob `"tests/js/*.test.mjs"` works); `.js` maps to `text/javascript` on this machine (check kept anyway). Nine findings applied as corrections (exact CLI rate-limit rule + fixture cases, two separate test commands, MIME check, UTC `Last Push` date, chart can't take the table down, `tip` mark tooltips, frozen fixture, verdict wording, push checkpoints for HW7 + graveyard keyword choice, normalization parity limited to fixture cases); three were scope questions (R6-R8) and one behaviour (R9).

Result: 24 tasks, 9 requirements, 19 scenarios; `openspec validate --strict` passes. Review report: CEO CLEAR, 0 critical gaps, 0 unresolved; gstack notes "eng review required" (its default gate). Report saved in `~/.gstack/projects/esst-prog2-RepoScout/ceo-plans/2026-10-25-website-heartbeat-ui-ceo-review.md`.

**Next step:** `/opsx:apply` (optionally gstack `/plan-eng-review` first).

## 2026-10-25 (later) — Implemented: website-heartbeat-ui (22/24 tasks)

The user skipped gstack's `/plan-eng-review` (rejected the target prompt) and ran `/opsx:apply`.

**Built:** `site/` = `index.html`, `style.css`, `app.js` (DOM, fetch, browser cache, chart), `rules.js` (pure rules ported from the CLI), vendored **d3 7.9.0** + **Observable Plot 0.6.17** with licences (ISC). Shared fixture `tests/fixtures/rules.json` (values computed once from the real Python functions, then frozen; the computing script stayed in the scratchpad), checked by `tests/test_rules_fixture.py` (Python CLI, incl. `_is_rate_limited`/`_parse_reset_time` and payload validation via `responses`) and `tests/js/rules.test.mjs` (site/rules.js). **175 pytest + 63 node tests passing.** Drift check: threshold changed in JS only → 5 JS failures; in Python only → 3 Python failures; reverted, never committed.

**Verified in a real (headless) browser** via gstack `browse` with `tests/browser/harness.html` (recorded GitHub answers per `?case=`): ranking by stars, `-` for no language, `<img onerror>` repo name shown as text (no alert), every state (zero, incomplete, both rate-limit forms, 422, HTML 200, `pushed_at: null`, offline), latest-search-wins race, spaces-only input blocked, cache (no second request; normalized key), storage blocked, chart fallback, CSV download (`c++-qt-report.csv`, CRLF, no BOM), 360 px (no sideways scroll, optional columns hidden).

**Found and fixed while building:**
- Zone labels overlapped at phone width → short labels on narrow screens.
- **The harness polluted the real page's cache** (same address → the real page showed the harness's fake "5 repos found"). Harness now uses in-memory storage.
- With live data, `Plot.dodgeY` stacked 30-40 dots in one column and spilled out of the chart → replaced by a fixed vertical spread inside the frame (design.md updated).
- A `text/plain` Content-Type reading for `.js` came from the headless browser's tooling, not the server: `curl` and Python's mimetypes both give `text/javascript`, so no `serve.py` was needed.

**Live (gstack's browser can reach GitHub from the sandbox):** "expense tracker" → 50 of 245015, 4 active; graveyard keyword **"angularjs directive"** (0 active, 48 stale); alive keyword **"mcp server"** (37 active, pushed minutes ago). Three demo screenshots in `docs/screenshots/`. README §1 (HW8) rewritten for the website; USER_MANUAL gets a "Website" section. Branch `website-ui` pushed (HW7 checkpoint).

**Remaining:** 1.3 (user's own live walk-through in their browser) and 8.2 (gstack `/qa` pass).

## 2026-10-26 — Task 1.3 passed (user's own browser) + table overflow fix

The user ran the page in their own browser on Windows (`cd site`, `python -m http.server`, http://localhost:8000): "expense tracker" → `Showing the 50 best-matching of 245188 repos, 4 active among them — most recent entrant pushed 1 day ago`; heartbeat chart appears; 50 table rows; CSV download works. Task 1.3 done (23/24).

**User-found issue:** for some searches (e.g. "project management software") the table got a horizontal scrollbar and Language/Bucket were off-screen. Cause: every cell was `white-space: nowrap`, so one very long repo name (~120 characters) stretched the whole table. Fix: the Repository column (`td.repo`) may wrap (`overflow-wrap: anywhere`, `min-width: 10rem`). Re-checked live at 1280 px: no sideways scroll, long name wraps. Tests unchanged and passing.

**Remaining:** 8.2 (gstack `/qa` pass).

## 2026-10-26 (later) — Plan change: `/qa` pass replaced by an Impeccable design pass

The user reported the long-name wrap fix wasn't visible yet in their browser; most likely the browser's cached `style.css` (advised a hard refresh, Ctrl+F5; to be confirmed).

Compared gstack `/qa` (finds functional bugs) with Impeccable (design polish). The functional checks were already done (every state, race, cache, phone width, live data, plus the user's own run), and the demo is screenshots, so **decision (user): replace task 8.2 with an Impeccable design pass** (install, `critique` then `polish` on `site/` at desktop and 360 px, keep every spec scenario true, re-run both test suites). Task 8.3 reopened: the screenshots taken earlier (before polishing) will be retaken afterwards. Reverses the CEO review's R8 ("keep `/qa`"), by the user's explicit choice. `openspec validate --strict` passes. Progress: 22/24.

**Next step:** the user sends Impeccable's install instructions; install, then run the pass.

## 2026-10-26 (later) — Impeccable installed; screenshot keywords decided

The user confirmed the wrap fix after a server restart. Installed Impeccable (skill v4.7.0, engine v0.1.16) **globally** for Claude Code only, like gstack (`npx impeccable install --providers=claude --global --no-hooks -y`), into `~/.claude/skills/impeccable/` plus 4 helper agents in `~/.claude/agents/`. Optional hooks skipped. Nothing added to the repo.

**Screenshot keywords (user decision):** alive `mcp server`, graveyard `angularjs directive`, and for the table/CSV shot **`project management software`** instead of `expense tracker` (the search where the long-name overflow was found, and it shows the fix). README §1 keeps the `expense tracker` example and also mentions `project management software`, with the real numbers from the retaken screenshot. Noted in task 8.3.

**Next step:** `/impeccable init`, then the design pass (8.2), then the screenshots (8.3) and the README addition.

## 2026-10-26 (later) — `/impeccable init`: PRODUCT.md written

Impeccable's init interview (3 questions). User answers: users = the demo audience (classmates, instructor; screenshot presentation) plus the author and a friend for real use; positioning = **fast GitHub search with export** (no sign-in); constraints = static/no build step, same rules as the CLI, works at phone width. Written to `PRODUCT.md` at the repo root (product facts only, no visual decisions; Impeccable reads it for later commands). No image generation on this machine, so no comp-first/code-first setting; live mode not configured (not needed for a critique/polish pass).

**Next step:** `/impeccable critique site`, then `polish` (task 8.2).

## 2026-10-26 (later) — `/impeccable critique site`: 25/40, polish plan chosen

Dual-agent critique (design review + Impeccable detector/browser, run as two isolated subagents). Score **25/40 (Acceptable)**. Detector: markup clean; browser flagged the `active` pill contrast (white on `#2b8a3e`, 4.4:1 < 4.5:1) and 11 px chart zone labels. Priority issues: no focal point at presentation size (P1), repo names not links (P1), zero/error states look broken (P2), accessibility gaps (P2), phone names break mid-word (P2), bare start screen (P3). Snapshot in `.impeccable/critique/` (contains a local absolute path → to be gitignored).

**User choices:** focus on presentation impact first, take on all 6 issues, and give the page **more character** (not just a sharper default look). Order: bolder → typeset + colorize (font vendored in `site/vendor/`, no CDN) → harden (links, live verdict) → clarify (empty/error states) → adapt (break names after `/`) → onboard (example topics) → polish, keeping every `web-ui` spec scenario true.

**Example topic buttons (user decision):** `mcp server`, `project management software`, `expense tracker`, `monitoring` — popular, understandable topics; `angularjs directive` left out of the buttons because it isn't understandable to a general audience.

**Publishing later (question answered):** the page is static with relative paths, vendored libraries and no token, so GitHub Pages needs no code changes: one small Actions workflow that publishes `site/` (or a `docs/` move) plus the repo's Pages setting. Open question: whether the course org (`esst-prog2`) allows Pages for this repo.

**Correction (user):** `mcp server` replaced by **data visualization** in the example buttons → `data visualization`, `project management software`, `expense tracker`, `monitoring`. US spelling on purpose: GitHub doesn't treat the spellings as the same word (live check: "data visualization" 402,105 repos vs "data visualisation" 35,668). `mcp server` stays the alive-topic screenshot.

## 2026-10-26 (later) — `/impeccable bolder site`: verdict as headline, louder heartbeat strip

Scope: the results hero only (verdict + strip); nothing else restyled, no new font. Chose *not* to add the critique's "big 37/50 number" block: Impeccable's craft floor bans the hero-metric template, and the verdict sentence already holds the number.
- **Verdict** (`renderVerdict()` in `site/app.js`): display headline (fluid 1.5–2.25rem, 700, balanced, max 30ch); the `<A> active` part is a coloured span (dark green, grey when 0); the "— most recent entrant…" tail is a quieter second line. Built from text nodes, so `textContent` is still exactly the CLI verdict (spec wording unchanged; checked live and in the harness).
- **Strip:** 340 px tall (360 on phones, was 230/300); zone labels now carry counts in darkened bucket colours at 15/13 px, 650 weight (`48 stale · 1 year+`, `0 active · last 3 months`), fixing the detector's 11 px tiny-text finding; dot radius 3–16 px (was 2–11); axis text 13 px; wider left padding so the "5+ years" pile sits inside the frame.
- Not possible within the spec: thousands separators in the verdict ("177363"), since its wording must match the CLI.
Checked live at 1280 and 360 (`mcp server`, `angularjs directive`; no sideways scroll). 175 pytest + 63 node tests passing.

## 2026-10-26 (later) — `/impeccable typeset + colorize site`: the ECG chart-paper world

The user asked for "more character". Impeccable treats that as a new visual world: I listed seven candidate worlds from the audience's own world (library due-date card, IUCN Red List, ECG chart paper, football table + form guide, best-before labels, weather-warning map, herbarium sheet), Impeccable's `concept-seed` assigned #3 and dealt six catalogue challengers (two competitive, four declined, each declined one lending one discipline). Choice presented as text (no image generation → no picture page). **User chose: ECG chart paper.** Direction contract in `.impeccable/surfaces/site-index-html.md` (seed `57447f7b3f68e516`).

**Built (code-led):**
- Oxblood header band with title, search, red Scout button and the four example topic buttons (`data visualization`, `project management software`, `expense tracker`, `monitoring`); on phones they scroll on one row with an edge fade.
- **Archivo** variable font, vendored in `site/vendor/fonts/` (latin + latin-ext woff2, OFL licence, `@fontsource-variable/archivo@5.2.8`): condensed widths for title, verdict and table headers, normal width for reading.
- The strip is one sheet of ECG paper (5/25 px pink grid drawn as an SVG pattern), no card frame, no zone washes; **the trace** (signature move) runs along the bottom and spikes at each repo's last push (taller = more stars, sized in pixels), so a dead topic flatlines across the active zone; a square calibration pulse at its start; a printout line under it ("GitHub search · 50 of 3137 repos · fetched 13:31").
- Colours by meaning: trace red = active, amber = slowing, flat grey = stale; table shows the bucket word in its ink (no pills), a red mark on active ranks, stale rows faded; numeric headers right-aligned; names break after "/" (`<wbr>` text nodes).
- Hovering (or tabbing into) a table row lifts its dot in the chart and dims the rest. Loading dims earlier results (`aria-busy`). Start screen shows a blank sheet with a flat trace, no data.
- Verdict `textContent` still exactly the CLI wording; GitHub text still plain text; harness markup synced with the page.

**Review:** Impeccable's finish reviewer (2 rounds): round 1 asked for 8 fixes (one printed sheet, no card, calibration pulse + printout line, row states, idle start screen, name breaks, header alignment, loading state), all applied; round 2 found three small regressions (a number shown with and without separators, "37 active" splitting at 360, cut-off topic chip), fixed and checked. Detector: one advisory on the grid background, kept on purpose (it is the measurement surface). 175 pytest + 63 node tests passing. DESIGN.md written by Impeccable's documenter.

**New open issue #8:** thousands separators ("177,363") in the verdict. The verdict must match the CLI word for word (spec + shared fixture), so this is a small separate OpenSpec change touching the CLI, the page and the fixture; the printout line deliberately prints numbers the same way as the verdict until then.

## 2026-10-26 (later) — `/impeccable harden site`

- **Repo names are links** (new tab, `rel="noopener noreferrer"`), still built from text nodes. A link is made only when GitHub's `html_url` is `https://` on exactly `github.com` (`isGitHubUrl()`); anything else (e.g. `javascript:…`, `github.com.evil.example`) stays plain text. Focusing a link also triggers the linked chart highlight.
- **Screen readers hear the answer:** a visually hidden `aria-live` region (`#announce`) gets the verdict (plus the incomplete warning) after each render; before, they heard "Scouting GitHub…" and then nothing.
- **Hanging requests time out after 20 s** (`AbortController`), showing "Could not reach GitHub: it didn't answer within 20 seconds…" (still the spec's "unreachable" state) instead of loading forever.
- Harness: new cases `badurl` (unsafe URLs stay text: 0 links) and `hang` (timeout message after 20 s); the mock `fetch` now passes the request options (signal) through. Checked: 5 links with correct href/target/rel in `normal`, announcement text = verdict, no alert from the `<img onerror>` name. 175 pytest + 63 node tests passing.

## 2026-10-26 (later) — `/impeccable clarify site`

- **Zero results:** the verdict still says `0 repos found` (spec), followed by "No repositories on GitHub match “<keyword>”. Try fewer or more general words, or one of the example topics above."; the empty chart, table heading and table are hidden. Found on the way: `.table-head { display: flex }` overrode the `hidden` attribute → global `[hidden] { display: none !important; }`.
- **Errors say what failed and what to do,** with a **Try again** button where a second attempt can help (offline, 20 s timeout, GitHub 5xx, unexpected response); not for rate limits (must wait) or 4xx (change the words). 5xx and other 4xx now get different messages, both still naming the HTTP status (spec). Rate limit: "Too many searches for now: GitHub allows 10 a minute without signing in. Search again after HH:MM:SS." (or "GitHub gave no reset time…"). Spec-required phrases kept ("Could not reach GitHub", "GitHub sent a response RepoScout doesn't understand", the HTTP status, "no reset time").
- Loading names the search: "Scouting GitHub for “<keyword>”…"; empty input: "Type a topic first, for example “expense tracker”." Keyword always inserted as text.
- Harness: new `error502` case; every state checked (message, retry button presence, retry makes a new request). 175 pytest + 63 node tests passing.

## 2026-10-26 (later) — `/impeccable adapt site`

- **Chart redraws when its width changes** (window resized, phone rotated): a `ResizeObserver` on `#chart`, debounced 150 ms, redraws with the same data and the same "now" (`shown.nowMs`), so labels, dot sizes and spikes always fit the real width. Checked by resizing one page 1280 → 700 → 320 → 740 → 768 → 1600: SVG width follows each time, no sideways page scroll at any width.
- **Touch screens** (`pointer: coarse`): example topics and Try again at least 40 px tall; repo links get a taller tap area.
- **Phone held sideways** (`max-height: 480px` landscape): compact header band, so the verdict stays in view under the search box (was: band took 258 of 360 px).
- **Notched phones:** `viewport-fit=cover` + side padding `max(…, env(safe-area-inset-*))`.
- Evidence: Chromium headless with emulated viewports (layout only); real touch and iOS Safari not tested. 175 pytest + 63 node tests passing.

## 2026-10-26 (later) — `/impeccable polish site` + plan order

- **One palette:** every colour literal left in `site/style.css` and in the chart code of `site/app.js` is now a named CSS token (`--tint`, `--head-bg`, `--placeholder`, `--selection`, `--error-rule`, `--printout`, `--grid-minor/major`, `--zone-rule`, `--active-hover`, `--*-label`); the chart reads them with `token()` (`getComputedStyle`), so page and chart can't drift apart. Two near-identical hover tints merged into `--tint`. DESIGN.md + `.impeccable/design.json` token names aligned with the CSS.
- Re-checked: rendering unchanged at 1280 (alive search + table), visible focus ring on topic buttons, repo links and the CSV button, no console errors, detector only the intended grid-background advisory, 175 pytest + 63 node tests passing. The critique snapshot wasn't formally closed (Impeccable sees the page as changed since the critique, which closes its backlog by itself); all six priority issues from it are addressed (bolder, links/harden, empty/error states, accessibility, phone name breaks, start screen + example topics).

**Order agreed with the user for the rest of `website-ui`:** polish (done) → open issue #8 thousands separators as its own small OpenSpec change (CLI + page + fixture) → retake the three screenshots (`mcp server`, `angularjs directive`, `project management software`) → README §1 rewrite (≤ 6 sentences, present tense, real numbers; this is **HW8**, which asks for 3–6 sentences) → archive `website-heartbeat-ui`, commit, push → user pastes §1 into the HW8 submission.

## 2026-10-26 (later) — Proposed: thousands separators in the verdict (open issue #8)

On `website-ui` (same branch, separate OpenSpec change, as agreed). `/opsx:propose` → change `verdict-thousands-separators`: MODIFIED `repo-search` "One-line verdict summary" (every verdict count gets a comma every three digits, e.g. "244,832", independent of the computer's locale; example updated to "3,241"; 2 new scenarios). Decisions recorded in design.md: a **fixed comma** (Python `{:,}`, JS regex helper `groupThousands`, not `toLocaleString`) so the CLI, the page and the shared fixture agree on any machine; the page's printout line uses the same helper; **Stars column and CSV unchanged** (CSV stays plain digits for spreadsheets). Fixture-first, red then green, both suites. The `web-ui` example lives in the not-yet-archived `website-heartbeat-ui` change, so it's updated there (task 3.1). `openspec validate --strict` passes. Nothing implemented yet.

## 2026-10-26 (later) — Implemented: thousands separators in the verdict (7/7 tasks)

`/opsx:apply` for `verdict-thousands-separators`. **Red first:** fixture updated by hand (244832 → "244,832", plus new cases 999 / 1000 / 1000000) → 3 failures in each suite (999 already passed, kept as guard); `tests/test_output.py` "3,241" assertion and a new test that runs `format_verdict` under a real Hungarian locale (installed on this machine, so not skipped) → both failed.
**Green:** `reposcout/output.py` formats verdict counts with `{:,}`; `site/rules.js` gets `groupThousands()` (regex, no `toLocaleString`) used in `formatVerdict`; the page's printout line uses it too. Harness case `big` (177455) shows "177,455" in verdict and printout; live "mcp server" → "Showing the 50 best-matching of 177,480 repos, 37 active among them…". Docs: USER_MANUAL example "3,241", the `web-ui` scenario in `website-heartbeat-ui` "244,832", design notes. 179 pytest + 66 node tests, both changes validate.
**Found on the way:** the headless browser kept an old cached `rules.js` while loading the new `app.js` ("does not provide an export named 'groupThousands'"), so the page's script didn't start. Same can happen in a real browser after an update → hard refresh (Ctrl+F5). Possible later fix: version the script URLs (e.g. `app.js?v=…`) when publishing on GitHub Pages; noted, not done.

## 2026-10-26 (later) — Archived: `verdict-thousands-separators`

`/opsx:archive`: 4/4 artifacts, 7/7 tasks. Synced the MODIFIED "One-line verdict summary" requirement into `openspec/specs/repo-search/spec.md` (thousands-separator rule, "3,241" example, 2 new scenarios; other scenarios unchanged). Verified the main requirement equals the delta, requirement count unchanged (6), `openspec validate --specs --strict` passes. Moved to `openspec/changes/archive/2026-10-26-verdict-thousands-separators/`. Open issue #8 closed. Active change left: `website-heartbeat-ui` (screenshots + README §1 remaining).

## 2026-10-26 (later) — Screenshots retaken, README §1 (HW8), `website-heartbeat-ui` archived

- **Screenshots** (1440×900, live data, final design) in `docs/screenshots/`: `1-alive-mcp-server.png` (177,486 repos, 37 active), `2-graveyard-angularjs-directive.png` (3,137 repos, 0 active, trace flatlines across the active zone), `3-project-management-software.png` (14,067 repos, 10 active) and `4-table-csv-project-management-software.png` (ranked table + Download CSV). The old `3-table-expense-tracker.png` was removed.
- **README §1 rewritten for HW8**: 6 sentences, present tense, real numbers and filenames (`project management software` as the main path, `mcp server` vs `angularjs directive` as the contrast, `project-management-software-report.csv`, `docs/screenshots/`, the CLI with `expense tracker` underneath). Recorded by the `website-heartbeat-ui` OpenSpec change (proposal + tasks 1.4/7.1/8.3), so no separate propose was needed.
- Tasks 8.2 (Impeccable design pass) and 8.3 (screenshots) done → 24/24. `openspec archive website-heartbeat-ui -y` created the new main spec `openspec/specs/web-ui/spec.md` (9 requirements, 19 scenarios, identical to the delta); `openspec validate --specs --strict` → 4/4. No active changes left. 179 pytest + 66 node tests passing.
- Open issues now: #4 lock file (deferred), #7 dated/versioned report files; noted: cache-busting script URLs before GitHub Pages; GitHub Pages permission question asked to the instructor in HW7.

**README §1 last sentence (user decision):** dropped the "five minutes of screenshots" sentence (the assignment's note about the demo format is information, not required content) and replaced it with the command-line sentence for the same search (`reposcout search "project management software"` prints the same verdict sentence and writes the same CSV). Still 6 sentences.

## 2026-10-26 (later) — Merged and HW8 submitted

PR #11 (`website-ui` → `main`) merged by the user, plus a second small PR with the final README sentence (verified: `main` contains `2c4ec39`). HW8 submitted with README §1 as the demo text. Remaining open issues: #4 lock file (deferred), #7 dated/versioned report files; cache-busting script URLs before GitHub Pages; GitHub Pages permission asked to the instructor (HW7 question). Slides due 28 Nov; demo 1/8 Dec (screenshots in `docs/screenshots/`).

## 2026-11-14 — HW7/HW8 feedback from the instructor

- Praise: four review findings closed through four separate OpenSpec changes; the shared test file keeping the website in step with the CLI is "what makes a second interface safe".
- **GitHub Pages answer:** no fork needed (a fork would split the history). Publish from the course repo itself: Pages source = **"GitHub Actions"**, plus a short workflow that uploads `site/`. If the Pages setting isn't available to us in the course org, tell the instructor and he'll sort it out.
- **Demo risk:** the numbers in README §1 (14,067 repos, 10 active; 37 of 50 for `mcp server`) come from a live search, and only the 26 October screenshots in `docs/screenshots/` hold them still. **Keep those screenshots for December; don't retake them** (new ones would disagree with §1). Slides should use these same images.

## 2026-11-14 (later) — Promo-page homework begins

GitHub Pages source set to **"GitHub Actions"** by the user (repo is public). New assignment: a promo page on GitHub Pages (what RepoScout is for, who it is for, how to try it; link to the online app). Steps: rule (commit + `PROCESS.md` row after each step) → gstack `/office-hours` for the content → Impeccable `shape`, `generate`, `critique` → publish on Pages → push. Nothing personal on the page.

New branch `promo-page` from the updated `main`. Step 1 done: `PROCESS.md` created (one row per step from now on), rule saved for future sessions. Planned layout: promo page at the site root, the app (`site/`) under `/app/`, published by our own small Actions workflow that uploads only those two folders (not the suggested Jekyll / Static HTML templates). Slides still waiting for the next class.

## 2026-11-14 (later) — Promo page step 2: content via `/office-hours`

gstack `/office-hours`, builder mode (goal: class demo). Decisions (user): hook = alive vs. graveyard (26 Oct screenshots 1 + 2, not retaken); audience = people about to build; try it = web app button first, CLI block second; English; structure B (hero, who it's for, how to read a result with screenshots 3-4, try it, honest limits; footer names the ELTE course, nothing personal). Proof = our real numbers (37/50 vs 0/50, 14,067 / 10, HW4's 5 of 50), no invented users. Independent spec review: round 1 found one blocking gap (cache-busting must also version the `./rules.js` import inside `app.js`, not just the `<script>` tag); fixed: the deploy workflow alone adds `?v=<short SHA>` to the assembled copies (sources stay plain, localhost/tests unchanged) and fails if a plain URL survives; fonts not suffixed. Round 2 PASS, 10 minor notes folded in at approval. Doc: `docs/designs/promo-page.md`. gstack upgrade (1.99.4.0) snoozed until after this homework. Next: Impeccable `shape`.

## 2026-11-14 (later) — Promo page step 3a: Impeccable `shape` brief

`/impeccable shape`: brief in `docs/designs/promo-page-brief.md` (no code). Decisions (user): inherit the app's ECG printout world (DESIGN.md unchanged); hero = two stacked "ECG leads" cropped (strip only) from the 26 Oct screenshots 1 + 2, verdicts as real HTML text above each strip; anti-goal = salesy/hype. Persuade mode. The composition round (`concept-seed`) was skipped on purpose: the content doc fixes the section order, and the hero arrangement is chosen next with `generate` (live variants), so the user picks once. Open for `/opsx:propose`: how the promo page reaches the vendored Archivo font locally and on Pages, and a local preview of the assembled site. Impeccable notes: v4.9.0 available (not updated); `.impeccable/design.json` sidecar is older than DESIGN.md (offer `document` later).

## 2026-11-14 (later) — Promo page step 3b: `/opsx:propose promo-page-on-github-pages`

New change with 2 new capabilities (`promo-page`, `pages-publishing`), no modified ones (web-ui already says "works when served by any static file server"). Key decisions in design.md: published `_site/` = promo at root + `site/` copied to `app/` + promo images; one stdlib script `scripts/build_pages.py` (`--version`, `--serve`) for preview and deploy, refusing dangerous output folders; cache-busting `?v=<sha>` on relative CSS/JS links and the `./rules.js` import in the copies only, fonts not suffixed, post-rewrite check fails the run; promo page loads Archivo via `app/vendor/fonts/` (so it renders only in the assembled folder); hero crops via ffmpeg into `promo/img/` (commands in `promo/img/README.md`, not published); workflow `.github/workflows/pages.yml` runs pytest + node tests before build, actions pinned to exact tags looked up at apply time. 13 tasks; Impeccable `generate` + `critique` are tasks 3.1-3.2 on the first built version. `openspec validate --strict` passes. Next: `/opsx:apply`.

## 2026-11-14 (later) — Instructor's publishing rules folded into the change

Instructor: Pages publishes everything in the folder; no personal data (bank statements, photos of faces, real names); deleting is not enough (git history); ask him if something got in. Checked: `site/` has no e-mails/paths; Pages publishes only `_site/`; commit authors use a noreply address (name visible in the public repo itself, not on Pages). Screenshot 4 shows GitHub account names (e.g. `brettkromkamp/`) that can be real names, so user chose: publish only a copy with the `owner/` part blurred (`promo/img/table-csv.png`, ffmpeg boxblur), never the original. Specs/design/tasks updated (new task 2.1b, personal-data test over all published text files). Validates strict.

## 2026-11-14 (later) — Promo page: first version built (apply, tasks 1–2)

Tests first (`tests/test_build_pages.py`, red because the script was missing), then `scripts/build_pages.py` (stdlib only; refuses output folders inside or around the repo and wiping a non-build folder; cache-busting of relative CSS/JS links and relative module imports in our own JS, fonts not suffixed; post-checks for cache-busting and personal data). Hero crops `promo/img/lead-*.png` (1036×330 at 200,495) and `table-csv.png` (owner/ part blurred per row: box ends measured with the vendored Archivo via Pillow, pixelate-and-bilinear blur), commands in `promo/img/README.md` (not published). Page: first viewport at 1440×900 holds band + hero + all of lead I (strip bottom 886 px); at 360 px, rtl scroll containers open the strips at "now". Verified in gstack browse: no sideways scroll, focus visible, `/app/` loads cache-busted files and a live search works ("expense tracker" → 251,365 repos, 4 active). Reduced motion verified by construction only (the reveal sits inside `prefers-reduced-motion: no-preference`), not emulated. 210 pytest, 66 node. Next: workflow (group 4), then `generate` + `critique` with the user.

## 2026-11-14 (later) — Promo page: deploy workflow + docs (tasks 4.1, 4.2, 5.1)

`.github/workflows/pages.yml`: push to main + workflow_dispatch; permissions contents read, pages write, id-token write; concurrency `pages`; build job = checkout v7.0.1, setup-python v7.1.0 (3.12), `pip install ".[dev]"`, pytest, setup-node v7.1.0 (24), node tests, `build_pages.py --version ${GITHUB_SHA::7}`, configure-pages v6.0.0, upload-pages-artifact v5.0.0 (`_site/`); deploy job = deploy-pages v5.0.1 in the `github-pages` environment. Tags looked up from the GitHub API today; inputs/outputs checked in each action.yml. YAML parses. USER_MANUAL gets the live URLs and `python scripts/build_pages.py --serve`; PRODUCT.md Operating Context updated. Remaining: 3.1 generate, 3.2 critique (need the user), 5.2 push/PR/live check.


## 2026-11-14 (later) — Promo page: hero chosen with `/impeccable generate` (task 3.1)

User picked direction **bolder**; three variants of `header.band` shown live in their own browser (Impeccable live mode; one-time config `.impeccable/live/config.json` targets the served `_site/index.html`, so the accepted variant went through the fallback flow into `promo/` by hand; `.impeccable/live/` is now gitignored as local session state). Variants: scale (6rem condensed headline), trace (ECG line across the band), drenched trace-red band. **User chose the trace** (defaults). Baked into `promo/index.html` + `promo/style.css` (`.band-trace`, illustrative SVG, aria-hidden); h1 now 17ch / up to 4.6rem. Fixed after accept: time labels and dashed zone ticks aligned with the app strip's zones (39% / 75%). Checked at 1440 and 360 px; 210 pytest + 66 node pass. Trade-off: at 1440×900 lead I's verdict and the top of its strip are in the first screen, not the whole strip (the brief asked for lead I in the first viewport). Next: task 3.2 `/impeccable critique`.

## 2026-11-14 (later) — Promo page: `/impeccable critique` (task 3.2) and fixes

Dual-agent critique (design review + detector/browser), 24/32 Good, snapshot in `.impeccable/critique/` (gitignored). Weakest part = the band's illustrative ECG trace chosen in step 8 (fake chart above the real ones, axis mismatch, pushed lead I below the 1440×900 fold). **User chose: remove it**, and fix the two P1s only. Done: band trace removed (hero back to 19ch / up to 4.1rem; lead I strip bottom 885 px at 1440×900); "One search, four answers" now two pairs (cropped screenshot + its own answers, `ol start=3` for the second); new committed crop `promo/img/result-verdict-strip.png` (screenshot 3, 1090×565 at 150,315), `table-csv.png` cropped to 1130×380 at 150,10 (blur kept); `build_pages.SCREENSHOTS` now empty (no whole screenshot is published); markers hidden at ≤600 px. Open from the critique (not done, user's scope choice): Windows vs macOS command lines, button edge contrast on the band (2.43:1), repeated GitHub links, minor items. Next: task 5.2 push + PR (user's go-ahead).

## 2026-11-14 (later) — Promo page live on GitHub Pages (task 5.2)

Branch `promo-page` pushed; user opened and merged the PR (merge commit). Pages workflow run on `main` succeeded (deployed commit `3029f51`). Live check: promo page at https://esst-prog2.github.io/RepoScout/ (Archivo loads, 4 images, no sideways scroll at 360 px, no band trace), app at /app/ with every own CSS/JS link and the `rules.js` import suffixed `?v=3029f51`; a live search worked ("expense tracker" → 251,410 repos, 4 active). All 15 tasks done. Next: `/opsx:archive promo-page-on-github-pages`; open critique items (command block per OS, button edge on band, repeated GitHub links) remain optional.

## 2026-11-14 (later) — Promo polish branch: three critique fixes + round-2 critique

Branch `promo-polish` from `main`. Done: per-OS command blocks; `.band .button.primary` border rgb(251 238 240 / 0.6) (5.99:1 vs band); visible `h2.leads-title` "Two real searches, 26 October 2026" replacing the bottom `.printout` line; band spacing tightened (lead I strip bottom 898 px at 1440×900); hero secondary → `.textlink`. Round-2 dual-agent critique 22/32 (n/a set 7,9 vs round 1's 7,10, so not like-for-like). Its P1: PowerShell's default execution policy blocks `.venv\Scripts\activate`; Windows block now uses `.\.venv\Scripts\python -m pip install .` / `.\.venv\Scripts\reposcout ...` (the leading `.\` matters in PowerShell, see 2026-10-25), verified in a fresh clone, guarded by a test. Open from round 2: strip key under the leads + trim section 3 (weakest part), phone feed animation direction, both leads in the first viewport, one GitHub label, sub-line measure.

## 2026-11-14 (later) — Archived: `promo-page-on-github-pages`

PR #14 (`promo-polish`) merged. `/opsx:archive`: 4/4 artifacts, 15/15 tasks. Corrected the delta's "Command-line block is copyable" scenario first (two OS blocks; Windows without activation), then created the main specs `openspec/specs/promo-page/spec.md` (6 requirements, 12 scenarios) and `openspec/specs/pages-publishing/spec.md` (4 requirements, 9 scenarios) from the ADDED requirements, verified identical to the deltas, `openspec validate --specs --strict` 6/6. Moved to `openspec/changes/archive/2026-11-14-promo-page-on-github-pages/`. No active changes. Open (optional, from critique round 2): strip key under the leads + trim "One search, four answers", phone feed animation direction, both leads in the first viewport, one GitHub label, sub-line measure. Also optional: Impeccable 4.9.0 update, `document` to refresh `.impeccable/design.json`, gstack upgrade. Slides still on hold.

## 2026-11-17 — HW9 feedback: README becomes the front door

HW9 (promo page) graded done, 1 point; the instructor recomputed "5 of 50" from `spike/pushed_at_drift.csv` and matched the 26 Oct numbers. His question: README as the start-of-term brief or as the front door (Canvas has the repo URL; the page was reachable only via USER_MANUAL.md; "Not this term" still said no browser UI). **User chose: front door.** On branch `readme-front-door`: live promo + app links and a two-sentence description at the top of `README.md`, a note that sections 2–5 are the original brief kept as written, and a dated "Plan changed, 25 October 2026" note on the browser-UI line. The user sets the repo's About "Website" field to https://esst-prog2.github.io/RepoScout/ by hand. Also fixed a stray control character in the 2026-11-14 promo-polish entry above (`\Scripts\activate` had lost its `\a`).

## 2026-11-17 (later) — Explainer video with HyperFrames

New task: install HyperFrames, propose three 30-second video ideas, make the chosen one, put it on the promo page, log it in PROCESS.md. Installed `hyperframes` 0.9.61 globally (npm) and its 6 core skills into `~/.claude/skills/` (needed `GIT_CONFIG` `http.sslBackend=schannel`, the same SSL quirk as gstack); a test render worked (Node 24, FFmpeg 9). The user fixed the style (explainer: question → mechanism layer by layer → the sentence to remember; short opening question) and chose idea 2, **"From 14,067 repos to one sentence"** (others: how a heartbeat strip is built; can you trust the date). Branch `promo-video`. Source in `video/` (HyperFrames project: `SPEC.md`, `REVIEW.md`, `index.html`, six scenes in `compositions/`, `assets/data.js` as the one data module, Archivo + the two promo crops in `assets/`; `renders/` and `.hyperframes/` gitignored; not published). Dot positions read from the 26 Oct screenshot with Pillow (10 active and 4 slowing exact, 29 of 36 stale found, 7 placed in the overlapping 5+ years pile). Silent on purpose. Published as `promo/video/reposcout-explainer.mp4` (1.5 MB, CRF 24, faststart, no audio) + `poster.jpg`, in a new promo section above "One search, four answers" (only additions to the page; new test `test_promo_explainer_video_is_published_silent_and_small`). 211 pytest + 66 node pass. Weakest shot: the field of 14,067 marks.

## 2026-11-17 (later) — Explainer video: scene 2 rebuilt

The user saw the field of 14,067 marks (scene `field`, 3.5-8.6 s) as a glitch. It was intentional but failed the "reads as what it is" test, so it is now a ranked list: 50 rows #1-#50, a gap, #14,067 with "14,017 more, not read", the 50 rows turning red under a bracket "the 50 best matches". Branch `fix-video-field`; `video/compositions/field.html` rewritten, SPEC/REVIEW updated, re-rendered, `promo/video/reposcout-explainer.mp4` replaced (1.07 MB), poster unchanged. Check 0 errors, 211 pytest pass.

## 2026-11-17 (later) — Explainer video: scene 2 uses the registry's `chart-story`

The user found the list version odd too and asked (`/hyperframes replace the ranking scene in video/ with the chart-story block`). `hyperframes add chart-story` → `video/compositions/components/chart-story.html`, mounted in `video/index.html` as a root-level host at 3.5-8.6 s (bars `14067, 50`, labels `matching on GitHub, read by RepoScout`, emphasize 1, exit fade), themed via CSS variables (`--fg`, `--muted`, `--border`, `--surface`, `--brand` = trace red, `--bg` = paper for the callout ink, Archivo fonts). Two marked edits in the component: integer thousands separators; transparent `.cs-clip` background (check flagged `text_occluded` on the scene header). `field.html` keeps only the header and the two lines. Host 1536×720 so labels clear the 28 px floor. Check 0 errors; re-rendered; `promo/video/reposcout-explainer.mp4` 1.06 MB. Same branch `fix-video-field` (PR not yet merged).

## 2026-11-17 (later) — Explainer video: scene 2 is now the real GitHub search page

The user disliked every drawn version of the "50 out of many" scene (field, list, chart-story) and chose a real GitHub screen. gstack browse screenshot of `github.com/search?q=project+management+software&type=repositories` at 1920×1080 (logged out; "Sort by: Best match"; 14.4k results on 17 Nov). Owner-name boxes (Range up to "/") and avatar boxes measured from the DOM, pixelated with Pillow, cropped to 1160×1000 → `video/assets/github-search.png` (only the blurred copy is in the repo). `field.html` rewritten (screenshot at 0.78 scale on the right, badges #1-#7, sort control circled + 34 px label, dated caption). chart-story component, its host and `hyperframes.lock.json` removed; `hyperframes.json` restored. Check 0 errors; re-rendered; `promo/video/reposcout-explainer.mp4` 1.23 MB. Same branch `fix-video-field`.

## 2026-11-21 — Explainer video: end card points to the app

PR #18 (`fix-video-field`, real GitHub screen) merged. The user noticed the end card's "Try it:" showed the promo page URL. Branch `fix-video-app-link`: `video/compositions/end.html` now shows `esst-prog2.github.io/RepoScout/app`; SPEC updated; check 0 errors; re-rendered; `promo/video/reposcout-explainer.mp4` replaced (1.23 MB).

## 2026-11-28 — Demo slides (`presentation-slides`, 5/6 tasks)

Session 10 task: five slides, five minutes (for whom/why; demo from a real run; why it works = a check showing the author was in control; what I learned = one concrete moment; what's next), then a closing link, at `esst-prog2.github.io/RepoScout/slides/`. **User decisions:** slide 3 = shared fixture `tests/fixtures/rules.json` (drift check: 5 JS / 3 Python tests red); slide 4 = HW4 spike (`pushed_at` ≠ last commit, 5 of 50; …/Compose-Expense shown without the owner name); full OpenSpec loop. Branch `slides`. Change `presentation-slides`: new capability `presentation-slides` (4 requirements), MODIFIED `pages-publishing` "Published layout" (adds `slides/`). Built `promo/slides/index.html` (published by the existing build since `promo/` is copied to the root; no build change) with reveal.js 6.0.2 vendored in `promo/slides/vendor/reveal/` (reveal.js, reveal.css, notes plugin, LICENSE); RepoScout look, Archivo via `../app/vendor/fonts/`, images from `../img/` (26 Oct crops). Tests (red first): 6 sections in order + links, only local files, notes on every content slide, numbers match README §1 and the spike CSV (5/50 recomputed with `classify_bucket`). The personal-data test now uses `build_pages.LOCAL_PATH_RE` (its looser pattern flagged `protocol:\/\/` in reveal's bundled markdown regex). Checked in a browser at 1280×720 and 1920×1080. 215 pytest + 66 node. Remaining: 4.2 (push, user's PR, live check), then archive.

## 2026-11-28 (later) — Slides live; `presentation-slides` archived

PR (`slides`) merged; Pages run succeeded (`2477990`). Live check of `/slides/`: 6 slides, Archivo loads, 3 images load, arrow keys reach the closing slide, `reveal.css?v=2477990`. Task 4.2 done (6/6). Archived on branch `archive-slides`: new main spec `openspec/specs/presentation-slides/spec.md` (4 requirements) from the ADDED requirements; `pages-publishing` "Published layout" replaced by the MODIFIED version (adds `slides/` and the "Slides address" scenario); `openspec validate --specs --strict` 7/7. Moved to `openspec/changes/archive/2026-11-28-presentation-slides/`. No active changes. Submitted address: esst-prog2.github.io/RepoScout/slides/.

## 2026-11-28 (later) — Slides: full speaker notes

Branch `slides-speaker-notes` from `main` (after PR #21, the archive). Replaced every `<aside class="notes">` in `promo/slides/index.html` with the full talk script (paragraphs; promise on slide 1; "one search, one sentence, alive or not" on slides 1, 2 and the closing slide, which now has notes too; pronunciation hints for MCP and AngularJS on slide 2). Public wording only, since notes are part of the published page. Checked in gstack browse on the built site: `Reveal.getSlideNotes()` returns notes for all 6 slides, every `aside.notes` has `display: none` on the slides. No spec change needed (the spec asks for notes on every content slide). 215 pytest + 66 node tests pass.

## 2026-11-28 (later) — Slides 3 and 5 simplified

Same branch `slides-speaker-notes`. The user found slides 3 and 5 (and their speech) too specific and not explanatory enough. Slide 3: "Why it works: one answer key, two programs", a plain lead line, Command line (Python) → answer key ← Website (JavaScript), `tests/fixtures/rules.json` as a caption (the spec requires the fixture to be shown), the 90-day rule as "updated 89 days ago → active / 90 days ago → slowing", one "test of the test" box with the 5/3 numbers as a small line. Slide 5: each item has a "today's limit →" caption above it. Notes for both rewritten in plain language (exam + answer key comparison on 3). Checked at 1280×720 in gstack browse. Headings still match the spec's order. 215 pytest + 66 node tests pass.

## 2026-11-28 (later) — Slide 1 explains the name

Same branch. The user wanted the name and its meaning at the start and fewer new words overall. Slide 1 gets one line, "RepoScout = repo, a project on GitHub + scout, who goes ahead and reports back" (`.name`), between the audience line and the promise; its notes explain the name, which also defines "repo" once for the rest of the talk. Slide 4's notes drop "side branch" for plain words. Checked at 1280×720 (needed a fresh URL in gstack browse because of a cached page). 215 pytest + 66 node tests pass.
