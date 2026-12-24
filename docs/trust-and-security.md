# Trust and security of the Firefox action

Every request the action makes, the tokens it signs, what it never does and how it is checked.

## Every request the action makes

All requests go to `https://addons.mozilla.org`. `{addon-id}` is percent-encoded, `{id}` is the numeric add-on id AMO returned after its `guid` was checked against `addon-id`, `{account}` is the number in `api-key`, and `{version}` is the manifest version, percent-encoded.

| # | When | Request | Token lifetime |
| --- | --- | --- | --- |
| 1 | Always | `GET /api/v5/site/?disable_caching=1` | none, no credential |
| 2 | Always | `GET /api/v5/addons/addon/{addon-id}/` | 90 s |
| 3 | Always | `GET /api/v5/addons/addon/{id}/authors/{account}/` | 90 s |
| 4 | Always | `GET /api/v5/addons/addon/{id}/versions/v{version}/` | 90 s |
| 5 | New version | `GET /api/v5/addons/upload/?page_size=50&page={n}`, at most 20 pages | 90 s |
| | | A dry run stops here | |
| 6 | New version | `POST /api/v5/addons/upload/`, multipart with `channel` and the package as `upload` | 300 s |
| 7 | After 6 | `GET /api/v5/addons/upload/{uuid}/` every 5 seconds, up to 10 minutes | 90 s |
| 8 | Valid upload | `POST /api/v5/addons/addon/{id}/versions/`: JSON with `upload`, the notes and `compatibility`, or with `source` given, multipart with `upload`, `source` and `approval_notes` | 90 s, or 300 s with `source` |
| 9 | Notes the version lacks, or a different compatibility | `PATCH /api/v5/addons/addon/{id}/versions/{version id}/` with JSON `release_notes`, `approval_notes` and `compatibility`, only the ones to change | 90 s |
| 10 | Existing `unreviewed` version without source, `source` given | `PATCH .../versions/{version id}/`, multipart with `source`, and `approval_notes` when missing | 300 s |
| 11 | Upload answer lost | The upload list again, then at most one more upload | 90 s for the list, 300 s for the repeated upload (as row 6) |
| 12 | Create answer lost | `GET /api/v5/addons/upload/{uuid}/` and request 4 again, then at most one more create | 90 s for the reads; the repeated create as row 8 |
| 13 | PATCH answer lost | `GET /api/v5/addons/addon/{id}/versions/{version id}/`, then at most one more PATCH, only when the field is still missing | 90 s, or 300 s for the source PATCH |
| 14 | `wait` or `signed-xpi`, version `unreviewed` | `GET .../versions/{version id}/` every 15 seconds, up to `wait-timeout` | 90 s |
| 15 | `signed-xpi`, version `public` | `GET` the file URL AMO reports, only when it is on `https://addons.mozilla.org` | 300 s |

The action never calls `PUT /api/v5/addons/addon/{guid}/`, `POST /api/v5/addons/addon/`, any `DELETE`, the rollback endpoint or the frozen v4 signing API.

