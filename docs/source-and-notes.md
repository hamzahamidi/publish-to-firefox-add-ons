# Source code and notes

Send reviewers a source ZIP, release notes and approval notes in the same run.

```yaml
      - uses: hamzahamidi/publish-to-firefox-add-ons@v1
        with:
          api-key: ${{ secrets.AMO_API_KEY }}
          api-secret: ${{ secrets.AMO_API_SECRET }}
          addon-id: my-extension@example.com
          zip: extension.zip
          channel: listed
          source: source.zip
          release-notes: ${{ github.event.release.body }}
          approval-notes: |
            Build with Node 24 and npm 11: npm ci && npm run build.
            The package is the content of dist/.
```

`source.zip` comes from your build job, for example `git archive --format=zip -o source.zip HEAD`; the action never builds or infers it. Mozilla asks for source code when the package holds minified, bundled or templated code, and its reviewers rebuild on Ubuntu 24.04.4 ARM64 with Node 24.14.0 and npm 11.9.0 unless the approval notes say otherwise.

The source ZIP and the approval notes go in the same request that creates the version. AMO does not accept release notes in that request, so they follow in a second one. On a re-run, the action sends only what the version still lacks and never replaces a value that is there, so an edit made in the Developer Hub stays.

`github.event.release.body` is set only when the workflow runs `on: release: types: [published]`. With the tag push of the other examples it is empty and no release notes are sent, so pass the notes another way, such as a file written by the build job.

Passing `github.event.release.body` through `with:` is safe. Do not place it inside a `run:` script, where it would run as shell code.
