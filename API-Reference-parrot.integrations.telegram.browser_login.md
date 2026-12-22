# parrot.integrations.telegram.browser_login

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-integrations/src/parrot/integrations/telegram/browser_login.py)

Browser-mode Telegram login (FEAT-854).

State registry correlating a CSRF ``state`` with a Telegram chat, the browser
identity-verification contract, and the browser result pages. The aiohttp
completion handler is appended by TASK-5424.

Never import ``auth.py`` or ``wrapper.py`` here: ``auth.py`` imports
``BROWSER_COMPLETE_PATH`` from this module.

## Attribute `BROWSER_COMPLETE_PATH`

## Attribute `BROWSER_LOGIN_APP_KEY`

## Attribute `BROWSER_STATE_PREFIX`

## Attribute `BROWSER_VERIFIERS_APP_KEY`

## Class `BrowserIdentityVerifier`

Server-owned verifier bound to one issuer, audience/application and tenant.

### Method `BrowserIdentityVerifier.verify`

Return the verified identity or raise one of the two typed errors.

`verify(token: str, *, auth_method: str, bot_id: str, tenant_id: Optional[str]) -> VerifiedBrowserIdentity`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `token` | `str` |  |  |
| `auth_method` | `str` |  |  |
| `bot_id` | `str` |  |  |
| `tenant_id` | `Optional[str]` |  |  |

Returns: `VerifiedBrowserIdentity`

## Class `BrowserLoginEntry`

One pending browser-mode login, keyed by CSRF state.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `state` | `str` |  |  |
| `telegram_id` | `int` |  |  |
| `chat_id` | `int` |  |  |
| `bot_id` | `str` |  |  |
| `bot_username` | `Optional[str]` |  |  |
| `created_at` | `float` |  |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `state` | `str` |  |  |
| `telegram_id` | `int` |  |  |
| `chat_id` | `int` |  |  |
| `bot_id` | `str` |  |  |
| `bot_username` | `Optional[str]` |  |  |
| `created_at` | `float` |  |  |

## Class `BrowserLoginRegistry`

Process-local login attempts and browser-only confirmation secrets with a shared TTL.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ttl_seconds` | `float` | `_REGISTRY_TTL_SECONDS` |  |

### Method `BrowserLoginRegistry.cancel`

Invalidate pending and in-flight attempts for this bot and sender.

`cancel(*, bot_id: str, telegram_id: int) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `bot_id` | `str` |  |  |
| `telegram_id` | `int` |  |  |

### Method `BrowserLoginRegistry.register`

Register an attempt, superseding prior logins for this bot/user or bot/chat.

`register(entry: BrowserLoginEntry) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `entry` | `BrowserLoginEntry` |  |  |

### Method `BrowserLoginRegistry.consume`

Consume the callback state once; retain its generation until confirmation or cancellation.

`consume(state: str) -> Optional[BrowserLoginEntry]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `state` | `str` |  |  |

Returns: `Optional[BrowserLoginEntry]`

### Method `BrowserLoginRegistry.peek`

Return a pending callback entry, never a confirmation candidate.

`peek(state: str) -> Optional[BrowserLoginEntry]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `state` | `str` |  |  |

Returns: `Optional[BrowserLoginEntry]`

### Method `BrowserLoginRegistry.stage`

Return a fresh confirmation code for a consumed, current, unexpired attempt.

`stage(entry: BrowserLoginEntry, candidate: Any, *, requires_post_auth: bool) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `entry` | `BrowserLoginEntry` |  |  |
| `candidate` | `Any` |  |  |
| `requires_post_auth` | `bool` |  |  |

Returns: `str`

Raises:

- `BrowserVerificationError` — The attempt expired, was replaced, or was already staged.

### Method `BrowserLoginRegistry.confirm`

Atomically consume a code only when its bot, sender and chat match.