The host is fixed in the code. There is no input to change it, redirects are refused rather than followed, and the test setting described under [Development](../CONTRIBUTING.md#development) accepts only loopback addresses. `addon-id` is checked against the Gecko ID formats before it enters a URL, and the upload `uuid` and version id AMO returns are validated before use. Reads retry twice, 5 seconds apart, after a network error, HTTP 500, 502, 503 or 504, or an answer that is not JSON. Writes are never retried blindly: after an unclear answer the action reads AMO's state first. Each request has a timeout: 60 seconds for a read, 120 seconds for a JSON write, 10 minutes for a request that carries a file and for the download.

## Tokens

Each authenticated request carries a new HS256 JWT signed with `api-secret`: `iss` is `api-key`, `iat` is 30 seconds in the past so a runner clock up to 35 seconds ahead still passes, `exp` is 90 seconds later (300 seconds, AMO's maximum, for requests that carry a file and for the download), and `jti` is a random UUID. Every token is masked before its request is sent. When the `Date` header of the site status shows the runner clock more than 10 seconds off AMO's, the action adjusts the token times and says so in the log.

## What it does not do

- It does not print credentials. `api-key` and `api-secret` are masked before the first log line, and every token before the request that uses it. The secret itself never leaves the process.
- It does not return credentials. The outputs are `result`, `state`, `version`, `version-id`, `edit-url` and `signed-xpi`, and `edit-url` is set only when it points to addons.mozilla.org.
- It does not read or log the author name and email that AMO returns with the role.
- It writes no file other than `signed-xpi`, through a temporary file in the same folder, and its step outputs. It starts no process and sends no telemetry.
- It has no runtime dependencies. TypeScript and `@types/node` are development dependencies that type-check the code in CI; the runner never installs them.

## The code

| File | Lines | Role |
| --- | --- | --- |
| [`src/main.ts`](../src/main.ts) | ~170 | Reads, masks and validates inputs, reads the files, runs the local checks and the scan, sets outputs |
| [`src/amo.ts`](../src/amo.ts) | ~690 | The request sequence and its decisions: preflight, upload, create and its resolution, completion, wait |
| [`src/client.ts`](../src/client.ts) | ~280 | One request function: a token per request, headers, timeouts, redirect refusal, `Retry-After`, error text and hints |
| [`src/decode.ts`](../src/decode.ts) | ~230 | Checks every field the action reads from AMO and stops on values it does not know |
| [`src/zip.ts`](../src/zip.ts) | ~150 | Reads the ZIP with checksum verification and AMO's archive limits |
| [`src/manifest.ts`](../src/manifest.ts) | ~100 | Reads `manifest.json` as AMO does, and the Gecko ID and version rules |
| [`src/download.ts`](../src/download.ts) | ~70 | Downloads and verifies the signed file, then moves it into place |
| [`src/runner.ts`](../src/runner.ts) | ~50 | GitHub Actions inputs, outputs, masking and annotations |
| [`src/scan.ts`](../src/scan.ts) | ~35 | Searches the raw archive, every entry and its decoded text for the key and the secret |
| [`src/jwt.ts`](../src/jwt.ts) | ~30 | Signs the HS256 token and computes the clock offset |
| [`src/errors.ts`](../src/errors.ts) | ~20 | The error type for failures shown as an error annotation, and network error wording |

## How it is checked

- Every pull request type-checks the code and runs the tests on Linux, Windows and macOS with coverage floors of 95% of lines and 85% of branches and functions. The tests start the action's entry point against a stateful mock of AMO that verifies each token the way AMO does, and three separate jobs run the action from `action.yml` against that mock: a listed release with source and notes, an unlisted release that downloads the signed file, and a re-run after a lost create answer. See [ci.yml](../.github/workflows/ci.yml). No test contacts addons.mozilla.org.
- [OpenSSF Scorecard](../.github/workflows/scorecard.yml) checks the repository's security practices on every push to `main` and weekly, and publishes the result.
- [CodeQL](../.github/workflows/codeql.yml) scans the TypeScript and the workflows on every pull request, every push to `main` and weekly. Dependabot keeps the workflow actions and development dependencies current.
- Releases are immutable: once `v1.0.0` is published, its tag and contents cannot change. `v1` points at the newest `1.x` release. [The workflow that moves it](../.github/workflows/major-tag.yml) always points `v1` at the highest `1.x.y` release, refuses one that is not immutable, and runs one release at a time. If your organization requires full commit SHAs, pin the commit of a release.

## Your side

The key can do whatever its account can do on every add-on the account authors. Use a dedicated account with the developer role, keep the key in an environment only the Firefox job uses, and keep the secret out of your build output.

Report a vulnerability as described in [SECURITY.md](../SECURITY.md).
