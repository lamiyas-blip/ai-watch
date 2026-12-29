# Instructions for coding agents

Read `HANDOFF.md` first. It holds the project's history, how it runs, known problems and open items.

- The app is plain HTML, CSS and JavaScript in one file, `docs/index.html`. There is no build step and no framework.
- The watcher is Node 20+ (`scripts/`), with one dependency, `fast-xml-parser`.
- `main` is live. GitHub Pages serves `docs/`, so a push there updates https://lamiyas-blip.github.io/ai-watch/ within a few minutes.
- This repo is public. Never commit the ntfy topic name or anything personal. The topic lives only in the GitHub secret `NTFY_TOPIC`.

Before you start: `git pull --rebase`. A bot commits to `main` several times a day, so any copy goes out of date within hours.

Before every commit that changes `scripts/` or `feeds.json`:

1. `npm ci`
2. `npm test`
3. `DRY_RUN=1 node scripts/watch.mjs` prints notifications instead of sending them. It still rewrites `docs/feed.json` and `data/seen.json`, so undo that with `git checkout -- docs/feed.json data/seen.json`.

Rules that are easy to break:

- `docs/feed.json` and `data/seen.json` belong to the bot. Do not edit them by hand. If a rebase conflicts on them, keep the version from `origin/main`.
- Do not empty `data/seen.json`. It stops old posts from being sent again, and holds the YouTube channel ids already looked up.
- A feed's `id` in `feeds.json` is its key. Renaming one makes the watcher treat it as new: the next run records its posts without sending notifications, and bookmarks saved under the old ids no longer match.
- When you update prices in `docs/index.html`, change `PRICES_CHECKED` and `PRICES_ISO` together.
- Bookmarks and predictions are in the browser under `aiwatch:flags` and `aiwatch:preds`. Renaming those keys, or moving the app to another address, loses them.
- If you change which files the app needs offline, update `SHELL` and raise the `CACHE` version in `docs/sw.js`.
