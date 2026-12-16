# SneppX Brand Asset Catalog

This catalog is the source of truth for brand asset status and usage.

No official artwork is registered yet. Do not infer that an asset is approved merely because it exists in the repository.

## Status definitions

| Status | Meaning |
| --- | --- |
| approved | Reviewed and authorized for official use |
| draft | Work in progress; not for public use |
| deprecated | Superseded; retained for historical reference |
| restricted | Authorized only for the documented purpose |

## Catalog requirements

Every entry in metadata/assets.json should include:

- Stable asset identifier
- Repository-relative path
- Asset category
- Human-readable description
- Approval status
- Variant and background compatibility, where relevant
- Dimensions or export details, where relevant
- Source and license/attribution information
- Reviewer and approval date for approved assets

## Current inventory

| Category | Approved | Draft references |
| --- | ---: | ---: |
| Logos and wordmarks | 0 | 5 |
| Icons and favicons | 0 | 2 |
| Color definitions | 0 | 0 |
| Typography | 0 | 0 |
| Backgrounds and patterns | 0 | 0 |
| Social and community graphics | 0 | 2 |
| Templates | 0 | 0 |

Five existing product/site assets have been copied into this repository as draft references. Five logo variants have now been added as draft references, with editable SVG masters and PNG/JPEG exports. None is approved as the canonical SneppX organization identity.

## Draft logo variants

See [assets/logos/README.md](assets/logos/README.md) for the five traced logo variants, export paths, dimensions, intended backgrounds, and provenance. All remain draft pending maintainer review.


## VSTodo and SFAA project logo families

Original draft logo families have been added for [VSTodo](assets/logos/vstodo/) and
[SFAA](assets/logos/sfaa/). Each family contains eight SVG masters and matching PNG
and JPEG exports: transparent horizontal wordmarks for GitHub theme switching,
solid-background horizontal lockups, vertical lockups, and transparent symbol marks.
See [PROJECT_LOGOS.md](assets/logos/PROJECT_LOGOS.md) for rationale and usage.
