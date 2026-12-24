# Firefox next to Chrome

One workflow that publishes to both stores from separate jobs, and how the inputs of the two actions map.

## Next to the Chrome action

The sister action [publish-to-chrome-web-store](https://github.com/hamzahamidi/publish-to-chrome-web-store) publishes the Chrome build. Give each store its own job and environment:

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
      # ... build dist/chrome/ and dist/firefox/ ...
      - run: |
          (cd dist/chrome && zip -qr ../../chrome.zip .)
          (cd dist/firefox && zip -qr ../../firefox.zip .)
      - uses: actions/upload-artifact@v7
        with:
          name: extension
          path: |
            chrome.zip
            firefox.zip

  chrome:
    needs: build
    runs-on: ubuntu-latest
    environment: chrome-web-store
    permissions:
      id-token: write
    concurrency:
      group: chrome-web-store
      cancel-in-progress: false
    steps:
      - uses: actions/download-artifact@v8
        with:
          name: extension
      - id: auth
        uses: google-github-actions/auth@v3
        with:
          workload_identity_provider: ${{ vars.CWS_WIF_PROVIDER }}
          service_account: ${{ vars.CWS_SERVICE_ACCOUNT }}
          token_format: access_token
          access_token_scopes: https://www.googleapis.com/auth/chromewebstore
          access_token_lifetime: 1800s
          create_credentials_file: false
          export_environment_variables: false
      - uses: hamzahamidi/publish-to-chrome-web-store@v1
        with:
          access-token: ${{ steps.auth.outputs.access_token }}
          publisher-id: your-publisher-id
          item-id: abcdefghijklmnopabcdefghijklmnop
          zip: chrome.zip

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
          zip: firefox.zip
          channel: listed
```

The Google token exists only in the `chrome` job and the AMO secret only in the `firefox` job, and a failure in one store does not stop the other. The Chrome job's one-time Google Cloud setup is in the Chrome action's documentation, under [Setting up Workload Identity Federation](https://github.com/hamzahamidi/publish-to-chrome-web-store/blob/main/docs/oidc-setup.md). The example builds one ZIP per browser. When one ZIP suits both browsers, pass the same file to both steps; this action needs only `browser_specific_settings.gecko.id` in its manifest.

## Coming from the Chrome action

| Chrome action | This action | Why |
| --- | --- | --- |
| `access-token`, or `client-id`, `client-secret` and `refresh-token` | `api-key` and `api-secret` | AMO accepts only a JWT signed with the account's key and secret |
| `publisher-id` | none | The key identifies the account |
| `item-id` | `addon-id` | The Gecko ID from `manifest.json` |
| `zip` | `zip` | Same meaning; a `.xpi` works too |
| `crx` | none | AMO signs the package itself |
| `publish` | none | AMO has no drafts: creating the version submits it |
| `dry-run` | `dry-run` | Same meaning |
| `deploy-percentage`, `rollout-only`, `skip-review`, `block-on-warnings`, `publish-type` | none | AMO has no equivalent |
| none | `channel`, `source`, `release-notes`, `approval-notes`, `compatibility`, `wait`, `wait-timeout`, `signed-xpi` | AMO concepts |
| outputs `result`, `state`, `version` | `result`, `state`, `version` | Same names; the values are AMO's |
| none | outputs `version-id`, `edit-url`, `signed-xpi` | Let a later step follow the version |
