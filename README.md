# Vault Clean for ChatGPT (Space & Library Fork)

Chrome Extension (Manifest V3) for bulk cleaning files in **ChatGPT Space** (`https://chatgpt.com/space`) and legacy **ChatGPT Library** (`https://chatgpt.com/library`).

Forked from [cycerzzz/chatgpt-library-cleaner](https://github.com/cycerzzz/chatgpt-library-cleaner) (MIT License) with stability, security, localization, and ChatGPT Space fixes.

---

## What Changed in This Fork (v1.0.1)

- **ChatGPT Space support**: mounts and operates on `/space`, `/space/*`, `/library`, and `/gpts/library` (both overlay panel and popup dashboard).
- **Direct API deletion with DOM fallback**: queries `/backend-api/files/library/nodes` with cursor/offset pagination and soft-deletes via `DELETE /backend-api/files/library/files/{id}` after verifying the first request; falls back to DOM scanning and UI calibration if endpoints differ.
- **Instant session auth**: hydrates the Bearer token from `https://chatgpt.com/api/auth/session` in memory when intercepted headers have not arrived yet, and buffers headers captured from `fetch(Request)` and `XHR` before the bridge handshake completes.
- **Volatile credential handling**: removes persistence of the captured `Authorization` header to `chrome.storage.local`; calibrated replay templates live only in tab-scoped `sessionStorage` with `authorization` stripped.
- **Fixed `document_start` crash & click-blocking overlay**: defers Shadow DOM mounting and `MutationObserver` until `document.body` exists, and converts camelCase style keys (`pointerEvents`, `zIndex`, etc.) to kebab-case for `CSSStyleDeclaration.setProperty`.
- **Fixed auto-resume and retry bounds**: persists per-tab auto-resume and no-progress counters in `sessionStorage` across reload cycles, throttles deletion workers via `rateLimiter` (`MAX_CONCURRENT_DELETIONS = 5`), and updates batch progress and last-cleanup timestamps.
- **Localized UI support**: matches both English and Russian ChatGPT UI buttons (`All` / `Все`, `Delete` / `Удалить`, dialog confirmation buttons).
- **Built-in diagnostics (`Diag`)**: inspects read-only API probe statuses, DOM selectors, and observed `/backend-api/` paths without exposing tokens, copying JSON to the clipboard.
- **Zero third-party network calls**: removes the external Google Fonts `@import` from `popup/popup.html` and replaces `innerHTML` with `textContent` in `popup/popup.js`.

---

## Installation (Chrome / Chromium)

No build step is required; the extension runs on native ES Modules (Manifest V3).

1. Clone or download this repository and extract it to a local folder.
2. Open `chrome://extensions/` and turn on **Developer mode**.
3. Click **Load unpacked** and select the folder containing `manifest.json`.
4. Open `https://chatgpt.com/space` (or `https://chatgpt.com/library`).
5. Use the **Vault Clean** panel in the bottom-right corner: click **Start Clean** and type `DELETE ALL` to confirm.

Note: soft-deleted files may move to ChatGPT's Trash / Recently Deleted until emptied or purged by OpenAI.

---

## Permissions

| Permission / Host | Purpose |
| :--- | :--- |
| `storage` | Persists cumulative deleted item count, theme preference, and last cleanup timestamp in `chrome.storage.local`. |
| `tabs` | Lets the popup check whether the active tab is on `chatgpt.com/space` or `/library`, query content script status, and open the Space page. |
| `https://chatgpt.com/*` | Injects the content script and reads/sends same-origin requests strictly on `https://chatgpt.com`. |

---

## Troubleshooting

- **Panel does not appear**: verify the tab URL is `https://chatgpt.com/space` or `https://chatgpt.com/library`, then reload the extension in `chrome://extensions/` and refresh the tab (`F5`).
- **OpenAI changed Space endpoints or selectors**: click **Diag** in the floating panel to copy a sanitized diagnostic JSON report (without auth tokens) to your clipboard.

---

## License

MIT License (upstream: [cycerzzz/chatgpt-library-cleaner](https://github.com/cycerzzz/chatgpt-library-cleaner)).
