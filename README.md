# ServAns assets

![ServAns banner](png/banner_background.png)

[![License: brand assets](https://img.shields.io/badge/license-brand%20assets-lightgrey.svg)](LICENSE)

Brand files for ServAns: the logo, icon and banner variants, plus the teaser videos used on the
website and in release posts.

This repository contains no application code. It exists so the website, dashboard, bot, documentation
and social posts all use the same artwork instead of copied or recreated versions.

| Repository | What it is |
| --- | --- |
| [assets](https://github.com/ServAns-development/assets) | This brand and media repository |
| [ServAns-website](https://github.com/ServAns-development/ServAns-website) | The main analytics dashboard |
| [ServAns](https://github.com/ServAns-development/ServAns) | The Paper/Purpur/Folia telemetry plugin |
| [ServAns-discord-bot](https://github.com/ServAns-development/ServAns-discord-bot) | Support tickets and Discord moderation |

## What is here

| Path | Contents |
| --- | --- |
| `svg/logo.svg` | Full wordmark / logo |
| `svg/icon_white.svg`, `svg/icon_black.svg` | App icon on light and dark backgrounds |
| `svg/icon_background.svg` | Icon with its background plate |
| `svg/banner.svg`, `svg/banner_background.svg` | Wide banner with and without its background |
| `png/` | PNG exports of the same logo, icon and banner files |
| `videos/` | Six ServAns teaser videos, `ServAns_Teaser_1.mp4` to `ServAns_Teaser_6.mp4` |

The website and ticket dashboard copy the SVG files into their `public/assets` folders. The landing
page embeds three of the teasers from the ServAns YouTube channel.

## Using the assets

- Prefer the SVG files for screens, docs and print. Use PNG only where SVG is not supported.
- Keep the logo's proportions and clear space. Do not stretch, rotate or crop it.
- Pick the white or black icon variant to match the background, or use the version with the
  background plate when contrast is uncertain.
- Do not recolour the logo or rebuild it from another font. If a use case needs a different format or
  colour, add a new export here rather than editing an existing file in another repository.
- The teaser videos may be linked or embedded when talking about ServAns.

## Forking

ServAns is a project identity, not a generic icon pack. If you fork the code and run your own public
instance, use your own name and artwork so users do not confuse it with the official service. You can
keep the files in this repository for local development, but do not present a fork as the official
ServAns project. The exact terms are in [LICENSE](LICENSE).

If you contribute new assets, add both the SVG source and a PNG export where useful, keep the existing
file names, and mention what changed in the pull request.
