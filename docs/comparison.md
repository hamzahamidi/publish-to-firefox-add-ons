# How the Firefox action compares

What seven tools for publishing to AMO run and how they submit.

Recorded on 26 September 2026 from each project's repository and, for web-ext, its npm entry.

| Tool | What runs | Notes |
| --- | --- | --- |
| This action | The TypeScript source in `src/`, no runtime packages | Adds versions with `POST .../versions/` to an add-on it has read; never creates an add-on |
| [web-ext sign](https://github.com/mozilla/web-ext) | Mozilla's official CLI, 10.7.0 with 26 runtime dependencies | Submits with `PUT /api/v5/addons/addon/{guid}/`, which creates an add-on when the ID is unknown. Caches the upload with a checksum of the package, so a re-run does not upload again |
| [kewisch/action-web-ext](https://github.com/kewisch/action-web-ext) | `node24`, wraps web-ext | v2.0, April 2026 |
| [wdzeng/firefox-addon](https://github.com/wdzeng/firefox-addon) | A bundled `index.cjs` | v1.2.1, June 2026 |
| [browser-actions/release-firefox-addon](https://github.com/browser-actions/release-firefox-addon) | | Latest release v0.2.1, July 2024 |
| [cardinalby/webext-buildtools-firefox-addons-action](https://github.com/cardinalby/webext-buildtools-firefox-addons-action) | `node20` | Latest release 1.0.10, March 2024 |
| [PlasmoHQ/bpp](https://github.com/PlasmoHQ/bpp) | Multi-store | Last push February 2025 |

All of them take the AMO key and secret, because AMO offers no other route. A search of the mozilla organization on GitHub found no official Mozilla action.
