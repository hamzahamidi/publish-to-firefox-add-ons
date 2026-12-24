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

## Why this action

- **Safe to re-run.** The action looks the version number up on AMO before it uploads, so a re-run never submits a version twice, and it fills in the release notes or source code that an interrupted run left out.
- **Checks before it writes.** The Gecko ID in `manifest.json` must match `addon-id`, the package and the source ZIP are scanned for the API key and secret, and the add-on's state and the account's author role are read before anything is uploaded.
- **Honest about review.** Mozilla reviews listed versions, which can take a day or more. The action reports `unreviewed` and hands over the version id and its Developer Hub page instead of holding the job. For an unlisted version it can wait for signing and write the verified signed XPI.
- **Auditable.** About 2,000 lines of TypeScript with no runtime dependencies and no build step, sending the credential to one host, addons.mozilla.org.
- **Source code and notes in the same run.** A source ZIP for reviewers, release notes and approval notes, each set once and never overwritten by a re-run.
- **AMO's API leaves the checks to you.** An upload can be used for one version, a version number can never be used again on the add-on, deleted versions included, and AMO keeps no hash of the bytes you sent. The action reads AMO's state before every write and after any lost answer, so a retried job cannot burn a version number or submit twice. See [What it does](how-it-works.md#what-it-does).
- **It never creates a listing.** `web-ext sign` submits with `PUT /api/v5/addons/addon/{guid}/`, which creates a new add-on when the ID is unknown, so a typo can create a listing. This action only adds versions to an add-on it has read, after checking the Gecko ID inside the package.
- **The credential cannot be short-lived, so the action contains it.** It masks the key, the secret and every token it signs, refuses to upload a package that contains the key or secret, and sends them only to addons.mozilla.org.
