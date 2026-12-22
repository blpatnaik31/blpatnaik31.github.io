# Working in this repo

This is the GitHub Pages repo for https://blpatnaik31.github.io/. Read README.md first.

## Never edit tpm/, fde/ or arch/

Those folders are copies. `.github/workflows/sync-portfolios.yml` overwrites them every
hour from their source repos, and `guard-synced-folders.yml` fails any PR that touches
them. Make portfolio changes in the source repo instead:

| Folder here | Source repo | Path in source |
| --- | --- | --- |
| `tpm/` | `blpatnaik31/tpm-portfolio` | repo root: `index.html`, `app.js`, `styles.css` |
| `fde/` | `blpatnaik31/fde-portfolio` | `site/` |
| `arch/` | `blpatnaik31/arch-portfolio` | `site/` |

Changes merged to a source repo's `main` show up here on the next sync, or right away
via Actions -> Sync portfolios -> Run workflow.

## What is edited here

Only `index.html` (landing page), `README.md`, `CLAUDE.md`, `.nojekyll` and
`.github/workflows/`. Work on a branch and open a PR; `main` publishes immediately.
