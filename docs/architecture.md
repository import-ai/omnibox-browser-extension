# Architecture

`omnibox-browser-extension` is a pnpm + Turborepo monorepo derived from `chrome-extension-boilerplate-react-vite`. It builds one codebase into three browser targets:

- **Chrome / Edge**: Manifest V3 (`service_worker` background, `action`)
- **Firefox**: Manifest V3 transformed at build time (`background.scripts` + `options_ui` + `browser_specific_settings.gecko.id`)
- **Safari (macOS)**: Manifest V2 (`background.scripts` with `persistent: false`, `browser_action`), wrapped into a macOS Xcode app extension project

## Repository layout

| Path | Responsibility |
|------|----------------|
| `chrome-extension/manifest.ts` | Generates MV3 (Chrome/Firefox) or MV2 (Safari) manifest from `chrome-extension/package.json` version |
| `chrome-extension/src/background/` | Background service worker / page: message hub, gzip HTML upload, API/storage proxying, restricted-page popup routing |
| `chrome-extension/public/` | Extension icons (`icon-34.png`, `icon-128.png`) and vanilla HTML/JS fallback popup (`restricted-popup.html`, `restricted-popup.js`) |
| `chrome-extension/utils/plugins/make-manifest-plugin.ts` | Vite plugin that emits `dist/manifest.json` and dev HMR `refresh.js` |
| `pages/content/` | Content script bundled as IIFE (`dist/content/index.iife.js`), mounted in a Shadow DOM root on web pages |
| `pages/options/` | Extension settings page (`dist/options/index.html`) |
| `packages/shared/` | Custom `fetch`-based `axios` client, default options helper, shared TypeScript types, analytics `track`, keyboard shortcut parsing, `useOption` hook |
| `packages/ui/` | Shared Radix/shadcn-style UI components and global Tailwind CSS tokens |
| `packages/i18n/` | Browser extension `_locales` build pipeline (`en`, `zh_CN`) |
| `packages/dev-utils/` | Manifest parser (including Firefox MV3 conversion) and logger |
| `packages/env/` | `CEB_*` and `CLI_CEB_*` build-time environment flags (`IS_DEV`, `IS_FIREFOX`, `IS_SAFARI`) |
| `packages/hmr/` | Custom Vite HMR server/plugin for extension dev mode |
| `packages/storage/` | Boilerplate storage primitives |
| `packages/zipper/` | Bundles `dist/` into `dist-zip/` (`.zip` for Chrome/Edge, `.xpi` for Firefox) |
| `packages/module-manager/` | Boilerplate CLI for enabling/disabling unused modules (archives removed modules like `side-panel`, `new-tab`, `devtools`, `content-ui`, `content-runtime`) |
| `scripts/package-safari.sh` | macOS script that converts `dist/` into an Xcode Safari Web Extension project |
| `scripts/open-with-extension.ts` | Playwright script for launching Chromium with `dist/` loaded |
| `bash-scripts/` | Helper scripts for `.env` initialization, global env export, and bulk version updates |

## Manifest generation and browser differences

1. `chrome-extension/manifest.ts` inspects `process.env['CLI_CEB_SAFARI'] === 'true'`:
   - **Safari (MV2)**: `permissions: ['storage', 'tabs', '<all_urls>']`, `background: { scripts: ['background.js'], persistent: false }`, `browser_action`, flat `web_accessible_resources`.
   - **Chrome / Firefox (MV3)**: `permissions: ['storage', 'tabs']`, `host_permissions: ['<all_urls>']`, `background: { service_worker: 'background.js', type: 'module' }`, `action`, `browser_specific_settings.gecko.id: 'save_to_omnibox@omnibox.pro'`.
2. `packages/dev-utils/lib/manifest-parser/impl.ts` post-processes the manifest when `CLI_CEB_FIREFOX=true` (and not Safari):
   - Converts `background.service_worker` into `background.scripts: ['background.js']` (`type: 'module'`).
   - Converts `options_page` into `options_ui: { page, open_in_tab: true }`.
   - Adds `content_security_policy.extension_pages`.
   - Strips unsupported `sidePanel` / `side_panel` keys.
