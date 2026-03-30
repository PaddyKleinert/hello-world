# CLAUDE.md

This file provides guidance for AI assistants working in this repository.

## Repository Overview

This is a **GitHub Pages starter website** — a minimal static site used as a learning project for GitHub fundamentals. The repository is the canonical "hello-world" template created by GitHub to introduce new users to repositories, commits, and GitHub Pages.

## Repository Structure

```
hello-world/
├── index.html          # Main webpage rendered by GitHub Pages
├── styles.css          # Stylesheet for the webpage
├── images/
│   └── create-octocat.png  # Octocat image displayed in README
└── README.md           # GitHub onboarding guide (do not modify)
```

### File Descriptions

- **`index.html`** — The GitHub Pages entry point. Contains a single `<p>` placeholder and an Octocat `<img>` tag. This is the primary file users are expected to edit.
- **`styles.css`** — Applies a centered, monospace layout to the page content (resets margins, centers the `#octocat` image and `<p>` elements).
- **`images/create-octocat.png`** — Static image asset referenced only from `README.md`.
- **`README.md`** — GitHub's onboarding documentation. Explains repositories, GitHub Pages, and commits. Not part of the website itself.

## Development Workflow

This is a purely static project with no build step, package manager, test suite, or linter.

### Viewing the site locally

Open `index.html` directly in a browser — no server required.

### Making changes

1. Edit `index.html` for content changes.
2. Edit `styles.css` for visual/layout changes.
3. Commit and push; GitHub Pages automatically deploys from the default branch.

### Branch conventions

- Default branch: `master`
- Feature/AI branches follow the pattern: `claude/<short-description>-<id>`

## Key Conventions

- **No build artifacts** — there is nothing to compile or bundle.
- **No dependencies** — no `package.json`, `requirements.txt`, or any other dependency file.
- **No tests** — the project has no test framework.
- **Minimal HTML** — `index.html` uses a legacy `<LINK>` tag (uppercase) and no `lang` attribute; preserve existing style unless explicitly asked to modernize.
- **README.md is canonical GitHub content** — do not rewrite it; it serves as onboarding documentation, not project-specific docs.

## GitHub Pages

The site is published via GitHub Pages from the `master` branch root. The live URL follows the pattern `https://<username>.github.io/` once the repository is renamed to `<username>.github.io`.
