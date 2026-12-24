# Firefox Add-ons publishing FAQ

Short answers about stored secrets, re-runs, earlier uploads and revoked keys.

## Can it run without a stored secret?

No. AMO's API accepts only a JWT signed with an account's API secret, and AMO has no OIDC federation, trusted publishing or short-lived key. The Chrome action avoids a stored secret through Workload Identity Federation; there is no equivalent for Firefox. [The credential](credential.md) describes how to limit what the key can reach.

## Is it safe to re-run a release?

Yes. The action looks the version number up first. A version that already exists in the channel is skipped and completed, a version number AMO would refuse stops the run, and a lost answer is resolved by reading AMO's state. See [What a re-run does](how-it-works.md#what-a-re-run-does).

## Why does it not reuse my earlier upload?

AMO keeps no hash of an upload and records neither the add-on nor the time, so nothing proves an old upload holds the current build. Submitting the wrong one would use up the version number for good. The action reports earlier uploads of the same version and uploads again; AMO deletes unused uploads after 15 days.

## Can it create my add-on?

No. Create it in the Developer Hub with its first version, name, summary, categories and license. The action refuses to guess: it only adds versions to an add-on it has read.

## Why did AMO revoke my key?

AMO scans every upload for its authors' API secrets and revokes a key it finds, including uploads made by other tools or by hand. This action refuses to upload a package or source ZIP that contains the key or secret, and when AMO's validation reports a secret, it says so. Generate a new key, update both secrets, and find how the secret reached the build output.

## Does it work with the Chrome action's ZIP?

Yes, when its `manifest.json` has `browser_specific_settings.gecko.id` equal to `addon-id` and the ZIP meets AMO's limits.

## Is it made by Mozilla?

No. It is an independent open source project and calls AMO's public API.
