# API and Integration

This document covers how the extension authenticates with OmniBox, communicates with backend endpoints, integrates with `omnibox-web`, and tracks analytics events.

## HTTP client and authentication (`packages/shared/lib/utils/axios.ts`)

Despite the filename, `axios` is a thin wrapper around the Fetch API with extension-specific behavior:

- **Cookie-based auth**: Every request sends `credentials: 'include'` and header `From: extension`. The extension never stores a JWT or API key; authentication relies on the browser's existing session cookie for `apiBaseUrl`.
- **Timeout**: Requests time out after **10 seconds** via `AbortController`.
- **`opaqueredirect` retry**: Requests use `redirect: 'manual'`. If the server returns `response.type === 'opaqueredirect'` (for example, bare domain redirecting to `www.`), `axios` automatically retries once with `www.` prepended to `parsedUrl.hostname`.
- **`401` handling**: When a response returns HTTP `401`, `axios` removes `namespaceId` and `resourceId` from `chrome.storage.sync` so the user is prompted to log in and re-resolve their workspace on next use.
- **Error message extraction**: For non-2xx responses, `axios` attempts to parse JSON and reject with `body.message` if present, falling back to `HTTP error! status: <status>`.

## Base URL and self-hosted deployments

- Default `apiBaseUrl` is `https://www.omnibox.pro`.
- Users can override `apiBaseUrl` in **Options → Advanced** (`pages/options/src/advance/index.tsx`) to point at a self-hosted OmniBox instance.
- Saving a new `apiBaseUrl` clears `namespaceId` and `resourceId` in `chrome.storage.sync` and issues a `GET /api/v1/user/me` check.
- `chrome-extension/src/background/utils.ts` restricts saving on both `omnibox.pro` (all subdomains) **and** the origin of the configured `apiBaseUrl`.

## Cross-repo login tab auto-close contract

When an unauthenticated user clicks **Login now** in the popup (`pages/content/src/widgets/popup/Auth.tsx`, `pages/content/src/widgets/restricted-popup/index.tsx`, or `chrome-extension/public/restricted-popup.js`):

1. The extension opens `${apiBaseUrl}/user/login?from=extension_login` in a new tab.
2. `pages/content/src/utils/close.ts` runs on the configured `apiBaseUrl` hostname and attaches a `MutationObserver` to `document.body` watching the `class` attribute.
3. After login completes, `omnibox-web` adds the `please_close_me` class to `document.body`.
4. `close.ts` detects `please_close_me`, disconnects the observer, and sends `{ action: 'close-tab' }` to the background script, closing the login tab and returning focus to the user's original page (whose `focus` listener triggers `useUser` to refetch login state).

Do not rename `from=extension_login` or `please_close_me` without updating `omnibox-web` in lockstep.

## Backend API endpoints

All endpoints are prefixed with the normalized `apiBaseUrl` (trailing slash stripped):

| Method | Path | Caller(s) | Purpose & Details |
|--------|------|-----------|-------------------|
| `POST` | `/api/v1/wizard/collect/gzip` | `background/index.ts` (`collect` action) | Saves a web page, selection, or section. Multipart `FormData`: `url`, `title`, `parentId` (`resourceId`), `namespace_id`, `html` (gzipped `Blob` named `html.gz`). Header: `x-lang`. Returns `{ resource_id }`. |
| `GET` | `/api/v1/user/me` | `content/hooks/useUser.ts`, `options/hooks/useUser.tsx`, `options/advance/index.tsx`, `restricted-popup` | Checks current login state and returns user info (`id`, `username`, `email`). |
| `POST` | `/api/v1/logout` | `options/header/profile.tsx` | Logs out the current session, then clears `namespaceId` and `resourceId` from `chrome.storage.sync`. |
| `GET` | `/api/v1/namespaces` | `popup/Page.tsx`, `popup/save/Namespace.tsx`, `options/header/profile.tsx`, `restricted-popup` | Lists user namespaces; first namespace is chosen automatically if none is stored. |
| `GET` | `/api/v1/namespaces/:namespaceId/root` | `popup/Page.tsx`, `popup/save/Namespace.tsx`, `popup/save/resource/index.tsx`, `Choose.tsx`, `options/header/profile.tsx` | Fetches `private` and `teamspace` root nodes and top-level folders (`resource_type === 'folder'`). |
| `GET` | `/api/v1/namespaces/:namespaceId/resources/:resourceId` | `popup/Page.tsx`, `popup/save/resource/index.tsx` | Resolves the display name of the currently selected target folder and verifies it still exists (falls back to `private` root if missing). |
| `GET` | `/api/v1/namespaces/:namespaceId/members/count` | `popup/save/resource/ChooseWrapper.tsx` | Checks member count to decide whether to show teamspace folders in the save picker. |
| `GET` | `/api/v1/user/option/theme` | `options/common/theme.tsx` | Reads server-side theme preference and syncs it into local storage. |
| `GET` | `/api/v1/user/option/language` | `options/common/language.tsx` | Reads server-side language preference (`en-US` / `zh-CN`) and syncs it (`en` / `zh`). |
| `POST` | `/api/v1/user/option` | `options/common/theme.tsx`, `options/common/language.tsx` | Persists `{ name: 'theme' \| 'language', value }` to the backend. |
| `POST` | `/api/v1/trace` | `packages/shared/lib/utils/track.ts` | Sends `{ events: [{ name, props }] }` analytics payloads. |

### Selection and section HTML wrapping

- **Whole page** (`Collect.tsx`, `KeyboardHandler`): sends `document.documentElement.outerHTML`.
- **Selected text / section** (`toolbar/toolbars.tsx`, `section/toolbar/index.tsx`): wraps content in `<html><head><title>${document.title}</title></head><body><p>${toolbar}</p></body></html>`.

## Analytics events (`/api/v1/trace`)

`packages/shared/lib/utils/track.ts` supports `once: true`, which records sent event names in `chrome.storage.local` under `omnibox_track_event` to avoid duplicate reporting.

Tracked events:
- `extension_icon_pinned` (`{ pinned: '1' | '0' }`, MV3 only)
- `save_to_omnibox_in_extension` (whole-page save from popup)
- `save_to_omnibox_in_extension_underline` (save from text-selection toolbar)
- `save_to_omnibox_in_extension_section` (save from DOM section selector)
- `copy_text_in_extension_underline` / `copy_text_in_extension_section`
- `open_restricted_popup` (`{ once: true, section: 'ext_restricted_popup', restrictionType }`)

## External and product URLs

| Purpose | URL Pattern | Where Defined |
|---------|-------------|---------------|
| Login from popup / restricted popup | `${apiBaseUrl}/user/login?from=extension_login` | `Auth.tsx`, `restricted-popup/index.tsx`, `restricted-popup.js` |
| Login when clicking Open Space unauthenticated | `${apiBaseUrl}/user/login?from=extension` | `Header.tsx`, `restricted-popup/index.tsx`, `restricted-popup.js` |
| Open workspace | `${apiBaseUrl}/${namespaceId}/chat?lang=${lang}` | `Header.tsx`, `restricted-popup/index.tsx`, `restricted-popup.js` |
| View saved resource | `${apiBaseUrl}/${namespaceId}/${resourceId}` | `feedback/Notification.tsx` |
| Feedback & uninstall URL | `https://www.omnibox.pro/community/` | `background/index.ts`, `Header.tsx`, `restricted-popup/index.tsx`, `restricted-popup.js` |
