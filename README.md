# Online Home of Rajkumar

[![Live site](https://img.shields.io/badge/Live%20site-rajkumaar.co.in-7E57C2)](https://rajkumaar.co.in/)
[![Deploy Hugo site to Pages](https://github.com/rajkumaar23/rajkumaar23.github.io/actions/workflows/site.yml/badge.svg)](https://github.com/rajkumaar23/rajkumaar23.github.io/actions/workflows/site.yml)
![Hugo extended 0.164](https://img.shields.io/badge/Hugo%20extended-0.164-FF4088?logo=hugo&logoColor=white)
![Congo theme](https://img.shields.io/badge/Theme-Congo%20v2.14-00ADD8)

Source for [https://rajkumaar.co.in/](https://rajkumaar.co.in/), built with Hugo and the Congo theme, plus a small custom presentation layer that reuses Congo’s design tokens.

## Quick start

Requirements:

- Hugo extended **0.164** or newer
- Go **1.20** or newer, used to fetch the Congo Hugo module

Start a local server:

```bash
hugo server --gc --baseURL "http://localhost:1313/"
```

Create a production build:

```bash
hugo --gc --minify --baseURL "https://rajkumaar.co.in/"
```

The generated site is written to `public/`.

## Repository layout

| Area | Location |
|---|---|
| Hugo configuration | `config/` |
| Markdown content and pages | `content/` |
| Custom layouts and partials | `layouts/` |
| Custom CSS and JavaScript | `assets/css/`, `assets/js/` |
| Hand-written data used by layouts | `data/` |
| Static fallback data | `static/data/` |
| GitHub Pages workflow | `.github/workflows/site.yml` |

## Live data

The site intentionally avoids rebuilding just to refresh public counters:

- Project stars, forks, and languages are hydrated from the GitHub API by `assets/js/gh-stats.js`, with a short browser-session cache and an optional committed fallback.
- Bookshelf data is queried from the Literal.club GraphQL API at page load.
- `scripts/bake_data.py` regenerates the GitHub fallback snapshot when desired.

## Branches and deployment

The public site is built and deployed from the **`congo`** branch by `.github/workflows/site.yml`. Other branches are safe places for content and theme experiments; open a pull request rather than pushing directly to the deployment branch.

See [README-DEPLOY.md](README-DEPLOY.md) for additional notes about the custom Congo layer and the preview artifacts.
