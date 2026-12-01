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
- Brand assets synced from the `tractoverse/tractoverse` package
  (`inst/brand/`): the logo PNGs and `ecosystem.svg`.

## Updating

Brand assets are **not edited here**. The tractoverse package is the single
source of truth, and its `sync-org-site.yaml` workflow copies
`inst/brand/logos/*.png` and `inst/brand/ecosystem.svg` here automatically on
every push to the package's `main` branch that touches `inst/brand/**` (or via
manual `workflow_dispatch`). That workflow commits and pushes to this repo's
`main` with a fine-grained `ORG_SITE_PAT` secret that has `Contents: Read and
write` here.

Manual edits to this repo are for `index.html` and `README.md` only: update
`index.html` when the page structure or the asset filenames change, then commit
and push to `main` (a PR is fine, but the branch is admin-mergeable).

Pages is enabled with **Deploy from a branch** (source = `main`, path = `/`),
so a push to `main` publishes immediately.