3. In `chrome-extension/src/background/index.ts`, toolbar actions support both V3 (`chrome.action`) and V2 (`chrome.browserAction`) via `const actionAPI = chrome.action || (chrome as any).browserAction`. `chrome.action.onUserSettingsChanged` is guarded because it is V3-only.

## Content script architecture (`pages/content/`)

Entry point: `pages/content/src/index.tsx`.

- Registers a `__ping__` message listener **before** React renders to avoid race conditions with the background script.
- Creates a `<div>` appended to `document.body`, attaches an `open` Shadow DOM (`pages/content/src/utils/shadow.ts`), injects `chrome.runtime.getURL('content/index.css')`, and mounts `<App isOmniboxPro={location.hostname.includes('omnibox.pro')} />`.
- Sends `{ action: '__content_ready__' }` to the background script on load.
- Copies any `[data-sonner-toaster]` `<style>` tags injected into `document.head` into the Shadow DOM (`pages/content/src/Page.tsx`) so Sonner toasts render styled inside the shadow root.
- Applies `light` or `dark` class to the Shadow DOM container based on `theme` (`light`, `dark`, or `system`).

### Content widgets

When not on `omnibox.pro`, `pages/content/src/Page.tsx` mounts:

- **`widgets/popup/`**: Floating card toggled by clicking the extension icon or pressing the activation shortcut. Displays login prompt (`Auth.tsx`) when unauthenticated, or whole-page save (`Collect.tsx`), namespace/folder pickers (`save/Namespace.tsx`, `save/resource/`), and section-clip toggle (`Section.tsx`) when logged in.
- **`widgets/toolbar/`**: Floating text-selection toolbar (Copy / Save to OmniBox) with per-visit, per-site (`disabledSites`), and global (`selectionTextEnabled`) disable controls.
- **`widgets/section/`**: Interactive DOM block selector activated while holding the `saveSection` shortcut key (default `Alt`), rendered only when `sectionEnabled` is true. Supports click-select and drag-select across elements, then saves concatenated `outerHTML`.
- **`widgets/keyboard/`**: Global capture-phase `keydown` handler (ignoring `INPUT`, `TEXTAREA`, and `contentEditable`) for `activation` (toggle popup) and `save` (save whole page with a fake progress bar).
- **`widgets/feedback/`**: Transient 3-second status pill (`pending`, `done` with "View" button opening `/:namespaceId/:resourceId`, or `error`).
- **`widgets/restricted-popup/`**: In-page restricted notice shown on injectable restricted pages (`omnibox.pro` or configured `apiBaseUrl`). On `omnibox.pro` pages, `Page.tsx` mounts **only** `<RestrictedPopupContainer />`.

## Restricted pages dual-path design

`chrome-extension/src/background/utils.ts` classifies tabs into two restricted categories:

1. **Truly restricted pages** (`isTrulyRestricted`): browser-internal schemes (`chrome://`, `chrome-extension://`, `moz-extension://`, `about:`, `edge://`, `opera://`, `safari-extension://`, `devtools://`) and extension web stores (`chromewebstore.google.com`, `microsoftedge.microsoft.com`, `addons.mozilla.org`, `addons.opera.com`).
   - Browsers forbid content script injection here.
   - `updatePopupForTab` assigns `actionAPI.setPopup({ popup: 'restricted-popup.html?type=...', tabId })`, so clicking the toolbar icon opens the native popup in `chrome-extension/public/restricted-popup.html`.
2. **Injectable restricted pages**: `omnibox.pro` (including subdomains) and any origin matching the user's configured `apiBaseUrl`.
   - `actionAPI.setPopup` stays empty (`''`), so clicking the toolbar icon triggers `actionAPI.onClicked`, which sends `{ action: 'show-restricted-popup', restrictionType: 'omnibox-pro' }` to the content script.
