# CLAUDE.md — Email Inbox Home Assistant Integration

This file provides context for Claude Code when working on this project.

## Project Overview

A HACS-deployable Home Assistant custom integration that displays Gmail and Microsoft 365 / Outlook emails as HA sensors, with a custom Lovelace card featuring a full-width horizontal unread-mail strip, a popup message reader, delete, and mark-as-read — all using OAuth2 (no passwords stored).

**Target instance:** `https://homeassistant.peterborough.madasc.com:8123`

---

## Repository Structure

```
email_inbox_hacs/
├── CLAUDE.md                          ← this file
├── README.md                          ← user-facing docs
├── hacs.json                          ← HACS metadata
└── custom_components/
    └── email_inbox/
        ├── __init__.py                ← integration setup, service registration
        ├── manifest.json              ← HA integration manifest (version 1.0.0)
        ├── const.py                   ← all constants
        ├── config_flow.py             ← UI setup wizard + options flow
        ├── sensor.py                  ← two sensors per account
        ├── gmail_client.py            ← Gmail API client
        ├── microsoft_client.py        ← Microsoft Graph API client
        ├── oauth_callback_view.py     ← custom HTTP view at /api/email_inbox/oauth_callback
        ├── api_view.py                ← REST view at /api/email_inbox/message_body
        ├── services.yaml              ← service descriptions for HA UI
        ├── strings.json               ← UI strings / translations source
        ├── translations/
        │   └── en.json                ← copy of strings.json
        └── www/
            └── email-inbox-card.js    ← custom Lovelace card (v4.0.0)
```

---

## Key Design Decisions

### OAuth2 Callback — custom path, not HA's built-in
HA's `/auth/external/callback` validates a state token it generates itself and rejects anything else with "Invalid state". This integration uses its own endpoint:
```
/api/email_inbox/oauth_callback
```
Registered in `oauth_callback_view.py`. Stores the auth code in a module-level dict keyed by state token; the config flow polls for it when the user clicks Submit.

### Popup on `document.body`, not in shadow DOM
The Lovelace card uses shadow DOM. `position: fixed` inside a shadow root is clipped by HA's multi-layer stacking context — the popup would be invisible or z-indexed behind panels. The popup is rendered into a `<div id="eic-root">` appended directly to `document.body` in `connectedCallback()` and removed in `disconnectedCallback()`.

### Backdrop is a sibling, not the popup's parent
The backdrop and dialog are both direct children of `#eic-root`, not parent-child. This means button clicks inside the dialog can never bubble to the backdrop — no `stopPropagation` needed. This was critical for mobile where `stopPropagation` on `pointerdown` doesn't reliably block subsequent `click` events.

### Click-only event model (no touchend)
`touch-action: manipulation` on every interactive element eliminates the 300ms tap delay on mobile. No `touchend` fallbacks are used — they cause double-firing on Android Chrome and `e.currentTarget` is null when called manually outside a live dispatch.

### JSON serialisation — explicit `json.dumps(ensure_ascii=True)`
HA's `HomeAssistantView.self.json()` uses `ensure_ascii=False`, which emits U+2028 (Line Separator) and U+2029 (Paragraph Separator) as literal characters. JavaScript's `JSON.parse` treats these as line terminators inside strings and throws. `api_view.py` bypasses `self.json()` and uses explicit `json.dumps(ensure_ascii=True)` with a pre-pass to strip control characters.

### Base64 decoding (Gmail)
Gmail API returns message body parts as base64url. The correct padding approach is: strip existing `=` chars, then add `"=" * ((4 - len(s) % 4) % 4)`. Always appending `"=="` (as many older examples do) corrupts strings whose length mod 4 is already 0.

### iframe uses Blob URL, not srcdoc
HTML email bodies are loaded into a sandboxed `<iframe>` via `URL.createObjectURL(blob)` rather than `srcdoc`. Using `srcdoc` with `esc()` double-encodes all HTML entities; attribute-length limits on some browsers also cap `srcdoc` at ~2MB.

---

## Integration Details

### Providers
| Constant | Value |
|----------|-------|
| `PROVIDER_GMAIL` | `"gmail"` |
| `PROVIDER_MICROSOFT365` | `"microsoft365"` |

### OAuth2 scopes
| Provider | Scope | Why |
|----------|-------|-----|
| Gmail | `https://www.googleapis.com/auth/gmail.modify` | Read + trash + mark-read. `gmail.readonly` causes 403 on write ops. |
| Microsoft 365 | `https://graph.microsoft.com/Mail.ReadWrite` | Read + delete + mark-read. `Mail.Read` causes 403 on write ops. |
| Microsoft 365 | `offline_access` | Required for refresh token |

### Redirect URI (must be registered in Google/Azure)
```
https://homeassistant.peterborough.madasc.com:8123/api/email_inbox/oauth_callback
```

### Sensors created per account
| Entity suffix | State | Key attributes |
|---------------|-------|----------------|
| `_unread_count` | integer | `provider`, `account` |
| `_inbox` | latest subject string | `emails[]` (with `id` field), `unread_count`, `latest_sender`, `latest_subject`, `latest_date`, `provider`, `account` |

The `id` field in each email dict is critical — it's what the card passes to the delete/mark-read services. It was accidentally omitted in an early version of `sensor.py`.

### Services
| Service | Parameters | Notes |
|---------|-----------|-------|
| `email_inbox.delete_email` | `entry_id`, `message_id` | Gmail: trash. M365: Graph `DELETE /me/messages/{id}` (not `/move` — more reliable) |
| `email_inbox.mark_read` | `entry_id`, `message_id` | Gmail: remove UNREAD label. M365: PATCH `isRead: true` |

