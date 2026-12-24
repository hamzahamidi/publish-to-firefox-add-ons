# Compatibility

Set the applications and versions of a release when manifest.json cannot say it.

Without `compatibility`, AMO sets the version's applications and versions from `manifest.json`: `strict_min_version` and `strict_max_version` under `browser_specific_settings.gecko`, and Firefox for Android when `browser_specific_settings.gecko_android` is present. That covers most add-ons, and nothing more is needed.

Pass `compatibility` to set what the manifest cannot, such as a maximum version for one release only, or to add or drop an application:

```yaml
          compatibility: '{"firefox":{"min":"128.0","max":"140.*"},"android":{}}'
```

The value is AMO's `compatibility` field, sent as it is. An array names the applications and lets AMO pick the versions; an object gives `min`, `max` or both for each application. The versions must be ones AMO knows, such as `128.0`, `140.*` or `*`.

The input describes the whole set. An application left out is removed from the version, and the action sets the value on every run, including on a version that exists already, so a later change in the Developer Hub is replaced by the next run with this input. Without a source ZIP the value goes in the create request; with one it follows in the PATCH that sets the release notes, because AMO takes no nested field in a multipart request.

When `manifest.json` has `gecko_android`, AMO takes the Firefox for Android versions from it and refuses others. The action stops before any request when `compatibility` gives `android` a `min` or `max` in that case; list `android` without bounds, or set them in the manifest.
