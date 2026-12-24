# How the Firefox action works

What each run checks and sends, what a re-run does, AMO rate limits and other limits.

## What it does

1. Masks `api-key` and `api-secret` before the first log line, checks every input, and reads `manifest.json` from the ZIP the way AMO reads it: comments and a byte order mark are removed, and `browser_specific_settings` wins over `applications`. It stops when the Gecko ID differs from `addon-id`, when the ZIP or the source ZIP breaks one of AMO's archive rules, or when either contains the API key or secret. Nothing has been sent at this point.
2. Reads AMO's site status. It stops when AMO is read-only for maintenance, and shows AMO's notices as warnings.
3. Reads the add-on and this account's author role. It stops when the add-on does not exist, when Mozilla disabled it, when a listed version cannot be submitted (a rejected listing, or an add-on disabled by its developer), or when the account is not an author.
4. Looks the version number up:

   | AMO has | What the action does |
   | --- | --- |
   | No version with this number | Continues. `result` becomes `submitted` once the version is created |
   | This number in this channel, `unreviewed` or `public` | Uploads nothing and completes missing fields (step 8). `result` is `skipped` |
   | This number in the other channel | Fails: a number is unique across channels |
   | This number, rejected, disabled, or disabled by a developer | Fails: release a new version |

5. For a new version, reads the upload list and reports unsubmitted uploads of this version that earlier runs left behind. They are never reused (see [Limits](#limits)). A dry run stops here and reports what it would send.
6. Uploads the package to the channel, checks validation every 5 seconds for up to 10 minutes, shows up to 20 validation warnings as warning annotations, and stops on validation errors. When the upload's answer is lost, it adopts the upload only when AMO's list proves it is this run's, and otherwise uploads once more.
7. Creates the version, with the source ZIP and approval notes in the same request when `source` is given. When the answer is lost, it reads the upload and the version before deciding, and sends the create again only when AMO shows it never happened.
8. Completes the version:

   | Input | On AMO | What the action does |
   | --- | --- | --- |
   | `release-notes` | Empty | Sets them |
   | `release-notes` | Different text | Warns and leaves AMO's text |
   | `approval-notes` | Empty, version `unreviewed` | Sets them |
   | `approval-notes` | Version already `public` | Nothing: review is over |
   | `source` | None, version `unreviewed` | Adds it |
   | `source` | None, version `public` | Warns: AMO refuses source after a human review, and adding it notifies Mozilla's reviewers and the other authors |
   | `source` | Present | Leaves it |
   | `compatibility` | Same applications and the bounds given | Nothing |
   | `compatibility` | Anything else | Sets it, in either state |

9. With `wait: true` or `signed-xpi`, checks the version every 15 seconds until AMO signs or rejects it, up to `wait-timeout` minutes. With `signed-xpi`, downloads and verifies the signed file. A listed version without `wait` ends here with a link to its Developer Hub page.

AMO errors are reported with the HTTP status, AMO's message and a hint for the common causes, such as a revoked key, a secret from another key, a runner clock that is off, an unaccepted developer agreement, a missing author role, throttling, a regional restriction or a network blocked at AMO's edge.

### What a re-run does

| Where the earlier run stopped | What the next run with the same inputs does |
| --- | --- |
| Before the upload | Starts over |
| After the upload, before the create | Uploads again. AMO deletes the unused upload after 15 days |
| Create sent, answer lost | Finds the version, reports `skipped` and completes missing notes |
| After the create, before the notes | Reports `skipped` and sets the notes |
| While waiting for signing | Reports `skipped`, and waits again when asked |
| During the download | Reports `skipped` and downloads again. No partial file was left |
| Rebuilt package with the same version number | Reports `skipped`. AMO keeps no hash of uploaded bytes, so the action cannot tell builds apart: increase the version to publish different code |
| Same version number, other channel | Fails: a number is unique across channels |
| Version rejected | Fails: release a new version |

## Rate limits

AMO throttles writes per account: uploads at 6 per minute, 20 per hour and 48 per day, and submissions (version creates and edits) at 3 per minute, 10 per hour and 24 per day. Each also has a per IP limit of 6 per minute and 50 per hour. Every add-on and job that uses the account shares these buckets. Reads are not throttled, so checking validation and signing costs nothing.

| Run | Uploads | Submissions |
| --- | --- | --- |
| New version, no `source` | 1 | 1 |
| New version with `source` | 1 | 1, or 2 with release notes, which need their own request. Approval notes take a second one when AMO does not keep them from the request that carries the source |
| Re-run, nothing missing | 0 | 0 |
| Re-run, notes missing | 0 | 1 |
| Re-run, unreviewed version missing source and release notes | 0 | 2 |
| Upload answer lost, not adopted | 2 | as above |
| Dry run | 0 | 0 |

On HTTP 429, the action waits for `Retry-After` when it is 120 seconds or less, at most twice per run. A longer wait means an hourly or daily bucket is empty, and the run stops with the limits above.

## Limits

What this action does not do:

- It does not create add-ons or edit the listing: name, summary, categories, or the license of a first listed version. Use the Developer Hub.
- It does not use the `enterprise` channel, and does not delete, disable or roll back versions.
- It accepts the source code as a `.zip` only, although AMO also accepts `.tar.gz`, `.tgz` and `.tar.bz2`. It never builds the source ZIP.
- It sends release notes in English (`en-US`) only.
- It downloads the signed file of unlisted versions only. addons.mozilla.org distributes listed ones.
- It never reuses an upload from an earlier run. AMO's upload list has no hash, no add-on and no order, and AMO repacks every upload, so the action cannot prove that an old upload holds this build, and a wrong guess would burn the version number. A run interrupted between upload and create costs one extra upload.
- It does not add source code to a version Mozilla has approved.
- It refuses a manifest without a Gecko ID, ZIP64 archives, an archive whose end record disagrees with its central directory, encrypted entries and compression methods other than stored and deflated. It does not open archives nested inside the package when scanning for the credentials, as AMO's own scan does not.

What AMO imposes on any publishing tool:

- One kind of credential: an account-wide key and secret that never expire. See [The credential](credential.md).
- A version number can be used once per add-on, across channels and after deletion, and a listed version must be greater than the latest signed listed one.
- Packages and source archives up to 200,000,000 bytes, less than 250 MiB once uncompressed and at most 100 MiB per entry, with stored or deflated entries only.
- Each request carries a token that lives at most 5 minutes, so a 200 MB package needs about 6 Mbit/s of upload bandwidth to finish in time.
- Mozilla reviews listed versions, and signing can take 24 hours or longer. Any version, unlisted ones included, can be reviewed later and disabled.
- The rate limits above, shared by everything that uses the account.
- AMO documents the v5 API as not frozen. The action checks the type of every field it reads and stops on a value it does not know rather than guessing.
- AMO blocks some networks at its edge with an empty HTTP 406, which matters for self-hosted runners.
