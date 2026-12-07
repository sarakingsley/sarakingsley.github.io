# Faculty website (Quarto + GitHub Pages)

Pages: Home · Courses · Publications · Software · Data · Blog · Résumé — light and dark themes, RSS feed for the blog, site search.

## Publish

1. Create a GitHub repo named **`YOUR-GITHUB-USERNAME.github.io`** (this name gives you the root URL `https://YOUR-GITHUB-USERNAME.github.io`).
2. Push the contents of this folder to its `main` branch.
3. In the repo: **Settings → Pages → Build and deployment → Source: GitHub Actions**.
4. Every push to `main` rebuilds and deploys the site (`.github/workflows/publish.yml`). The first run takes ~2 minutes.

Preview locally with `quarto preview` (install from <https://quarto.org/docs/get-started/>).

## Personalize — find and replace these placeholders

| Placeholder | Where |
|---|---|
| `Your Name`, `YN` | everywhere; `YN` is in `assets/img/*.svg` |
| `YOUR-GITHUB-USERNAME` | `_quarto.yml`, `index.qmd`, `courses/*.yml`, `software/software.yml`, `resume/index.qmd` |
| `you@andrew.cmu.edu`, `Room XXXX`, `95-XXX` | `index.qmd`, `courses/*.yml` |
| Job title | `subtitle:` in `index.qmd`, and `resume/index.qmd` |
| Scholar / LinkedIn URLs | `_quarto.yml`, `index.qmd` |

A quick way to find them all: `grep -rn "YOUR-GITHUB-USERNAME\|Your Name\|XXX" --include=*.qmd --include=*.yml .`

## Where content lives

| Page | Edit this file |
|---|---|
| Home / bio / news | `index.qmd` — swap `assets/img/headshot.svg` for a photo (e.g. `headshot.jpg`) and update `image:` |
| Courses | `courses/current.yml`, `courses/past.yml` |
| Publications | `publications/publications.yml` — wrap your name in `**…**` to bold it; grouped by year automatically |
| Software | `software/software.yml` |
| Data | `data/data.yml` |
| Résumé | replace `assets/files/cv.pdf`; edit the summary in `resume/index.qmd` |
| Blog | add `blog/posts/YYYY-MM-DD-slug/index.qmd` (copy the welcome post's header) |
| Theme | `assets/styles/light.scss`, `dark.scss` (colours), `common.scss` (fonts, layout) |

Card and list layouts come from `_templates/*.ejs`; you shouldn't need to touch them.
