# Publish to Firefox Add-ons

[![CI](https://github.com/hamzahamidi/publish-to-firefox-add-ons/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/hamzahamidi/publish-to-firefox-add-ons/actions/workflows/ci.yml)
[![CodeQL](https://github.com/hamzahamidi/publish-to-firefox-add-ons/actions/workflows/codeql.yml/badge.svg?branch=main)](https://github.com/hamzahamidi/publish-to-firefox-add-ons/actions/workflows/codeql.yml)
[![GitHub Marketplace](https://img.shields.io/github/v/release/hamzahamidi/publish-to-firefox-add-ons?label=Marketplace&logo=github)](https://github.com/marketplace/actions/publish-to-firefox-add-ons)
[![runtime deps](https://img.shields.io/badge/runtime%20deps-0-2ea44f)](package.json)
[![license](https://img.shields.io/github/license/hamzahamidi/publish-to-firefox-add-ons)](LICENSE)

Publish a new version of an existing Firefox add-on to addons.mozilla.org (AMO) from GitHub Actions, listed or unlisted, with safe re-runs and no runtime dependencies.

- **Safe to re-run.** The action looks the version number up on AMO before it uploads, so a re-run never submits a version twice, and it fills in the release notes or source code that an interrupted run left out.
- **Checks before it writes.** The Gecko ID in `manifest.json` must match `addon-id`, the package and the source ZIP are scanned for the API key and secret, and the add-on's state and the account's author role are read before anything is uploaded.
- **Honest about review.** Mozilla reviews listed versions, which can take a day or more. The action reports `unreviewed` and hands over the version id and its Developer Hub page instead of holding the job. For an unlisted version it can wait for signing and write the verified signed XPI.
- **Auditable.** About 2,000 lines of TypeScript with no runtime dependencies and no build step, sending the credential to one host, addons.mozilla.org.
- **Source code and notes in the same run.** A source ZIP for reviewers, release notes and approval notes, each set once and never overwritten by a re-run.

Full guides are in [docs/](docs/README.md) and on the [documentation site](https://hamidihamza.com/extension-publishing/firefox/).

## Quick start

After the [one-time setup](docs/credential.md) of a publishing account and two environment secrets, add this job to a workflow that runs when you push a release tag:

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

The ZIP comes from a `build` job that never sees the AMO secrets, shown in full under [Usage](docs/publish.md#listed). Add `dry-run: true` to the last step for a first run that uploads nothing.

## Why this action

- **AMO's API leaves the checks to you.** An upload can be used for one version, a version number can never be used again on the add-on, deleted versions included, and AMO keeps no hash of the bytes you sent. The action reads AMO's state before every write and after any lost answer, so a retried job cannot burn a version number or submit twice. See [What it does](docs/how-it-works.md#what-it-does).
- **It never creates a listing.** `web-ext sign` submits with `PUT /api/v5/addons/addon/{guid}/`, which creates a new add-on when the ID is unknown, so a typo can create a listing. This action only adds versions to an add-on it has read, after checking the Gecko ID inside the package.
- **The credential cannot be short-lived, so the action contains it.** It masks the key, the secret and every token it signs, refuses to upload a package that contains the key or secret, and sends them only to addons.mozilla.org.

For Chrome, the sister action [hamzahamidi/publish-to-chrome-web-store](https://github.com/hamzahamidi/publish-to-chrome-web-store) publishes with a short-lived token. The two run side by side in one workflow: see [Next to the Chrome action](docs/with-chrome.md#next-to-the-chrome-action). For Edge there is [publish-to-edge-add-ons](https://github.com/hamzahamidi/publish-to-edge-add-ons), and if you prefer one publish job over per-store credential isolation, [Publish to Extension Stores](https://github.com/marketplace/actions/publish-to-extension-stores) runs all three stores in one step.

Not affiliated with or endorsed by Mozilla. Firefox is a trademark of the Mozilla Foundation.

## The credential

AMO offers only an API key and secret. They belong to a Mozilla account, work on every add-on that account authors and never expire. Use an account made for publishing, with the developer role, and keep both values as secrets of a `firefox-add-ons` environment. See [the setup and rotation steps](docs/credential.md).

## Before you start

The add-on must already exist on AMO, `manifest.json` must carry its Gecko ID, and every release needs a version number never used on the add-on. See the [full checklist](docs/publish.md#before-you-start).

## Usage

- <a id="listed"></a>[Listed](docs/publish.md#listed): the full build and publish workflow
- <a id="unlisted-with-the-signed-file"></a>[Unlisted, with the signed file](docs/unlisted.md): wait for signing, verify the XPI and attach it to a release
- <a id="source-code-and-notes"></a>[Source code and notes](docs/source-and-notes.md): what reviewers need when the package is bundled or minified
- <a id="compatibility"></a>[Compatibility](docs/compatibility.md): set applications and versions the manifest cannot
- <a id="trying-it-first"></a>[Trying it first](docs/publish.md#trying-it-first): a dry run that checks the credentials and uploads nothing
- <a id="next-to-the-chrome-action"></a>[Next to the Chrome action](docs/with-chrome.md#next-to-the-chrome-action): one workflow, two stores, separate jobs
- <a id="after-a-listed-submission"></a>[After a listed submission](docs/publish.md#after-a-listed-submission): follow a version through review
- <a id="coming-from-the-chrome-action"></a>[Coming from the Chrome action](docs/with-chrome.md#coming-from-the-chrome-action): how the inputs map

## Inputs

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `api-key` | yes | | The API key (JWT issuer) from the API Credentials page, `user:12345:678`. Store it as its own secret |
| `api-secret` | yes | | The API secret from the same page. Store it as its own secret, never inside a JSON secret |
| `addon-id` | yes | | The add-on's Gecko ID, such as `name@example.com` or `{UUID}`. It must equal `browser_specific_settings.gecko.id` in the package, and the add-on must exist on AMO |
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

## Outputs

| Output | Description |
| --- | --- |
| `result` | `submitted` (this run created the version), `skipped` (the version already existed in this channel) or `dry-run` (a dry run for a new version) |
| `state` | AMO's file status when the action finished: `unreviewed`, `public` or `disabled`. Empty for a dry run of a new version |
| `version` | The version from `manifest.json` |
| `version-id` | AMO's numeric version id, once the version exists |
| `edit-url` | The version's page in the Developer Hub |
| `signed-xpi` | The path of the verified signed XPI, after a successful download |

Each output is written as soon as it is known. A run that fails while waiting, setting notes or downloading still passes `result`, `state`, `version-id` and `edit-url` to steps with `if: always()`.

## What it does

It checks the package, scans it for the credentials, reads the add-on and the version on AMO, uploads, creates the version and completes its notes. After a lost answer it reads AMO's state before writing again. See [every step](docs/how-it-works.md#what-it-does).

- <a id="what-a-re-run-does"></a>[What a re-run does](docs/how-it-works.md#what-a-re-run-does): the outcome for each place an earlier run can stop

## How it compares

A [comparison of seven tools](docs/comparison.md) by what they run and how they submit.

## Trust and security

The credential is sent only to addons.mozilla.org, as a JWT that lives at most 5 minutes. The key, the secret and every token are masked. The action has no runtime dependencies, and Node runs the TypeScript in `src/` as it is.

- <a id="every-request-the-action-makes"></a>[Every request the action makes](docs/trust-and-security.md#every-request-the-action-makes): each request, when it is sent and its token lifetime
- <a id="tokens"></a>[Tokens](docs/trust-and-security.md#tokens): how each JWT is built
- <a id="what-it-does-not-do"></a>[What it does not do](docs/trust-and-security.md#what-it-does-not-do): credentials, personal data, files, processes and telemetry
- <a id="the-code"></a>[The code](docs/trust-and-security.md#the-code): every file and its role
- <a id="how-it-is-checked"></a>[How it is checked](docs/trust-and-security.md#how-it-is-checked): tests, CodeQL, Scorecard and immutable releases
- <a id="your-side"></a>[Your side](docs/trust-and-security.md#your-side): what the key can reach

Report a vulnerability as described in [SECURITY.md](SECURITY.md).

## Rate limits

AMO allows an account 48 uploads and 24 submissions per day, with lower limits per minute and per hour. See [what each kind of run uses](docs/how-it-works.md#rate-limits).

## Limits

The action does not create add-ons, edit the listing or delete versions. Packages can hold up to 200,000,000 bytes. See [all limits](docs/how-it-works.md#limits).

## FAQ

- <a id="can-it-run-without-a-stored-secret"></a>[Can it run without a stored secret?](docs/faq.md#can-it-run-without-a-stored-secret)
- <a id="is-it-safe-to-re-run-a-release"></a>[Is it safe to re-run a release?](docs/faq.md#is-it-safe-to-re-run-a-release)
- <a id="why-does-it-not-reuse-my-earlier-upload"></a>[Why does it not reuse my earlier upload?](docs/faq.md#why-does-it-not-reuse-my-earlier-upload)
- <a id="can-it-create-my-add-on"></a>[Can it create my add-on?](docs/faq.md#can-it-create-my-add-on)
- <a id="why-did-amo-revoke-my-key"></a>[Why did AMO revoke my key?](docs/faq.md#why-did-amo-revoke-my-key)
- <a id="does-it-work-with-the-chrome-actions-zip"></a>[Does it work with the Chrome action's ZIP?](docs/faq.md#does-it-work-with-the-chrome-actions-zip)
- <a id="is-it-made-by-mozilla"></a>[Is it made by Mozilla?](docs/faq.md#is-it-made-by-mozilla)

## Development

Node.js 24 or later:

```bash
npm ci
npm run typecheck
npm test
```

The tests run the action against a local, stateful mock of AMO. `AMO_API_BASE` points the action at that mock, and the action refuses it unless it is a loopback `http` address. `node test/self-test.ts` starts the same mock for the CI jobs that run the action from `action.yml`.

## License

[MIT](LICENSE)
