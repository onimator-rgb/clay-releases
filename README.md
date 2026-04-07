# Clay Local — Releases

Auto-update manifest for [Clay Local](https://github.com/onimator-rgb/clay-local) (private).

This repo hosts `update.json` which the Clay Local desktop app checks on startup to detect new versions.

## How updates work

1. App starts → checks `update.json` from this repo
2. If newer version exists → shows banner in UI
3. User clicks "Download & Install" → downloads .exe from GitHub Release
4. App restarts with new version

## Releasing a new version

```bash
# From the clay-local project:
python scripts/push_update.py 1.1.0 "- Added feature X"
```

This bumps the version, builds .exe, creates a GitHub release, and updates `update.json`.
