# AGENTS.md — spread-yellow-pages

Public static navigation directory and archive site served via GitHub Pages (default branch `main`).

## Layout
- `index.html`, `.nojekyll`: public tool directory (dark/light toggle, search, category filter, drag-and-drop order).
- `anthropic/`: static archive subpage (`index.html`, `app.js`, `style.css`, `data/latest.json`, `data/history.json`).
- `scripts/prepare_site.py`: stages the public site into gitignored `_site/` and injects SHA-256 12-hex `?v=<digest>` for `anthropic/app.js` and `anthropic/style.css`.
- `scripts/collect_anthropic.py`, `scripts/continue_monitoring.py`: scheduled collector (`curl_cffi==0.13.0` in `scripts/requirements.txt`) and self-dispatch helper.
- `tests/`: `test_collector.py`, `test_continuation.py`.

## Public Safety & Subpage Invariants
- Never hardcode private authentication entrypoints, hidden-path dashboards, API keys, tokens, or credentials in `index.html`, `README.md`, `anthropic/`, or tests.
- When adding any public static file, add it explicitly to the allowlist in `scripts/prepare_site.py` so `_site/` only ships intended public assets.
- `anthropic/` tracks only Bitget public round (`poolType == 1`, never VIP `poolType == 2`) and Gate project 69 (`coin == "ANT"`, unknown cap stored as `null`, never `0`). Preserve stale threshold (`STALE_MS = 900000`) and 90-day history cap (`25920` samples).
- `collect_anthropic.py` rejects source age `< -300s` or `> 900s`, preserves prior valid values, and records `null` history gaps on fetch failure.
- `continue_monitoring.py` reads `GITHUB_REPOSITORY`, `MONITOR_GITHUB_TOKEN`, and `GITHUB_RUN_ID` to schedule `anthropic-monitor.yml` on `main`.

## Local Verification & Preview
```bash
pip install -r scripts/requirements.txt
python -m unittest discover -s tests
python scripts/prepare_site.py
python -m http.server 8765  # preview /anthropic/
```

## Deployment
- Pushing to `main` triggers `.github/workflows/deploy-pages.yml` when `index.html`, `.nojekyll`, `anthropic/**`, `scripts/prepare_site.py`, or the workflow file changes.
- `.github/workflows/anthropic-monitor.yml` runs every 5 min (`3-59/5 * * * *`), updates `anthropic/data/{latest,history}.json` on `main`, and deploys `_site/`.