### Update interval
5 minutes (`UPDATE_INTERVAL_MINUTES = 5` in `const.py`).

---

## Lovelace Card

**File:** `www/email-inbox-card.js`  
**Version:** 4.0.0  
**Custom element:** `email-inbox-card`

### Card config options
```yaml
type: custom:email-inbox-card
entity: sensor.gmail_inbox       # required
entry_id: abc1234def5678         # required — config entry ID
title: Unread Emails             # default: "Unread Emails"
max_display: 20                  # default: 20
tile_width: 260                  # tile width in px, default: 260
confirm_delete: true             # default: true
```

### Full-width mechanism
- `getGridOptions()` returns `{ columns: 12, rows: 3, min_columns: 4, min_rows: 2 }` — tells HA's Lovelace grid to allocate the full 12-column row
- Shadow host CSS: `grid-column: 1 / -1` as a fallback for older HA versions

### API endpoint used by card
`GET /api/email_inbox/message_body?entry_id=...&message_id=...`  
Requires HA bearer token in `Authorization` header.  
Returns: `{ id, subject, from, to, date, body_html, body_text }`

---

## API Views

### `oauth_callback_view.py`
- **Path:** `/api/email_inbox/oauth_callback`
- **Auth:** `requires_auth = False` (must be false — provider redirects unauthenticated)
- **Method:** GET
- **Stores:** `{ code, error }` in `_PENDING_CODES[state]` dict
- **Exports:** `pop_pending_code(state)`, `get_callback_url(ha_url)`

### `api_view.py`
- **Path:** `/api/email_inbox/message_body`
- **Auth:** `requires_auth = True`
- **Method:** GET
- **Returns:** Safe JSON using `ensure_ascii=True` (bypasses HA serialiser)
- **Body cap:** 256 KB per provider to prevent oversized responses

---

## Common Pitfalls & Bugs Fixed

| Symptom | Root cause | Fix |
|---------|-----------|-----|
| "Invalid state" on OAuth | Using `/auth/external/callback` — HA owns that path | Use `/api/email_inbox/oauth_callback` |
| "No reply address" / redirect_uri mismatch | Wrong URI registered in Google/Azure | Register exact URI including port and path |
| 403 on delete/mark-read | `Mail.Read` or `gmail.readonly` scope — write ops need write scope | Use `Mail.ReadWrite` / `gmail.modify`; must re-auth after scope change |
| `message_id = undefined` in service call | `sensor.py` was not including `id` in the email attribute list | Added `"id": email.get("id", "")` to the attribute dict |
| `JSON.parse` fails with "unexpected non-whitespace" | HA serialiser emits U+2028/U+2029 as literals | Explicit `json.dumps(ensure_ascii=True)` in `api_view.py` |
| Gmail body garbled | Base64 always adding `"=="` regardless of existing padding | Strip existing `=`, add exactly `(4 - len(s) % 4) % 4` chars |
| Popup invisible / behind HA panels | Shadow DOM stacking context clips `position:fixed` | Popup appended to `document.body` outside all shadow trees |
| Popup buttons not working (mobile) | `e.currentTarget` null in manual `handler(e)` call; `touchend`+`click` double-fire | Click-only event model; data attrs captured at bind time |
| Backdrop closes popup when tapping buttons | Backdrop was parent of dialog; bubbling reached it | Backdrop and dialog are siblings; click can't bubble between siblings |
| HTML email renders as raw markup | `srcdoc="${esc(body_html)}"` double-encodes entities | Blob URL: `iframe.src = URL.createObjectURL(blob)` |
| M365 delete fails with 500 | Using `POST /messages/{id}/move` which is unreliable | Use `DELETE /messages/{id}` directly |

---

## Development Notes

### Adding a new provider
1. Add a `PROVIDER_X = "x"` constant in `const.py`
2. Create `x_client.py` implementing `async_fetch_emails()`, `async_fetch_message_body()`, `async_delete_email()`, `async_mark_read()`, `get_token_data()`
3. Add config flow steps in `config_flow.py` (credentials → oauth → settings)
4. Wire up in `__init__.py` provider selection block
5. Add provider display name to `sensor.py`

### Bumping the card version
Update `const CARD_VERSION` in `www/email-inbox-card.js`. Users must replace `/config/www/email-inbox-card.js` and hard-refresh (`Ctrl+Shift+R`) after any card change — browsers cache JS aggressively.

### Bumping the integration version
Update `"version"` in `manifest.json`. HACS uses this for update detection.

### Testing OAuth flow manually
Visit in browser (while logged out of HA):
```
https://homeassistant.peterborough.madasc.com:8123/api/email_inbox/oauth_callback?code=test&state=test
```
Should show the green success page without any HA login prompt.

### Token refresh
Both clients refresh automatically on 401. The refreshed token is persisted back to the config entry via `hass.config_entries.async_update_entry()` in `__init__.py`'s `async_update_data()`. If the refresh token itself expires, the user must remove and re-add the integration.

---

## Dependencies

### Python (declared in manifest.json)
```
google-auth>=2.22.0
google-auth-oauthlib>=1.0.0
google-api-python-client>=2.97.0
msal>=1.24.0
```
Note: `aiohttp` is used directly for all HTTP calls (already available in HA's venv) — the above packages are declared but actual API calls use raw aiohttp for async compatibility.

### JavaScript
No external dependencies. Plain vanilla JS custom element using the Web Components API.

---

## Files NOT to Edit

- `translations/en.json` — auto-copied from `strings.json`. Edit `strings.json` and copy.
- `hacs.json` — only needs updating if the repo URL or category changes.
