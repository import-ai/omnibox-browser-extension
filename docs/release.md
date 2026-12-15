# Build and Release

This document explains how extension versions, CI artifacts, and browser distribution packages are built from this repository.

## Versioning rules

- **Source of truth**: `chrome-extension/manifest.ts` reads `version` from `chrome-extension/package.json`.
- Root `package.json` (`0.1.0`) and `packages/*/package.json` / `pages/*/package.json` (`0.4.3`) are **not** used in `manifest.json`. Standard releases bump **only** `chrome-extension/package.json`.
- **Safari build number**: `scripts/package-safari.sh` reads `MARKETING_VERSION` from `dist/manifest.json` and computes `CURRENT_PROJECT_VERSION` automatically from `git rev-list --count HEAD`. Build Safari packages from the exact release commit on `main`.

## CI/CD workflows

- **`.github/workflows/ci.yml` (`Build Extension`)**: Runs on every push and PR targeting `main`. Builds Chrome (`pnpm build`) and Firefox (`pnpm build:firefox`) bundles and uploads unpacked artifacts (`omnibox-chrome-<sha>` and `omnibox-firefox-<sha>`) for testing.
- **`.github/workflows/release.yml` (`Build and Release Extension`)**: Runs on tag pushes matching `v*.*.*`. Runs `pnpm zip` and `pnpm zip:firefox`, renames the archives to `omnibox-chrome-vX.Y.Z.zip` and `omnibox-firefox-vX.Y.Z.xpi`, and attaches them to the GitHub Release via `softprops/action-gh-release`.
  - **Note**: CI builds `.zip` and `.xpi` archives only; `.crx` and macOS Safari builds are not produced by GitHub Actions.

## Packaging by target browser

### Chrome and Edge (MV3)

```bash
pnpm zip
```

Outputs a ZIP archive under `dist-zip/` built from `dist/` (source maps excluded by `packages/zipper`). The same MV3 ZIP package is compatible with both Chrome and Microsoft Edge.

### Firefox (MV3)

```bash
pnpm zip:firefox
```

Outputs an XPI archive under `dist-zip/` with Firefox-specific manifest transformations applied (`background.scripts`, `options_ui`, `content_security_policy`, and `browser_specific_settings.gecko.id`).

Because the output is transpiled and bundled with Vite/Rollup, Firefox AMO review requires a matching clean source archive excluding build outputs and dependencies:

```bash
git archive --format=zip --output="omnibox-browser-extension-vX.Y.Z-src.zip" "vX.Y.Z"
```

### Safari (macOS MV2)

Requires macOS with Xcode and `xcrun safari-web-extension-packager`:

```bash
pnpm build:safari
```

This builds Manifest V2 output into `dist/` and runs `scripts/package-safari.sh`, which:

- Generates an Xcode macOS Safari Web Extension project under `~/desktop/safari/`
- Replaces `AppIcon` sizes from `scripts/safari-icon.png`
- Configures `MARKETING_VERSION`, `CURRENT_PROJECT_VERSION`, bundle identifier, signing team, deployment target, and app category in `project.pbxproj`
- Strips `SFSafariWebExtensionConverterVersion` from `Info.plist` files
- Opens the generated `.xcodeproj` in Xcode for archiving and distribution

## Release checklist (repository level)

1. Bump `"version"` in `chrome-extension/package.json` to `X.Y.Z`.
2. Commit with `chore(vX.Y.Z): Release vX.Y.Z`, open a PR to `main`, wait for `Build Extension` CI to pass, and merge.
3. Tag and publish GitHub Release `vX.Y.Z` from `main`, then verify `Build and Release Extension` attaches `omnibox-chrome-vX.Y.Z.zip` and `omnibox-firefox-vX.Y.Z.xpi`.
4. Build and distribute platform-specific packages (Chrome/Edge, Firefox, Safari) as needed.
