# mariamsafaey.github.io

My portfolio site, published with GitHub Pages at <https://mariamsafaey.github.io/>.

It is a single `index.html` file: markup, styles in one inline `<style>` block, no build step. Sections are anchored as `#about`, `#education`, `#experience`, `#courses`, `#certificates`, `#projects`, `#skills` and `#contact`, with the type set in IBM Plex Sans and IBM Plex Mono loaded from Google Fonts.

## Editing

Everything is in `index.html`. Change the text or the styles there and commit to `main`.

## Certificates

`assets/certificates/` holds the certificate documents (`*.pdf`) and a JPEG preview of each one. To add a certificate, copy one `<li>` in the certificates section of `index.html` and change its link, image, issuer, name and dates; the grid takes care of the layout.

## Publishing

`.github/workflows/static.yml` deploys the repository root to GitHub Pages on every push to `main`. There is nothing to build or install.
