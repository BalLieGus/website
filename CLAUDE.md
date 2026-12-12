# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Single-page personal/company website for BalLieGus (Maarten Balliere, freelance Cloud Architect & Engineer), served at www.balliegus.be, plus the online CV at www.balliegus.be/bio/. The homepage is hand-written static HTML/CSS at the repo root; the CV is a Hugo site in `bio/` (almeida-cv theme, content in `bio/data/content.yaml`, see `bio/README.md`). There is no package manager, linter or test suite.

## Development

Homepage: open `index.html` directly, or serve the folder with `python -m http.server 8000`. CV: `hugo server --source bio` (Hugo Extended).

Deployment: `.github/workflows/deploy.yml` runs on every push to `main`. It copies `index.html`, `CNAME` and `assets/` into `_site/`, builds `bio/` with Hugo into `_site/bio/`, and deploys to GitHub Pages (Pages source: GitHub Actions). `ci.yml` builds the CV on pull requests. Keep `CNAME` and the custom domain setting in place, or www.balliegus.be breaks.

## Structure

- `index.html` — the entire site. Sections (`#home`, `#about`, `#services`, `#contact`) are anchored from the navbar; nav links must have the `nav-link` class so the mobile menu closes on click.
- `assets/css/style.css` — all styling. Design tokens (colors, spacing, font sizes, shadows) are CSS custom properties on `:root`; reuse them rather than hard-coding values. Responsive breakpoints are at 768px (hamburger menu) and 480px, at the end of the file.
- `assets/js/main.js` — vanilla JS, no dependencies: footer year, `.scrolled` class on the navbar after 50px scroll, and the mobile menu toggle (`.active` on `#nav-menu` / `#nav-toggle`). It relies on the element IDs `year`, `navbar`, `nav-toggle`, `nav-menu`.
- `assets/imgs/` — logo (also the favicon), photo (`man.png`) and service icons.
- `bio/` — the Hugo CV site, linked from the navbar, hero and contact list as the relative URL `bio/`. Its history was imported from the former `BalLieGus/bio` repo with `git subtree`.

## Conventions

- The homepage mirrors the CV's look (two-column sheet, Oswald headings, Roboto body, green `#1a8e46` with `#cfe8d6` side column). The colours are also set in `bio/config.toml`; change both together.
- Keep the homepage dependency-free apart from the Oswald/Roboto Google Fonts: no frameworks or other CDNs.
- Icons in the contact section and footer are inline SVGs using `stroke="currentColor"`/`fill="currentColor"` so they pick up CSS colors.
- Contact tiles are `<a class="contact-card">` elements so the whole tile is clickable; keep them as anchors.
- Contact details (email, phone, VAT number, address) appear in several places in `index.html` (CTA, contact cards, company info) — update all occurrences together.
