# AGENTS.md

## Cursor Cloud specific instructions

This repository is a **static HTML/CSS/JS website** ("Maria Mindal — Portfolio"). There is no build step, no package manager, and no dependencies to install (see `README.md`).

### Running the site (dev)
Serve the repo root as static files, then open `http://localhost:8080/`:
- `python3 -m http.server 8080` (Python 3 is available), or
- `npx serve .` (Node is available)

### Lint / Test / Build
None are configured — there is no linter, test framework, or build tooling in this repo. "Build" is a no-op because the site is served as-is.

### Non-obvious caveats
- The repo currently tracks only `index.html` and `README.md`. The CSS, JS, additional pages (`about.html`, `collections.html`, etc.), and image assets referenced by `index.html` and `README.md` are **not present**. As a result, the served page renders **unstyled**, the hero image and `js/data.js`/`js/main.js` fail to load, and navigating to any page other than the home page returns a 404. This is the current repository state, not a setup error — do not treat missing CSS/JS/assets or 404s as environment problems.
- Google Fonts are loaded from a CDN and fail gracefully to system fonts if network access is blocked.
