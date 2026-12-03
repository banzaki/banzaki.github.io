# Portfolio

Bruno Queiroz's developer portfolio: one static page with a short story, a grid of projects
(every project with equal weight), the stack, contact and a CV download.

**Live:** https://banzaki.github.io (GitHub Pages, served from `main`).

![Desktop preview](docs/screenshots/preview-desktop-first-screen.png)

## Run it

No build step. From this folder:

```
python -m http.server 4321
```

Then open http://localhost:4321. `assets/cv-bruno-queiroz.pdf` (English) and `-pt.pdf` (Portuguese) are
the public CVs: copies of the CVs in Documents/Carreira with the phone number removed.

## Why plain HTML, CSS and JavaScript

A one-page content site: the starter standard's default for landing pages. Project data lives
in one array at the bottom of `index.html`; adding a project is adding an object.

## Files

- `index.html`: the whole page.
- `docs/research.md`: what good developer portfolios do, and what recruiters say they look for.
- `docs/github-profile-proposal.md`: proposed profile README, pinned repos and per-repo fixes.
- `docs/screenshots/`: preview captures, desktop (1366 px) and phone (375 px).
