# The AMO credential

What an AMO key can reach, how to contain it in a publishing account and an environment, and how to rotate it.

AMO offers one kind of API credential: an API key (the JWT issuer, such as `user:12345:678`) and an API secret, from the [API Credentials page](https://addons.mozilla.org/en-US/developers/addon/api/key/) of the Developer Hub. Plainly:

- **It belongs to a Mozilla account, not to an add-on.** It works on every add-on that account authors, with everything the account's author role allows. It cannot be scoped to one add-on.
- **It never expires.** AMO has no OIDC federation, no trusted publishing and no short-lived or scoped key, so this action needs the key and the secret stored as GitHub secrets. The Chrome action can avoid a stored secret through Workload Identity Federation; Firefox has no such route.
- **Rotation has no overlap window.** An account has one active key. Generating a new one revokes the old one in the same step, so publishing fails until both secrets hold the new pair. AMO allows at most 4 key changes per account per day.
- **AMO revokes a key it finds in an upload.** Every uploaded package is scanned for the API secrets of the add-on's authors. This action scans the package and the source ZIP first and refuses to upload either when it contains the key or the secret. It searches the raw archive, the bytes of every entry, and every entry decoded as UTF-8 with invalid bytes dropped, which is how AMO reads an entry before its own search.

Recommended setup:

1. Create a Mozilla account used only for publishing. The API Credentials page requires two-factor authentication on it, and it must accept the Firefox Add-on Distribution Agreement. This guide has not confirmed that AMO's policies allow a separate account for this purpose; check them for your case.
2. From an owner's account, add it under Manage Authors on each add-on it publishes, with the **developer** role, then accept the invitation from the new account. The developer role can create and edit versions but cannot delete the add-on or change its authors. The account also gets its own [rate limit](how-it-works.md#rate-limits) buckets.
3. Signed in as that account, generate a key on the API Credentials page. The secret is shown once.
4. In the repository settings, create an environment named `firefox-add-ons` with a required reviewer and a deployment rule that allows only your release tags, such as `v*`. Store the two values as environment secrets, never together in one JSON secret, because GitHub cannot reliably mask values taken out of a structured secret. Each command prompts for the value:

   ```bash
   gh secret set AMO_API_KEY --env firefox-add-ons --repo OWNER/REPO
   gh secret set AMO_API_SECRET --env firefox-add-ons --repo OWNER/REPO
   ```

   Use environment secrets rather than repository secrets: anyone with write access can read repository secrets from a workflow on any branch, while environment secrets reach only jobs in that environment, after its protection rules pass. Only the Firefox job uses the environment; the build job never sees the secrets. Environments on private repositories depend on your GitHub plan.

To rotate, generate a new pair on the API Credentials page, then update both secrets straight away, between releases.
