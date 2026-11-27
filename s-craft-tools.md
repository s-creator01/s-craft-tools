# S-Craft Tools

S-Craft Tools is a free, open-source browser toolkit for PDF, image, text, video, audio, time and number tasks. The public site works in the browser. The repository also supports a local Node.js server for media workflows.

## Recent Changes

- 2026-11-27 — Refreshed the browser catalog and repository artwork, added direct navigation to All Tools, and updated the public copy to describe the live website.

## Current features

| Area | Status |
| --- | --- |
| Tool catalog | Verified Working. All Tools shows 70 distinct tools. The seven category pages, search, Favorites, Quick Access and saved settings were exercised in Chromium. |
| File and utility tools | Verified Working for the representative operations covered by the current acceptance tests, including PDF operations, image exports and local media processing. Browser and local media use different engines. |
| Searchable PDF OCR | Partially Implemented. Availability depends on a local OCR engine and language data. |

## UI and data

The catalog supports light and dark themes, including saved appearance preferences. On small screens the category navigation scrolls horizontally. Favorites and Quick Access use stable IDs in browser storage. The hosted toolkit is designed to process files in the browser. See [SAFETY.md](SAFETY.md) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for current review scope and licensing.

## Development and deployment

Run `npm start` for the loopback server. See the [README](README.md) for the fixture and test commands. Run `npm run build:media` for the GitHub Pages media bundle and corresponding source download. Pages publishes from the `main` branch through the Publish S-Craft Tools workflow.

Keep the project’s AGPL-3.0-only license and third-party notices intact. For future changes, verify representative tool results, browser navigation and at least one narrow viewport.
