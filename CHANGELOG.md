# Changelog

## 1.1.1

- The README is about 400 words long and starts with the [documentation website](https://hamidihamza.com/extension-publishing/firefox/). The guides are in `docs/`, development notes in `CONTRIBUTING.md`, and older README links still work.
- The action works the same as 1.1.0. Only the version in its User-Agent header changes.

## 1.1.0

- Adds the `compatibility` input: AMO's applications and versions for the version, as an array or an object of `min` and `max`. It goes in the create request, or in the PATCH that follows a multipart create with source, and a re-run changes a version whose compatibility differs.
- Stops before any request when `compatibility` sets Firefox for Android versions that `gecko_android` in `manifest.json` already sets, since AMO refuses that change.

## 1.0.0

First release.

- Publishes a new version of an existing Firefox add-on to addons.mozilla.org through the v5 API, in the listed or unlisted channel. It never creates an add-on or edits the listing.
- Checks the package before any request: the Gecko ID in `manifest.json` must equal `addon-id`, the ZIP must be within AMO's limits, and neither the package nor the source ZIP may contain the API key or secret.
- Looks the version number up first, so a re-run never submits a version twice, and resolves a lost answer by reading AMO's state before it writes again.
- Uploads the source ZIP with the version, sets release notes (`en-US`) and approval notes, and fills only fields that are missing on a re-run.
- Waits for signing on request, and downloads and verifies the signed file of an unlisted version.
- `dry-run: true` runs the local checks and every read, and reports the requests a real run would send.
- Signs a JWT for each authenticated request, masks the API key, the API secret and every token, and sends them only to addons.mozilla.org, refusing redirects.
- Written in TypeScript that Node 24 runs directly, with no bundle and no runtime dependencies.
