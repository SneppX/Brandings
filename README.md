# SneppX Brandings

The official source of truth for SneppX brand identity and approved brand assets.

This repository stores the visual identity used across SneppX products, websites, documentation, social channels, presentations, and community materials. It is an asset and brand-guidance repository; application source code and product documentation belong in their respective repositories.

## Repository status

The repository is being established. Only assets that have been reviewed and explicitly approved should be treated as official. Files marked as drafts, explorations, or proposals are not approved brand assets.

## Brand principles

- **Consistency:** use the same approved identity across all SneppX properties.
- **Clarity:** prefer clean, legible, recognizable marks over decorative complexity.
- **Practicality:** provide appropriate variants for light and dark backgrounds, small sizes, and print.
- **Integrity:** never stretch, recolor, redraw, or combine official marks outside the documented rules.
- **Accessibility:** maintain sufficient contrast and provide text alternatives for meaningful imagery.
- **Traceability:** preserve editable source files and document the origin, license, and approval status of external assets.

## Planned structure

```text
Brandings/
├── README.md
├── BRAND_GUIDELINES.md
├── ASSET_CATALOG.md
├── CONTRIBUTING.md
├── LICENSE
├── assets/
│   ├── logos/
│   │   ├── source/
│   │   ├── svg/
│   │   └── raster/
│   ├── icons/
│   ├── colors/
│   ├── typography/
│   ├── backgrounds/
│   ├── social/
│   ├── templates/
│   └── products/
│       ├── sneppx-alg/
│       ├── sneppxov/
│       └── vstodo/
├── docs/
│   ├── usage/
│   └── decisions/
├── metadata/
│   └── assets.json
└── .github/
    └── workflows/
```

Directories are introduced with tracked placeholder files as approved assets are added. No placeholder artwork should be mistaken for an official logo.

## Quick rules

1. Use original vector sources (prefer SVG) as the canonical logo format.
2. Export raster variants from canonical sources; do not edit raster exports as masters.
3. Keep clear space, minimum size, and background-contrast requirements from [Brand Guidelines](BRAND_GUIDELINES.md).
4. Check [Asset Catalog](ASSET_CATALOG.md) for approval status and permitted usage.
5. Do not publish unapproved drafts as official SneppX branding.
6. Do not add third-party fonts, icons, photographs, or illustrations without recording their license and attribution requirements.

## Asset status

| Status | Meaning |
| --- | --- |
| Approved | Reviewed and authorized for official use |
| Draft | Work in progress; not for public use |
| Deprecated | Superseded; retain only for historical reference |
| Restricted | Use only for the documented purpose |

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) before adding or changing assets. Every asset change must include its source file, exported variants where relevant, catalog entry, and license/attribution details.

## Ownership

This repository is maintained by the SneppX organization. Product teams should link to approved assets here instead of maintaining unofficial copies.
