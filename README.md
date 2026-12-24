# Publish to Firefox Add-ons

Publish new versions of an existing Firefox add-on to addons.mozilla.org (AMO) from GitHub Actions, listed or unlisted.

### [Documentation website](https://hamidihamza.com/extension-publishing/firefox/)

[![CI](https://github.com/hamzahamidi/publish-to-firefox-add-ons/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/hamzahamidi/publish-to-firefox-add-ons/actions/workflows/ci.yml)
[![GitHub Marketplace](https://img.shields.io/github/v/release/hamzahamidi/publish-to-firefox-add-ons?label=Marketplace&logo=github)](https://github.com/marketplace/actions/publish-to-firefox-add-ons)
[![license](https://img.shields.io/github/license/hamzahamidi/publish-to-firefox-add-ons)](LICENSE)

- **Safe to run again.** It reads AMO first and does not upload a version that already exists.
- **Checks the package first.** The add-on ID must match `manifest.json`, and no ZIP may contain the API key or secret.
- **More than uploads.** It can also send release notes and a source ZIP, and download the signed XPI.

Publishing to Chrome or Edge too? See [which action to use](#related-actions).

## Quick start

1. **Check the add-on.** It must already exist on AMO, and `manifest.json` must hold its Gecko ID. See the [requirements](https://hamidihamza.com/extension-publishing/firefox/publish/#before-you-start).
2. **Create the API key and secret.** Store them in a `firefox-add-ons` environment, as the [credentials guide](https://hamidihamza.com/extension-publishing/firefox/credential/) shows.
3. **Add the workflow.** Copy the [listed workflow](https://hamidihamza.com/extension-publishing/firefox/publish/#listed) to `.github/workflows/publish.yml`. Add your build commands and replace `addon-id` with your Gecko ID. To distribute the signed file yourself, change the Firefox job as in the [unlisted guide](https://hamidihamza.com/extension-publishing/firefox/unlisted/).
4. **Release.** Raise `version` in `manifest.json`, commit, and push a tag such as `v1.2.3`. Approve the job if GitHub asks.

To test first, add `dry-run: true` to the Firefox step. For an unlisted version, also leave out the steps that use the signed file. A [dry run](https://hamidihamza.com/extension-publishing/firefox/publish/#trying-it-first) checks the package, the credentials and your access to the add-on, and uploads nothing.

If your code is bundled or minified, Mozilla asks for the source too. See [source code and notes](https://hamidihamza.com/extension-publishing/firefox/source-and-notes/).

The publish job in that workflow:

```yaml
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

## Inputs

<details>
<summary>Show all 13 inputs</summary>

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `api-key` | yes | | The API key (JWT issuer) from the API Credentials page, `user:12345:678`. Store it as its own secret |
| `api-secret` | yes | | The API secret from the same page. Store it as its own secret, never inside a JSON secret |
| `addon-id` | yes | | The add-on's Gecko ID, such as `name@example.com` or `{UUID}`. It must equal the Gecko ID in the package (`browser_specific_settings.gecko.id`, or `applications.gecko.id` in older manifests), and the add-on must exist on AMO |
| `zip` | yes | | Path to the package, `.zip` or `.xpi`, with `manifest.json` at its root. At most 200,000,000 bytes |
| `channel` | yes | | `listed` (public on addons.mozilla.org after Mozilla's review) or `unlisted` (signed for you to distribute) |
| `source` | no | | Path to a `.zip` of the source code, sent with the version. It must be a different file from `zip` |
| `release-notes` | no | | Release notes, sent as English (`en-US`) |
| `approval-notes` | no | | Notes for Mozilla's reviewers, such as build instructions, at most 3,000 characters. Only Mozilla and the add-on's authors see them |
| `compatibility` | no | | JSON: the applications and versions the version supports, as AMO's `compatibility` field. An array such as `["firefox","android"]`, or an object such as `{"firefox":{"min":"128.0","max":"*"},"android":{"min":"142.0"}}`. See [Compatibility](docs/compatibility.md) |
| `wait` | no | `false` | `true` waits until AMO signs the version, or rejects it, before the step ends |
| `signed-xpi` | no | | Unlisted only. Waits for signing, then writes the verified signed XPI to this path, creating its folders |
| `wait-timeout` | no | 15, applied by the action | Minutes to wait, 1 to 360. Needs `wait: true` or `signed-xpi` |
| `dry-run` | no | `false` | `true` runs every local check and every read, then reports what would happen without uploading or changing anything |

The action refuses inputs that would do nothing, before any request: `wait-timeout` without `wait: true` or `signed-xpi`, and `signed-xpi` with `channel: listed`.

</details>

## Outputs

<details>
<summary>Show all 6 outputs</summary>

| Output | Description |
| --- | --- |
| `result` | `submitted` (this run created the version), `skipped` (the version already existed in this channel) or `dry-run` (a dry run for a new version) |
| `state` | AMO's file status when the action finished: `unreviewed`, `public` or `disabled`. Empty for a dry run of a new version |
| `version` | The version from `manifest.json` |
| `version-id` | AMO's numeric version id, once the version exists |
| `edit-url` | The version's page in the Developer Hub |
| `signed-xpi` | The path of the verified signed XPI, after a successful download |

Each output is written as soon as it is known. A run that fails while waiting, setting notes or downloading still passes `result`, `state`, `version-id` and `edit-url` to steps with `if: always()`.

</details>

## Guides

| Guide | What it covers |
| --- | --- |
| <a id="before-you-start"></a><a id="usage"></a><a id="listed"></a><a id="trying-it-first"></a><a id="after-a-listed-submission"></a>[Publish](https://hamidihamza.com/extension-publishing/firefox/publish/) | Requirements, the full workflow, a dry run and Mozilla's review |
| <a id="the-credential"></a>[API credentials](https://hamidihamza.com/extension-publishing/firefox/credential/) | Create, store and rotate the key and secret |
| <a id="unlisted-with-the-signed-file"></a>[Unlisted versions](https://hamidihamza.com/extension-publishing/firefox/unlisted/) | Wait for signing and get the signed XPI |
| <a id="source-code-and-notes"></a>[Source code and notes](https://hamidihamza.com/extension-publishing/firefox/source-and-notes/) | What reviewers need for bundled code |
| <a id="compatibility"></a>[Compatibility](https://hamidihamza.com/extension-publishing/firefox/compatibility/) | Set applications and versions |
| <a id="next-to-the-chrome-action"></a><a id="coming-from-the-chrome-action"></a>[Firefox next to Chrome](https://hamidihamza.com/extension-publishing/firefox/with-chrome/) | One workflow for both stores |
| <a id="what-it-does"></a><a id="what-a-re-run-does"></a><a id="rate-limits"></a><a id="limits"></a>[How it works](https://hamidihamza.com/extension-publishing/firefox/how-it-works/) | Each step, re-runs, rate limits and limits |
| <a id="trust-and-security"></a><a id="every-request-the-action-makes"></a><a id="tokens"></a><a id="what-it-does-not-do"></a><a id="the-code"></a><a id="how-it-is-checked"></a><a id="your-side"></a>[Trust and security](https://hamidihamza.com/extension-publishing/firefox/trust-and-security/) | Every request, the code and how it is checked |
| <a id="how-it-compares"></a><a id="why-this-action"></a>[Comparison](https://hamidihamza.com/extension-publishing/firefox/comparison/) | Why this action, next to other tools |
| <a id="faq"></a><a id="can-it-run-without-a-stored-secret"></a><a id="is-it-safe-to-re-run-a-release"></a><a id="why-does-it-not-reuse-my-earlier-upload"></a><a id="can-it-create-my-add-on"></a><a id="why-did-amo-revoke-my-key"></a><a id="does-it-work-with-the-chrome-actions-zip"></a><a id="is-it-made-by-mozilla"></a>[FAQ](https://hamidihamza.com/extension-publishing/firefox/faq/) | Short answers to common questions |

The same pages are in this repository under [docs/](docs/README.md).

## Related actions

- **One job per store:** use this action with the [Chrome](https://github.com/hamzahamidi/publish-to-chrome-web-store) and [Edge](https://github.com/hamzahamidi/publish-to-edge-add-ons) actions. Each job holds only its own store's credentials, and you can retry one store alone.
- **One step for two or three stores:** use [Publish to Extension Stores](https://github.com/hamzahamidi/publish-to-extension-stores). The workflow is shorter, but one job holds every credential.

## Development

See [CONTRIBUTING.md](CONTRIBUTING.md). Report a vulnerability as described in [SECURITY.md](SECURITY.md).

## License

[MIT](LICENSE)

Not affiliated with or endorsed by Mozilla. Firefox is a trademark of the Mozilla Foundation.
