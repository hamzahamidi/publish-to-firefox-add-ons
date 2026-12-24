# Publish to Firefox Add-ons

What the add-on needs first, the full listed workflow, a dry run and following a version through review.

## Before you start

- The add-on must already exist on AMO. The action adds versions to it and never creates an add-on; submit the first version in the Developer Hub.
- `manifest.json` must have `browser_specific_settings.gecko.id`, equal to `addon-id` letter for letter. The action refuses a package with no Gecko ID (`applications.gecko.id` is also read when `browser_specific_settings` is absent, as AMO does), because AMO attaches a package without an ID to whatever add-on the request names. Manifest V3 requires the ID for signing; for Manifest V2, adding the ID the add-on already has changes nothing on AMO.
- A listed version needs a name, summary, categories and license on the add-on. Set them in the Developer Hub; the action does not edit the listing.
- Every release needs a new version number. AMO accepts each number once per add-on, across both channels and forever, deleted versions included. A listed version must also be greater than the latest signed listed version.
- A new listed version disables older listed versions that are still awaiting review.
- One writer per add-on. Two runs at the same time still end with one version, and the second reports `skipped`, but each run spends upload quota. The concurrency group in the examples keeps releases one at a time.
- The ZIP holds the contents of your extension folder, with `manifest.json` at its root, not the folder itself. A `.xpi` file works too.
- Keep the secret out of the build output. AMO revokes a key it finds in an uploaded package.

## Listed

```yaml
on:
  push:
    tags: ['v*']

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@v7
        with:
          persist-credentials: false
      # ... build your extension into dist/ ...
      - run: cd dist && zip -qr ../extension.zip .
      - uses: actions/upload-artifact@v7
        with:
          name: extension
          path: extension.zip

  firefox:
    needs: build
    runs-on: ubuntu-latest
    environment: firefox-add-ons
    permissions: {}
    concurrency:
      group: firefox-add-ons
      cancel-in-progress: false
    steps:
      - uses: actions/download-artifact@v8
        with:
          name: extension
      - uses: hamzahamidi/publish-to-firefox-add-ons@v1
        with:
          api-key: ${{ secrets.AMO_API_KEY }}
          api-secret: ${{ secrets.AMO_API_SECRET }}
          addon-id: my-extension@example.com
          zip: extension.zip
          channel: listed
```

The build runs in its own job, so your build tools and their dependencies never run next to the AMO secrets. The Firefox job needs no token permissions: it only downloads the ZIP and runs this action. It waits for approval in the `firefox-add-ons` environment, and the concurrency group keeps two releases from uploading at the same time.

`channel` has no default, because the two channels lead to different outcomes: `listed` makes the version public on addons.mozilla.org once Mozilla approves it, and `unlisted` gets it signed for you to distribute yourself.

## Trying it first

Add `dry-run: true` to the step. The run checks the inputs and the package, scans for the credentials, reads the site status, the add-on, the author role, the version and the upload list, then prints what a real run would send. It sends no POST or PATCH request, so it proves that the credentials work and that the account is an author of the add-on without uploading anything. To start a dry run by hand, give the workflow a `workflow_dispatch` trigger and pick a release tag under "Use workflow from", because the environment admits only tag runs.

## After a listed submission

A listed version usually ends the run as `unreviewed`. The outputs let a later step or job follow it:

```yaml
      - id: amo
        uses: hamzahamidi/publish-to-firefox-add-ons@v1
        with:
          api-key: ${{ secrets.AMO_API_KEY }}
          api-secret: ${{ secrets.AMO_API_SECRET }}
          addon-id: my-extension@example.com
          zip: extension.zip
          channel: listed
      - if: always() && steps.amo.outputs.version-id != ''
        env:
          VERSION: ${{ steps.amo.outputs.version }}
          STATE: ${{ steps.amo.outputs.state }}
          EDIT_URL: ${{ steps.amo.outputs.edit-url }}
        run: echo "Firefox $VERSION is $STATE on AMO: $EDIT_URL" >> "$GITHUB_STEP_SUMMARY"
```

To wait for the review, run the same job again later with `wait: true` and a `wait-timeout` of up to 360 minutes. The action finds the version, reports `skipped` and waits until AMO signs or rejects it.