`confirm(code: str, *, bot_id: str, telegram_id: int, chat_id: int) -> Optional[PendingBrowserConfirmation]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `code` | `str` |  |  |
| `bot_id` | `str` |  |  |
| `telegram_id` | `int` |  |  |
| `chat_id` | `int` |  |  |

Returns: `Optional[PendingBrowserConfirmation]`

## Class `BrowserVerificationError`

The credential or identity was rejected (maps to HTTP 401).

## Class `BrowserVerifierUnavailableError`

The verifier or its backend could not answer (maps to HTTP 503).

## Attribute `PAGE_AUTH_METHODS`

## Class `PendingBrowserConfirmation`

Verified candidate awaiting Telegram proof; excluded from public serialization.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `entry` | `BrowserLoginEntry` |  |  |
| `candidate` | `Any` |  |  |
| `requires_post_auth` | `bool` | `False` |  |

## Attribute `TELEGRAM_WRAPPERS_APP_KEY`

## Class `VerifiedBrowserIdentity`

Identity proven by a server-side verifier (never by browser JSON).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `display_name` | `Optional[str]` | `None` |  |
| `email` | `Optional[str]` | `None` |  |

## Function `browser_complete_handler`

Consume a browser-mode login payload POSTed by a login page.

400 on malformed JSON / missing state; 410 on unknown or expired state;
401 on rejected credentials/identity mismatch; 503 on verifier unavailability;
202 with a browser-only confirmation code after verification; Telegram identity is still pending.
Never echoes tokens back in the response body.

`browser_complete_handler(request: web.Request) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |

Returns: `web.Response`

## Function `get_browser_identity_verifier`

Return the registered verifier, or None when app/bot/method has none.

`get_browser_identity_verifier(app: Optional[MutableMapping[str, Any]], *, bot_id: str, auth_method: str) -> Optional[BrowserIdentityVerifier]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `Optional[MutableMapping[str, Any]]` |  |  |
| `bot_id` | `str` |  |  |
| `auth_method` | `str` |  |  |

Returns: `Optional[BrowserIdentityVerifier]`

## Function `get_or_create_browser_login_registry`

Return the app-scoped registry, creating it under BROWSER_LOGIN_APP_KEY.

`get_or_create_browser_login_registry(app: MutableMapping[str, Any]) -> BrowserLoginRegistry`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `MutableMapping[str, Any]` |  |  |

Returns: `BrowserLoginRegistry`

## Function `is_browser_state`

Return True when ``state`` is in the browser namespace (routing only, not proof).

`is_browser_state(state: Optional[str]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `state` | `Optional[str]` |  |  |

Returns: `bool`

## Attribute `logger`

## Function `new_browser_state`

Return a fresh browser-mode CSRF state (``browser.`` + 32 random bytes).

`new_browser_state() -> str`

Returns: `str`

## Function `register_browser_identity_verifier`

Register ``verifier`` under app[BROWSER_VERIFIERS_APP_KEY][bot_id][auth_method].

`register_browser_identity_verifier(app: MutableMapping[str, Any], *, bot_id: str, auth_method: str, verifier: BrowserIdentityVerifier) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `MutableMapping[str, Any]` |  |  |
| `bot_id` | `str` |  |  |
| `auth_method` | `str` |  |  |
| `verifier` | `BrowserIdentityVerifier` |  |  |

## Function `render_browser_confirmation`

Render the escaped browser-only command and safe return link.

`render_browser_confirmation(bot_username: Optional[str], code: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `bot_username` | `Optional[str]` |  |  |
| `code` | `str` |  |  |

Returns: `str`

## Function `render_browser_error`

HTML error page (no auth data echoed back).

`render_browser_error(message: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `str` |  |  |

Returns: `str`

## Function `render_browser_success`

HTML success page with a t.me deep link back to the chat.

`render_browser_success(bot_username: Optional[str], display_name: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `bot_username` | `Optional[str]` |  |  |
| `display_name` | `str` |  |  |

Returns: `str`

## Function `setup_browser_auth_routes`

Register BROWSER_COMPLETE_PATH on the aiohttp app (idempotent) and exclude it from auth.

`setup_browser_auth_routes(app: web.Application) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `web.Application` |  |  |

## Function `telegram_deep_link`

Return ``https://t.me/<bot_username>`` for a valid username, else None.

`telegram_deep_link(bot_username: Optional[str]) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `bot_username` | `Optional[str]` |  |  |

Returns: `Optional[str]`
