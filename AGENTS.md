# AGENTS.md

Guidance for developers and coding agents working on `omnibox-browser-extension`, the browser extension for OmniBox supporting Chrome, Edge, Firefox, and Safari.

## Required reading

Read the relevant guide before working in these areas:

| Topic | Guide |
|-------|-------|
| Monorepo structure, Shadow DOM UI, message passing, restricted pages, storage, and i18n | [Architecture](docs/architecture.md) |
| Backend API endpoints, cookie auth, login-tab close contract, analytics, and `apiBaseUrl` | [API and Integration](docs/api-and-integration.md) |
| Local setup, dev/build/lint commands, Playwright browser testing, and Safari unsigned debugging | [Development](docs/development.md) |
| Versioning rules, CI/CD workflows, and browser packaging (ZIP/XPI/Safari) | [Build and Release](docs/release.md) |

## Quick commands

Requires **Node >= 22.12.0** (see `.nvmrc`) and **pnpm 10** (`pnpm@10.12.1`).

```bash
pnpm install
pnpm dev                # Chrome/Edge MV3 dev build with HMR
pnpm dev:firefox        # Firefox MV3 dev build
pnpm dev:safari         # Safari MV2 dev build
pnpm build              # Chrome/Edge production build -> dist/
pnpm build:firefox      # Firefox production build -> dist/
pnpm build:safari       # Safari MV2 build + Xcode project generation (macOS only)
pnpm zip                # Chrome/Edge production ZIP -> dist-zip/
pnpm zip:firefox        # Firefox production XPI -> dist-zip/
pnpm lint               # ESLint (cached, with --fix)
pnpm prettier           # Prettier formatting
pnpm type-check         # TypeScript type checking across workspaces
pnpm test:browser       # Launch Chromium with dist/ loaded via Playwright
```

## Critical conventions and gotchas

- **Version source of truth**: `chrome-extension/manifest.ts` reads `version` from `chrome-extension/package.json` (not the root `package.json`). For normal releases, bump only `chrome-extension/package.json`. Avoid running `pnpm update-version` unless intentionally changing every workspace package version.
- **No `pages/popup/` module**: The toolbar popup UI is rendered inside the active web page's Shadow DOM by `pages/content/src/widgets/popup/`. Browser-internal and extension-store pages where content scripts cannot be injected fall back to the static Browser Action popup in `chrome-extension/public/restricted-popup.html` and `chrome-extension/public/restricted-popup.js`.
- **Three separate i18n locations**: Keep user-facing strings synchronized across:
  1. `packages/i18n/locales/{en,zh_CN}/messages.json` (manifest name/description and browser i18n)
  2. `pages/content/src/i18n/locales/{en,zh}.json` and `pages/options/src/i18n/locales/{en,zh}.json` (`i18next`)
  3. The inline `messages` object in `chrome-extension/public/restricted-popup.js`
- **Cookie-based authentication**: The extension does not store auth tokens. All API calls use `credentials: 'include'` against `apiBaseUrl` (default `https://www.omnibox.pro`) and rely on the browser's session cookies.
- **Cross-repo login tab contract**: `pages/content/src/utils/close.ts` watches `document.body` on the `apiBaseUrl` host for the `please_close_me` class added by `omnibox-web` after `/user/login?from=extension_login` succeeds, then closes the tab. Do not remove or rename this marker without coordinating with `omnibox-web`.
- **Public repository hygiene**: This repository is public. Never commit credentials, signing keys, store account details, or internal-only links.
- **Outdated boilerplate docs**: `README.md` is still the upstream boilerplate template and `DEVELOPER.md` contains legacy references (such as `pages/popup/`). Treat `AGENTS.md` and `docs/` as the authoritative documentation.

## Git commit guidelines

- Format: `type(scope): Description` (English, sentence-case description starting with a present-tense verb, no trailing period).
- Allowed types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `chore`, `revert`, `build`.
- Scope is required (for example: `fix(popup): Redirect to login page when clicking Open Space`).
- Do not include AI attribution lines or `Co-Authored-By` trailers.
- Do not push commits or open pull requests unless explicitly requested.
