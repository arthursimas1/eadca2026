# EADCA 2026 — Bio-Inspired AI for Networking

Slidev deck for Arthur J. Simas's EADCA 2026 presentation, **Making Bio-Inspired AI Experimentally Accessible for Networking**.

## Local development

Requires Node.js 24 (see `.nvmrc`).

```sh
npm ci
npm run dev       # browser preview with presenter notes
npm run build     # static site at the domain root in dist/
npm run export    # PDF export using Playwright Chromium
```

## GitHub Pages

The site is published at **https://arthursimas1.github.io/eadca2026/**.

Pushes to `main` trigger `.github/workflows/deploy.yml`, which installs the pinned dependencies, builds with the `/eadca2026/` base path, excludes presenter notes from the public bundle, and deploys `dist/` using GitHub's official Pages actions. Hash-based slide routes remain usable after refresh on the static host.

To reproduce the public build locally:

```sh
npm run build:pages
```

## Project files

- `slides.md`: slide content, structure and presenter notes.
- `style.css`: Graphite Cyan theme tokens and reusable layout classes.
- `public/images/`: figures used by the deck.
- `skeleton.md`: narrative plan used to produce the deck.
- `palette-options.html`: interactive comparison of dark palettes.
- `.github/workflows/deploy.yml`: GitHub Pages build and deployment.

The deck distinguishes proposed components from existing ones and does not claim measured energy savings or completed cross-platform portability.
