# Unlisted versions and the signed file

Submit a version for signing, wait for it, verify the signed XPI and attach it to a release.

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
      - id: amo
        uses: hamzahamidi/publish-to-firefox-add-ons@v1
        with:
          api-key: ${{ secrets.AMO_API_KEY }}
          api-secret: ${{ secrets.AMO_API_SECRET }}
          addon-id: my-extension@example.com
          zip: extension.zip
          channel: unlisted
          signed-xpi: signed/my-extension.xpi
      - uses: actions/upload-artifact@v7
        with:
          name: signed-xpi
          path: ${{ steps.amo.outputs.signed-xpi }}

  release:
    needs: firefox
    runs-on: ubuntu-latest
    permissions:
      contents: write
    steps:
      - uses: actions/download-artifact@v8
        with:
          name: signed-xpi
      - env:
          GH_TOKEN: ${{ github.token }}
          TAG: ${{ github.ref_name }}
        run: gh release create "$TAG" my-extension.xpi --repo "$GITHUB_REPOSITORY" --verify-tag
```

Setting `signed-xpi` makes the action wait until AMO signs the version, up to `wait-timeout` minutes (15 when omitted). It then downloads the file, checks its SHA-256 and size against AMO's values, checks that it holds Mozilla's signature files and a `manifest.json` with your Gecko ID and version, and only then moves it into place, so the path never holds a partial or unchecked file. The `release` job can write to the repository but holds no AMO secret, so no job holds both. Use `gh release upload` instead when the release already exists.

When signing takes longer than `wait-timeout`, the run fails with `state` set to `unreviewed`. The version stays submitted: re-run the job later and the action finds it, waits again and downloads it.
