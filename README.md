# prabhant.github.io

Personal academic & research website for **Prabhant Singh**, combining a **split-canvas living index** (inspired by `valladares.dev`: fixed left index with colored micro-badges, color-flood hover highlights, expandable `①–④` cluster rows, and per-section light/dark chromatic shifts) with a **single-line ink portrait centerpiece** and **Malika Favre / Figure/Ground flat-colour procedural D3 plates**.

## Files

- `index.html` — complete offline-ready single-file website (ready to push directly to `prabhant/prabhant.github.io`)
- `.nojekyll` — disables Jekyll processing on GitHub Pages so `index.html` is served directly

## Rebuilding after edits

- Design, layout, motifs, and views live in `../prabhant-site-v2/` (`styles.css`, `motifs.js`, `app.js`, `build.py`)
- Publication metadata (all 20 Google Scholar works + verified links + BibTeX) is read from `../figure-ground-template/sites/prabhant-github-io/site.json`

Rebuild with:
```bash
python3 "../prabhant-site-v2/build.py"
```
