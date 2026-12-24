# Firefox Add-ons action documentation

Guides for [publish-to-firefox-add-ons](../README.md), a GitHub Action that publishes new versions of an existing add-on to addons.mozilla.org.

- [Publish to Firefox Add-ons](publish.md): what the add-on needs first, the full listed workflow, a dry run and following a version through review.
- [The AMO credential](credential.md): what an AMO key can reach, how to contain it in a publishing account and an environment, and how to rotate it.
- [Unlisted versions and the signed file](unlisted.md): submit a version for signing, wait for it, verify the signed XPI and attach it to a release.
- [Source code and notes](source-and-notes.md): send reviewers a source ZIP, release notes and approval notes in the same run.
- [Compatibility](compatibility.md): set the applications and versions of a release when manifest.json cannot say it.
- [Firefox next to Chrome](with-chrome.md): one workflow that publishes to both stores from separate jobs, and how the inputs of the two actions map.
- [How the Firefox action works](how-it-works.md): what each run checks and sends, what a re-run does, AMO rate limits and other limits.
- [Trust and security of the Firefox action](trust-and-security.md): every request the action makes, the tokens it signs, what it never does and how it is checked.
- [How the Firefox action compares](comparison.md): what seven tools for publishing to AMO run and how they submit.
- [Firefox Add-ons publishing FAQ](faq.md): short answers about stored secrets, re-runs, earlier uploads and revoked keys.

Inputs and outputs are listed in the [README](../README.md#inputs). The same pages are on the [documentation site](https://hamidihamza.com/extension-publishing/firefox/).
