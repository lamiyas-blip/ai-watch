# AI Watch: handoff

Written on 29 December 2026, when the project moved from Claude to another AI tool. It was rebuilt from the code, the git history, the run logs and the first version of the app, not from the original chat. Reasons for decisions are given only where those sources show them.

## Where things stand

| Item | Status on 29 December 2026 |
|---|---|
| Live app | https://lamiyas-blip.github.io/ai-watch/ loads |
| Code | This repo, branch `main`. There are no other branches. |
| Scheduled job | Running. The last 100 runs, back to 26 November, all succeeded. |
| Tests | `npm test` passes |
| Feeds | 34 configured, 27 working and 7 failing on the last run (see Known problems) |
| Phone notifications | **Not confirmed.** They depend on the `NTFY_TOPIC` secret and the phone, which could not be checked from here. |
| Older copy | A private Claude artifact, also called "AI Watch". This repo replaces it. |

Nothing is half-finished in the code.

## Where the project lives

GitHub is the main copy. The job runs there, the app is served from there, and the bot commits new data there several times a day. The code was first committed from a Mac on 4 October 2026, and a second change to `docs/index.html` was uploaded through the GitHub website the same day. So a copy on a computer that has not been pulled since then is missing that change and all later data.

To continue anywhere:

```
git clone https://github.com/lamiyas-blip/ai-watch.git
cd ai-watch
npm ci
npm test
```

Nothing in the project needs Claude or any paid AI service to run.

## What the owner asked for

- A personal mobile app with AI news, papers and AGI predictions in one place.
- A flag to read something later.
- A notification when something new is posted.
- The backend route: feeds checked on a schedule, with push notifications. The first version was a page that could not check the web by itself.

## How it works

1. `.github/workflows/watch.yml` runs `scripts/watch.mjs` on a schedule, or by hand from the Actions tab.
2. The script reads `feeds.json`, fetches each feed (5 at a time, 2 tries each) and compares it with `data/seen.json`.
3. It writes the newest 400 items at most to `docs/feed.json`, with the status of each source.
4. New items from feeds with `"notify": true` go to the phone through ntfy.sh: up to 6 messages per run, then one summary.
5. The workflow commits changed data as `ai-watch-bot`, and GitHub Pages publishes `docs/`.

A feed's first run only records what exists, so adding one does not flood the phone. If a feed fails, its earlier items stay in the app.

## The app

- **New:** the feed, filtered by type, with a "New" tag for items since the last visit. The note at the bottom lists failing sources.
- **Sources:** a searchable, hand-written list of books, news, X accounts, papers, Reddit and YouTube.
- **Tools:** AI plan and API prices, and which tool suits which job. Hand-written.
- **AGI:** forecasts on a 2026 to 2050 scale, signals to watch, and a personal prediction log.
- **Saved:** items to read, and items read.

## Files

| File | What it holds |
|---|---|
| `feeds.json` | Sources to watch, and which ones notify |
| `scripts/watch.mjs` | The job itself |
| `scripts/lib.mjs` | Feed parsing, comparing, notifications |
| `scripts/test.mjs` | Tests for `lib.mjs` |
| `docs/index.html` | The whole app, including the `SOURCES`, `FORECASTS`, `PLANS`, `API` and `USES` lists |
| `docs/sw.js`, `docs/manifest.webmanifest`, `docs/icon-*.png` | Offline shell, app name and icons |
| `docs/feed.json`, `data/seen.json` | Written by the bot |
| `README.md` | First-time setup |

## Settings that are not in the repo

- Secret `NTFY_TOPIC` (Settings, Secrets and variables, Actions). GitHub never shows a secret's value again, so read the topic name from the ntfy app on the phone.
- Actions need read and write workflow permissions.
- Pages is served from branch `main`, folder `/docs`.

Bookmarks and the prediction log are only in the browser of each device. They are not in this repo and there is no export.

## Known problems

Counts cover the 338 saved feed updates from 4 October to 29 December 2026.

| Problem | Detail |
|---|---|
| smol.ai and Simon Willison have never worked | Failed in all 338, with "Entity expansion limit exceeded". The XML parser stops after 1,000 escaped characters. See the fix below. |
| Import AI and Don't Worry About the Vase usually fail | HTTP 403 in 320 of 338. The sites refuse GitHub's servers most of the time. Both are notify sources, so their posts arrive late. |
| Reddit has never worked | All three subreddits failed in all 338. Now it is HTTP 429 (too many requests). r/LocalLLaMA also hit the parser limit until November. |
| Hacker News fails about half the time | Mostly HTTP 502 from hnrss.org. |
| YouTube fails now and then | HTTP 404, 500 or 503. It recovers by itself. |
| Checks are much rarer than planned | The schedule says every 30 minutes. GitHub actually ran it about every 7 hours (median of the last 100 runs), with one gap of 26 hours. |
| Prices are out of date | Last checked 3 October 2026. The app shows its own warning. The Gemini 3.8 Flash introductory rate is listed as ending 31 December 2026. |
| Forecasts are out of date | Also from about October 2026. The AI Impacts row is marked as quoted from memory and needs a source. |

Fix for the parser limit, tried on a made-up feed but not on the two real ones. In `scripts/lib.mjs`, replace `processEntities: true` with:

```js
processEntities: { enabled: true, maxTotalExpansions: 100000, maxExpandedLength: 5000000 },
```

## Suggested next steps

1. Apply the parser fix, then run the workflow by hand and check the source list in the app.
2. Run the workflow with "Send a test notification" ticked, to confirm the phone still gets messages.
3. If 7 hours is too slow, start the workflow from an outside scheduler through `workflow_dispatch`, or move the job to another host.
4. Find another route for the two newsletters and Reddit, or remove Reddit.
5. Refresh the prices and forecasts.
6. Add export and import for bookmarks and predictions.
