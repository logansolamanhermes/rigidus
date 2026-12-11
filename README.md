# RIGIDUS® Brand Identity Guidelines

Static documentation framework for the RIGIDUS® identity system — plain HTML, CSS and Markdown. No framework, no bundler, no build step required to view it.

Live: https://logansolamanhermes.github.io/rigidus/

## Skin

RIGIDUS® is skinned from its own doctrine, not from a shared shell: Olive Drab #3D4035, Raw Canvas #E6DFD3, Rust #9E2A2B, industrial box portal, FORTIFIED..

Olive-drab ground, raw-canvas text, rust signal. Stencil Saira Stencil One display, monospace technical type, riveted-box chrome, heavy grotesque rules, basecamp expedition language.

## Structure

```
index.html              00 Overview & Contents
01-brand-mission.html   01 Brand Mission & Behavior
02-logo-box.html   02 Logo & The Industrial Box Portal
03-graphic-ingredients.html  03 Graphic Ingredients
04-typography.html      04 Typography & Hierarchy
05-color-volume.html    05 Color & Brand Volume
06-photography.html     06 Photography & Art Direction
07-motion-broadcast.html 07 Motion & Broadcast
08-apparel-labeling.html 08 Apparel & Labeling
09-digital-social.html  09 Digital, Social & Co-Branding
10-factory-sourcing.html  Module 2 · Factory Sourcing Matrix
11-launch-budget.html     Module 3 · Launch Budget & Financial Projection
12-gtm-roadmap.html       Module 4 · Go-To-Market Roadmap

content/                Markdown — the source of truth
  _config.json          title, mantra, nav order, groups, links
  _search.json          generated search index
assets/css/rigidus.css     design tokens + layout (brand skin)
assets/js/rigidus.js       theme, drawer, search, TOC highlight (content is baked in at build time; no runtime renderer)
assets/img/             drop artwork here — slots pick it up automatically
tools/build_pages.py    renders content/*.md into pure static .html pages (no runtime fetch)
tools/build_search.py   regenerates content/_search.json
```

## Adding or editing a page

1. Edit or add `content/<slug>.md`.
2. Register it in `content/_config.json` under `nav` (`num`, `title`, `slug`, `href`, `group`).
3. Run `python3 tools/build_search.py` so the ⌘K index includes it, then `python3 tools/build_pages.py`.

## Deployment

`.github/workflows/deploy.yml` publishes to GitHub Pages on every push to `main` (Source: GitHub Actions). `.nojekyll` is present so the legacy Jekyll deployment cannot drop underscore-prefixed files.