3. **Normal web pages**: `actionAPI.onClicked` sends `{ action: 'toggle-popup' }`. If `chrome.runtime.lastError` reports `Receiving end does not exist` (for example, a tab opened before extension install/reload), the background script reloads the tab (`chrome.tabs.reload(tabId)`) to inject the content script.

## Message passing protocol

All runtime messages are handled in `chrome-extension/src/background/index.ts` (background) and `pages/content/src/provider/useStore.tsx` / `pages/content/src/index.tsx` (content):

| Action | Direction | Purpose |
|--------|-----------|---------|
| `__ping__` | Background → Content | Readiness probe (`{ ok: true }`) |
| `__content_ready__` | Content → Background | Adds `sender.tab.id` to `readyTabs` and refreshes tab popup state |
| `toggle-popup` | Background → Content | Toggles main floating popup in Shadow DOM |
| `show-restricted-popup` | Background → Content | Displays in-page restricted popup with `restrictionType` |
| `collect` | Content → Background | Gzip-compresses HTML (`CompressionStream('gzip')`) and POSTs to `/api/v1/wizard/collect/gzip` |
| `fetch` | Content / Restricted Popup / Options → Background | Proxies HTTP calls through `axios` in background context |
| `storage` / `set-storage` / `remove-storage` | Content → Background | Proxies `chrome.storage.sync` operations |
| `track` | Content → Background | Sends analytics event via `track(name, payload)` |
| `create-tab` | Content → Background | Opens a new browser tab (`chrome.tabs.create`) |
| `close-tab` | Content → Background | Closes `sender.tab.id` (used by login auto-close observer) |
| `open-options` | Content → Background | Opens `pages/options/index.html` (`chrome.runtime.openOptionsPage`) |

## Storage schema and options hooks

Settings are stored in `chrome.storage.sync` with defaults defined in `packages/shared/lib/utils/options.ts`:

| Key | Type | Default |
|-----|------|---------|
| `apiBaseUrl` | `string` | `'https://www.omnibox.pro'` |
| `namespaceId` | `string` | `''` |
| `resourceId` | `string` | `''` |
| `theme` | `'light' \| 'dark' \| 'system'` | `'light'` |
| `language` | `'zh' \| 'en'` | Browser language (`detectBrowserLanguage()`) |
| `audioEnabled` | `boolean` | `true` (stored in options schema; currently unused in UI) |
| `sectionEnabled` | `boolean` | `false` |
| `selectionTextEnabled` | `boolean` | `true` |
| `disabledSites` | `Array<{ host: string; icon: string }>` | `[]` |
| `keyboardShortcuts` | `{ activation?: string; save?: string; saveSection?: string }` | `{ activation: 'Alt+T', save: 'Alt+S', saveSection: 'Alt' }` |

Analytics one-time event deduplication uses `chrome.storage.local` under key `omnibox_track_event` (`packages/shared/lib/utils/track.ts`).

**Note on `useOption` hooks**: There are two hooks with the same name:
- `packages/shared/lib/hooks/useOption.tsx` (used by `pages/options/`): accesses `chrome.storage.sync` directly.
- `pages/content/src/hooks/useOption.tsx` (used by `pages/content/`): proxies storage reads/writes through background messages (`storage` / `set-storage`).
Both refetch on `window` `focus`.

## Internationalization (3 places)

When adding or editing UI copy, check all three sources:

1. `packages/i18n/locales/{en,zh_CN}/messages.json` — Chrome/Firefox/Safari manifest strings (`extensionName`, `extensionDescription`, etc.).
2. `pages/content/src/i18n/locales/{en,zh}.json` and `pages/options/src/i18n/locales/{en,zh}.json` — React UI translations loaded via `i18next`.
3. `chrome-extension/public/restricted-popup.js` — Hardcoded `messages` object for the native restricted popup (does not use `i18next` or `chrome.i18n`).
