# Development Guide

## Prerequisites

- **Node.js**: `>= 22.12.0` (see `.nvmrc`)
- **Package manager**: `pnpm@10.12.1` (do not use `npm` or `yarn`)
- **Safari development/packaging**: macOS with Xcode and `xcrun safari-web-extension-packager`

## Initial setup

```bash
pnpm install
```

`postinstall` runs `pnpm build:eslint && pnpm copy_env`, which compiles the root ESLint config and copies `.example.env` to `.env` if missing.

## Commands

| Command | Description |
|---------|-------------|
| `pnpm dev` | Chrome/Edge MV3 dev build with custom HMR watching (`dist/`) |
| `pnpm dev:firefox` | Firefox MV3 dev build (`dist/`) |
| `pnpm dev:safari` | Safari MV2 dev build (`dist/`) |
| `pnpm build` | Chrome/Edge production build (`dist/`) |
| `pnpm build:firefox` | Firefox production build (`dist/`) |
| `pnpm build:safari` | Safari MV2 production build + runs `scripts/package-safari.sh` |
| `pnpm zip` | Chrome/Edge production build + ZIP archive (`dist-zip/`) |
| `pnpm zip:firefox` | Firefox production build + XPI archive (`dist-zip/`) |
| `pnpm test:browser` | Launches Playwright Chromium with `dist/` loaded (`--url`, `--headless`, `--no-devtools`) |
| `pnpm lint` | Runs ESLint across all packages (cached, with `--fix`) |
| `pnpm lint:fix` | Runs ESLint with `--fix` |
| `pnpm prettier` | Formats all packages (120 char width, single quotes, trailing commas, semicolons) |
| `pnpm type-check` | Runs `tsc --noEmit` across all workspaces |
| `pnpm clean:bundle` | Removes `dist/` outputs |
| `pnpm clean` | Full cleanup (`dist/`, `.turbo/`, `node_modules/`) |
| `pnpm clean:install` | Clean reinstall with `--frozen-lockfile` |

### Adding dependencies

```bash
pnpm i <package> -w            # Root workspace
pnpm i <package> -F <module>   # Specific package/page (e.g. -F content-script, -F options-page, -F chrome-extension)
```

## Environment variables

Environment variables are managed by `packages/env` and `bash-scripts/set_global_env.sh`:

- `CEB_*` — Static variables in `.env` (template in `.example.env`: `CEB_EXAMPLE`, `CEB_DEV_LOCALE`, `CEB_CI`).
- `CLI_CEB_*` — Runtime CLI flags passed via `pnpm set-global-env`:
  - `CLI_CEB_DEV=true` — Enables dev mode and HMR injection (`refresh.js`).
  - `CLI_CEB_FIREFOX=true` — Activates Firefox manifest conversion and `.xpi` packaging.
  - `CLI_CEB_SAFARI=true` — Switches `chrome-extension/manifest.ts` to Manifest V2.

Consume `IS_DEV`, `IS_FIREFOX`, and `IS_SAFARI` from `@extension/env`.

## Loading and testing in browsers

### Chrome / Edge

1. Run `pnpm dev` (or `pnpm build`).
2. Open `chrome://extensions` (or `edge://extensions`), enable **Developer mode**, click **Load unpacked**, and select `dist/`.
3. Alternatively, run `pnpm test:browser --url https://example.com` to open a clean Playwright Chromium profile with `dist/` preloaded.

### Firefox

1. Run `pnpm dev:firefox` (or `pnpm build:firefox`).
2. Open `about:debugging#/runtime/this-firefox`.
3. Click **Load Temporary Add-on...** and select `dist/manifest.json`. (Temporary add-ons are unloaded when Firefox exits.)

### Safari (macOS local testing gotcha)

1. Run `pnpm build:safari`. This builds MV2 output into `dist/`, invokes `scripts/package-safari.sh` to create an Xcode project at `~/desktop/safari/小黑 OmniBox for Safari/`, applies signing and metadata settings, and opens Xcode.
2. **Important for local debugging**: Safari's **Allow Unsigned Extensions** option rejects signed debug builds. To test locally before publishing:
   - In Xcode, go to **Signing & Capabilities** for both the macOS App target and the Safari Web Extension target, and temporarily set **Team** to **None**.
   - Build and run the generated app.
   - In Safari, open **Develop → Allow Unsigned Extensions** (note: Safari resets this toggle every time Safari quits), then enable the extension in **Safari → Settings → Extensions** and grant website permissions (**Always Allow on Every Website**).
3. Before archiving for distribution, restore your Apple Development Team in **Signing & Capabilities**.

### Testing against a local OmniBox backend

1. Open the extension's **Options** page → **Advanced** (`pages/options/src/advance/index.tsx`).
2. Set the server address (`apiBaseUrl`) to your local OmniBox URL (for example, `http://localhost:8000` or your local gateway URL).
3. Log in to that local URL in the same browser profile so session cookies are present.

## Troubleshooting

- **HMR stops reloading**: Stop `pnpm dev`, kill any lingering `turbo` daemon process if needed, and restart `pnpm dev`.
- **Content script not responding on an already-open tab**: Clicking the extension icon automatically reloads the tab when Chrome returns `Receiving end does not exist`.
- **Pre-commit hook**: `.husky/pre-commit` runs `lint-staged` (Prettier on `*.{js,jsx,ts,tsx,json}`).

## Known maintenance notes

- `chrome-extension/public/restricted-popup.js` duplicates UI copy instead of reading from `i18next` or `packages/i18n`. Update it whenever restricted-popup or header-tooltip copy changes.
- `scripts/package-safari.sh` writes to `$HOME/desktop/safari` (relies on macOS case-insensitive filesystem) and sets project metadata (`PRODUCT_BUNDLE_IDENTIFIER`, `DEVELOPMENT_TEAM`, `MACOSX_DEPLOYMENT_TARGET`) via script variables at the top of the file.
- `README.md` is still the upstream boilerplate template, and `DEVELOPER.md` lists a removed `pages/popup/` directory.
