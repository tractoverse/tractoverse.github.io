# tractoverse.github.io

The tractoverse organization landing page, served at
<https://tractoverse.github.io/>.

This repo is the GitHub **user site** for the `tractoverse` organization: its
`main` branch is published directly at the org root by GitHub Pages.

## What's here

- `index.html` — a static landing page in the tractoverse dark brand: the meta
  hex logo, the ecosystem diagram, and one card per core package, each linking
  to its documentation website and to the meta-package site at
  <https://tractoverse.github.io/tractoverse/>.
- Brand assets copied from the `tractoverse/tractoverse` package
  (`inst/brand/`): the logo PNGs and `ecosystem.svg`.

## Updating

The tractoverse package is the **single source of truth** for brand assets.
When logos or the ecosystem diagram change there, copy the updated files from
`inst/brand/logos/*.png` and `inst/brand/ecosystem.svg` into this repo and
re-render `index.html` if needed, then open a PR to `main`.

Pages is enabled with **Deploy from a branch** (source = `main`, path = `/`),
so a push to `main` publishes immediately.
