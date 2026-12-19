# blpatnaik31.github.io

The GitHub Pages site for Lokapati Bhogela's portfolios, live at
**https://blpatnaik31.github.io/**.

It is a plain static site: hand-written HTML, CSS and vanilla JavaScript. There is
no framework, no package manager and no build step. What is in this repository is
exactly what GitHub Pages serves.

> **Read this first:** the `tpm/`, `fde/` and `arch/` folders are **copies** that a
> workflow pulls from three other repositories every hour. Edit those portfolios in
> their source repos, not here, or your change will be overwritten.
> See [Where to make a change](#where-to-make-a-change).

---

## Repository map

```
.
├── index.html                       Landing page ("chooser") linking to the portfolios
├── .nojekyll                        Tells GitHub Pages to serve files as-is (no Jekyll)
├── CLAUDE.md                        Rules for AI coding sessions (never edit tpm/, fde/, arch/)
├── .github/
│   └── workflows/
│       ├── sync-portfolios.yml      Hourly job that copies the three portfolios in
│       └── guard-synced-folders.yml Fails any PR or push that hand-edits tpm/, fde/, arch/
├── tpm/                             Portfolio 01, Technical Program Management   (SYNCED)
│   ├── index.html                   Page shell: header, nav, footer, empty <main>
│   ├── app.js                       All content, hash router, and Markdown document viewer
│   ├── styles.css                   Shared design system (teal accent)
│   └── artifacts/*.md               Templates shown in the in-site document viewer
├── fde/                             Portfolio 02, Forward-Deployed Engineering   (SYNCED)
│   ├── index.html
│   ├── app.js
│   ├── styles.css                   Same design system, violet accent
│   └── fde.css                      FDE-only extras (flow diagrams, code blocks, eval tables)
└── arch/                            Portfolio 03, Solution & AI Architecture (DRAFT, SYNCED)
    ├── index.html
    ├── app.js
    ├── styles.css                   Same design system, violet accent
    ├── arch.css                     Architecture-only extras
    ├── case-studies/*.md            Full write-ups shown in the document viewer
    └── decisions/*.md               ADRs shown in the document viewer
```

| Path | Owned by | Edit here? |
| --- | --- | --- |
| `index.html` | this repo | **Yes** |
| `README.md`, `.nojekyll` | this repo | **Yes** |
| `CLAUDE.md`, `.github/workflows/*` | this repo | **Yes** |
| `tpm/*` | `blpatnaik31/tpm-portfolio`, private (repo root: `index.html`, `app.js`, `styles.css`, plus `artifacts/`) | No, edit the source repo |
| `fde/*` | [`blpatnaik31/fde-portfolio`](https://github.com/blpatnaik31/fde-portfolio), public (`site/` folder) | No, edit the source repo |
| `arch/*` | `blpatnaik31/arch-portfolio`, private (`site/` folder, plus `case-studies/` and `decisions/`) | No, edit the source repo |

### Public URLs

| URL | Serves |
| --- | --- |
| `/` | `index.html` (landing page) |
| `/tpm/` | TPM portfolio. Pages: `#/`, `#/work`, `#/work/<slug>`, `#/artifacts`, `#/artifacts/<slug>`, `#/doc/artifacts/<file>.md`, `#/about` |
| `/fde/` | FDE portfolio. Pages: `#/`, `#/projects`, `#/projects/<slug>`, `#/principles`, `#/about` |
| `/arch/` | Architecture portfolio (draft). Pages: `#/`, `#/case-studies`, `#/case-studies/<slug>`, `#/decisions`, `#/principles`, `#/about`, `#/doc/<case-studies or decisions>/<file>.md` |

---

## How the pages work

Each portfolio is a tiny single-page app:

1. `index.html` holds only the shell: `<head>` meta tags, the header and nav, an empty
   `<main id="main-content">`, and the footer. Then it loads `app.js`.
2. `app.js` starts with **data arrays** (the content), then a set of `render…()`
   functions that turn that data into HTML strings, then a `render()` router that
   reads `window.location.hash` and picks the right page.
3. Links between pages are hash links such as `#/work/baxter-senior-tpm`, so the site
   works on GitHub Pages with no server-side routing.
4. An unknown hash falls through to `renderNotFound()`, the in-page 404.

The landing page `index.html` is standalone. It reuses `tpm/styles.css` for its look
and adds a small `<style>` block of its own for the chooser cards.

### Where the content lives in each `app.js`

| Portfolio | Data to edit | Notes |
| --- | --- | --- |
| TPM | `caseStudies` (case studies), `artifacts` (delivery templates), `skillRows` (About page skills matrix) | Each case study's `visual` key selects a hand-built diagram in `visualFor()`. Each artifact's `source` is the Markdown file its **Read the template** button opens in the document viewer. |
| FDE | `projects`, `principles` | Project diagrams are data, drawn by `diagram()` using the icon set in `KINDS`. |
| Arch | `caseStudies`, `planned` (upcoming studies), `decisions`, `principles` | Each case study's and ADR's `file` is the Markdown file the document viewer opens. |

Page copy that is not in a data array (hero text, the About page bio, credentials,
the toolkit list) is written inline in the matching `renderHome()` / `renderAbout()`
function. Header, nav and footer text are in that portfolio's `index.html`.

---

## Where to make a change

### Landing page (this repo)

Edit `index.html` at the root.

- **Add a portfolio card:** copy one `<a class="work-card">…</a>` block inside
  `.work-grid` and point its `href` at the new folder (for example `newfolder/`).
- **Mark a card as a draft:** add the `draft` class and a
  `<span class="draft-tag">Draft</span>` inside `.card-index`, as the Arch card does.
- **Contact links:** the `.chooser-links` block at the bottom.
- The heading still reads "Two portfolios" on purpose, because the third one is a draft.
  Change it when the architecture portfolio goes public.

### A portfolio's content (source repos)

1. Open the source repo from the table above and edit the same file there
   (`tpm-portfolio/app.js`, `fde-portfolio/site/app.js`, `arch-portfolio/site/app.js`, …).
2. Merge to that repo's `main` branch.
3. The change reaches this site on the next hourly sync, or sooner if you run the
   sync by hand (see [Deployment](#deployment)).

Common edits:

- **Add a case study or project:** copy an existing object in the data array, give it
  a new unique `slug` (it becomes the URL), and update the fields. Cards, detail pages
  and the "more" sidebars all pick it up automatically.
- **Change a bio or headline:** search `app.js` for the sentence. Most hero and About
  copy is in `renderHome()` and `renderAbout()`.
- **Change the name, nav or footer:** edit that portfolio's `index.html`. The display
  name appears in `<title>`, the meta and `og:` tags, the wordmark and the footer, so
  search for it and change every copy (also the root `index.html` here).
- **Change colors or spacing:** CSS custom properties sit at the top of `styles.css`
  (`--accent`, `--ink-muted`, …). The three `styles.css` files are the same apart from
  accent colors, so copy a shared fix to all three source repos.

> **No hot fixes here.** `tpm/`, `fde/` and `arch/` are locked: the guard check fails
> any PR that touches them, and the next sync would undo the edit anyway. Fix the
> source repo and run the sync by hand if it is urgent.

### Protecting the synced folders

`guard-synced-folders.yml` runs on every pull request and on pushes to `main`:

- **Pull request** that changes anything under `tpm/`, `fde/` or `arch/`: the
  **Guard synced folders** check fails, with a message pointing at the source repo.
- **Push to `main`** that changes those folders from anyone except
  `github-actions[bot]` (the sync): the run fails, so GitHub emails the pusher.

A workflow can flag a direct push but cannot stop it. To make the lock hard, add the
check to the repo's ruleset (Settings → Rules → Rulesets → the `main` ruleset):

1. Turn on **Require status checks to pass** and add **Guard synced folders**.
2. Under **Bypass list**, add **GitHub Actions** (the sync bot pushes straight to `main`).

The sync commits through the GitHub API so its commits are signed, which the existing
"Require signed commits" rule needs.

---

## Preview locally

There is nothing to install or build. Serve the repository root with any static file
server, then open it in a browser:

```bash
# from the repository root
python3 -m http.server 8000
# open http://localhost:8000/        landing page
#      http://localhost:8000/tpm/    TPM portfolio
#      http://localhost:8000/fde/    FDE portfolio
#      http://localhost:8000/arch/   Architecture portfolio
```

Use a server rather than opening `index.html` straight from disk: the landing page
loads `tpm/styles.css` by relative path and each portfolio loads its own scripts.

Before you merge, check that:

- every nav link on each portfolio opens a page, not the 404 screen;
- the browser console shows no errors;
- the layout holds at phone width (about 375px) as well as desktop.

---

## Deployment

### GitHub Pages

The site deploys from this repository's default branch (`main`) through GitHub Pages.
Any commit that lands on `main` (a merged pull request or a sync commit) is live within
a minute or two. `.nojekyll` makes Pages serve the files exactly as committed.

### The sync workflow

`.github/workflows/sync-portfolios.yml` keeps `tpm/`, `fde/` and `arch/` in step with
their source repos.

| Trigger | When |
| --- | --- |
| `schedule` | Every hour, at 23 minutes past |
| `workflow_dispatch` | By hand: **Actions → Sync portfolios → Run workflow** |
| `repository_dispatch` (`portfolio-updated`) | When a source repo sends that event, for an immediate sync |

What it does:

1. Checks out this repo and the `main` branch of each source repo. The source repos
   `tpm-portfolio` and `arch-portfolio` are private, so this uses the
   `PORTFOLIO_SOURCE_TOKEN` secret (see below).
2. Copies `index.html`, `app.js` and `styles.css` from `tpm-portfolio` into `tpm/`, and
   mirrors its `artifacts/` folder into `tpm/artifacts/`.
3. Mirrors `fde-portfolio/site/` into `fde/` and `arch-portfolio/site/` into `arch/`
   with `rsync --delete`, so files removed in the source are removed here too. Then
   mirrors `arch-portfolio/case-studies/` and `decisions/` into `arch/`.
   Dotfiles are skipped. If a source has no `site/` folder, that portfolio is left as is.
4. If something changed, creates the commit through the GitHub API as
   `github-actions[bot]` ("Sync portfolios from source repos") and moves `main` to it.
   Going through the API means GitHub signs the commit, which the repository's
   "Require signed commits" rule needs. A plain `git push` from the runner would be
   rejected.

It only stages `tpm/`, `fde/` and `arch/`, so the landing page, this README and the
workflows are never touched by it.

### The `PORTFOLIO_SOURCE_TOKEN` secret

`tpm-portfolio` and `arch-portfolio` are private (`fde-portfolio` stays public so its
code can be read and run), and the workflow's built-in token can only read this repo.
The sync therefore reads the source repos with a fine-grained personal access token:

1. GitHub → Settings → Developer settings → Fine-grained tokens → **Generate new token**.
2. Repository access: **Only select repositories** → the three source repos.
3. Permissions: **Contents: Read-only** (Metadata: Read-only is added automatically).
4. In this repo: Settings → Secrets and variables → Actions → **New repository
   secret**, named `PORTFOLIO_SOURCE_TOKEN`.

When the token expires, the sync fails at its checkout step. Generate a new one and
update the secret.

### Showing documents from private repos

Visitors cannot open the private repos, so the TPM and Arch sites never link to them.
Their templates, write-ups and ADRs are copied here by the sync and rendered by a small
Markdown viewer in each `app.js` at `#/doc/<path>.md` (headings, lists, tables, quotes
and code; Mermaid blocks show as labelled source). To publish a new document, add the
Markdown file in the source repo's `artifacts/`, `case-studies/` or `decisions/` folder
and point a link at `#/doc/<folder>/<file>.md`. The FDE site still links to its public
repo for code.

**To add a fourth portfolio:** add a checkout step and a copy step for the new source
repo in the workflow, add its folder to the `mkdir` and `git add` lines, then add a card
for it on the landing page.

To trigger a sync from a source repo right after it changes, that repo can send:

```bash
gh api repos/blpatnaik31/blpatnaik31.github.io/dispatches \
  -f event_type=portfolio-updated
```

(the token needs write access to this repository).

---

## Conventions

- Keep it dependency-free: no frameworks, bundlers or CDNs. Everything should keep
  working from a plain static server.
- Keep the folder layout and URLs (`/tpm/`, `/fde/`, `/arch/`) stable. They are shared
  on resumes and LinkedIn.
- Content strings in `app.js` are dropped straight into the page as HTML, so a stray
  `<` in copy will break markup. Write `&lt;` instead (or wrap code in the `code()`
  helper in FDE and Arch, which escapes it for you).
- Work on a branch and open a pull request into `main`. Avoid pushing straight to
  `main`, because that publishes immediately.
