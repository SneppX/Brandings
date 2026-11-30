# Contributing to SneppX Brandings

Thank you for helping maintain a consistent SneppX identity.

## Before contributing

1. Check the existing asset catalog for duplicates and current approved variants.
2. Confirm that you own the submitted work or have permission to redistribute it.
3. Include source files and export details where applicable.
4. Include license and attribution information for all third-party material.
5. Do not present proposals as approved assets.

## Asset naming

Use lowercase kebab-case names. Include a meaningful role or variant where needed, for example:

- sneppx-wordmark-horizontal-dark.svg
- sneppx-symbol-monochrome.svg
- sneppx-app-icon-512.png

Avoid names such as final2.svg, new-logo.png, or latest-final.svg.

## Required catalog update

Add every distributable asset to metadata/assets.json. Use a unique identifier and repository-relative path. Set the initial status to draft unless a maintainer explicitly approves it.

## Source and exports

- Keep canonical editable sources in the relevant source/ directory.
- Put optimized SVG exports in svg/.
- Put raster exports in raster/.
- Do not commit generated caches, temporary files, or unrelated product source code.
- Do not overwrite an existing approved asset without documenting the change.

## Review checklist

- [ ] Ownership and redistribution rights are clear.
- [ ] Asset is correctly named and placed.
- [ ] Source and export variants are included where appropriate.
- [ ] SVG files contain no scripts, event handlers, or external references.
- [ ] Catalog entry is complete and points to an existing file.
- [ ] Usage notes and background compatibility are documented.
- [ ] Approval status is correct.
- [ ] No secrets, personal data, or unrelated build output is included.

## Approval

Only a SneppX maintainer can approve an asset for official use. Until approval is recorded in the catalog, use the asset only for review and discussion.
