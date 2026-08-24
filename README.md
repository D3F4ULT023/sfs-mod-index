# sfs-mod-index

Automatically builds an `index.json` containing all available SFS mods
(sourced from GitHub repos + the SFS forum), which the patched ModInstaller
loads in-game.

## Setup

1. Under **Settings → Actions → General → Workflow permissions**, enable
   "Read and write permissions".
2. Under the **Actions** tab → "Update Mod Index" → manually trigger it once
   via "Run workflow".
3. After that, an `index.json` will appear in the repo root, reachable at:
   ```
   https://raw.githubusercontent.com/<your-username>/sfs-mod-index/main/index.json
   ```
   You'll need this URL for the DLL patch (`INDEX_URL` in `Requests.cs`).

The Action then runs automatically every day at 06:00 UTC (schedule can be
adjusted in `.github/workflows/update-index.yml`).

## Before the first run, still adjust

In `scripts/build_index.py`:
- `GITHUB_SEARCH_TOPIC` — which GitHub topic is used to find mods
- `scrape_forum_metadata()` — CSS selectors may need adjusting to match the
  real sfsforum.com HTML
