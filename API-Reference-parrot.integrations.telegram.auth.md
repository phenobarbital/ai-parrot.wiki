# parrot.integrations.telegram.auth

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-integrations/src/parrot/integrations/telegram/auth.py)

Telegram user authentication — strategies and session management.

Provides an abstract auth strategy interface with concrete implementations
for Navigator Basic Auth, Azure AD SSO, OAuth2 (Authorization Code + PKCE),
and a Composite multi-method router (CompositeAuthStrategy) introduced by
FEAT-109 for mixed-identity deployments.

## Class `AbstractAuthStrategy`

Base class for Telegram authentication strategies.

Each strategy knows how to:
- Build a login keyboard (WebApp button) for the Telegram user.
- Handle the callback data returned from the WebApp.
- Validate an existing session token.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` |  |
| `supports_post_auth_chain` | `bool` |  |

### Method `AbstractAuthStrategy.build_login_keyboard`

Return the login markup for the configured WebApp or browser mode.

`build_login_keyboard(config: Any, state: str, *, next_auth_url: Optional[str] = None, next_auth_required: bool = False) -> Union[ReplyKeyboardMarkup, InlineKeyboardMarkup]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `Any` |  | TelegramAgentConfig instance. |
| `state` | `str` |  | CSRF state token for the auth flow. |
| `next_auth_url` | `Optional[str]` | `None` | Optional URL of a secondary authentication step (e.g., Jira OAuth2 authorization URL). Strategies that do not support the post-auth chain may ignore this kwarg. |
| `next_auth_required` | `bool` | `False` | If True, secondary auth is mandatory. Strategies that do not support the post-auth chain may ignore. |

Returns: `Union[ReplyKeyboardMarkup, InlineKeyboardMarkup]` — A ReplyKeyboardMarkup WebApp button or InlineKeyboardMarkup URL button.

### Method `AbstractAuthStrategy.handle_callback`

Process auth callback data returned from the WebApp.

`handle_callback(data: Dict[str, Any], session: TelegramUserSession) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Dict[str, Any]` |  | Parsed JSON data from ``message.web_app_data``. |
| `session` | `TelegramUserSession` |  | The user's Telegram session to populate. |

Returns: `bool` — True if authentication succeeded, False otherwise.

### Method `AbstractAuthStrategy.validate_token`

Validate an existing session token.

`validate_token(token: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `token` | `str` |  | The session or access token to validate. |

Returns: `bool` — True if the token is still valid.

## Alias `AbstractBot`

Re-exported from [`parrot.bots.abstract.AbstractBot`](API-Reference-parrot.bots.abstract).

## Class `AzureAuthStrategy`

Navigator Azure AD SSO strategy.

Delegates the full OAuth2 flow to Navigator's /api/v1/auth/azure/ endpoint.
The bot only captures the JWT token returned via redirect. No signature
verification is performed; Navigator is the trusted issuer.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `auth_url` | `str` |  | Navigator base authentication endpoint URL (used for token validation via NavigatorAuthClient). |
| `azure_auth_url` | `str` |  | Navigator's Azure SSO endpoint URL. E.g. ``https://nav.example.com/api/v1/auth/azure/``. |
| `login_page_url` | `Optional[str]` | `None` | URL of the static ``azure_login.html`` page served to the Telegram WebApp. |
| `post_auth_registry` | `Optional[Any]` | `None` | Optional ``PostAuthRegistry`` injected at construction time (Approach A). When provided and non-empty, ``handle_callback`` invokes the chain providers after the JWT is successfully validated. When ``None`` (default) or empty, the strategy behaves as before FEAT-109. |

### Method `AzureAuthStrategy.build_login_keyboard`

Build the Azure SSO keyboard for WebApp or browser mode.

`build_login_keyboard(config: Any, state: str, *, next_auth_url: Optional[str] = None, next_auth_required: bool = False) -> Union[ReplyKeyboardMarkup, InlineKeyboardMarkup]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `Any` |  | TelegramAgentConfig (used for login_page_url fallback). |
| `state` | `str` |  | CSRF state token (kept for interface consistency; Azure flow uses Navigator-managed state internally). |
| `next_auth_url` | `Optional[str]` | `None` | Optional URL of a secondary authentication step. When set, the value is embedded in the WebApp URL so that ``azure_login.html`` can redirect to it after the JWT is captured (FEAT-109 post-auth chain). |
| `next_auth_required` | `bool` | `False` | If True, the secondary auth redirect is mandatory. Passed through to ``azure_login.html``. |

Returns: `Union[ReplyKeyboardMarkup, InlineKeyboardMarkup]` — ReplyKeyboardMarkup WebApp button or InlineKeyboardMarkup URL button pointing to ``azure_login.html?azure_auth_url=...``.

Raises:

- `ValueError` — If no login_page_url is configured.

### Method `AzureAuthStrategy.handle_callback`

Process Azure SSO callback: decode JWT and populate session.

Expects ``data`` to contain ``token`` (the Navigator JWT returned
after Azure SSO redirect).  Decodes the payload to extract user
identity fields and calls ``session.set_authenticated()``.

`handle_callback(data: Dict[str, Any], session: TelegramUserSession) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Dict[str, Any]` |  | Parsed JSON from Telegram WebApp sendData(). Must contain ``{"auth_method": "azure", "token": "<jwt>"}``. |
| `session` | `TelegramUserSession` |  | User session to populate on success. |

Returns: `bool` — True if authentication succeeded, False otherwise.

### Method `AzureAuthStrategy.validate_token`

Validate a Navigator JWT token, enforcing the 4-day session TTL.

`validate_token(token: str, session: Optional[TelegramUserSession] = None) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `token` | `str` |  | The JWT session token to validate. |
| `session` | `Optional[TelegramUserSession]` | `None` | Optional authenticated session. When provided, the 4-day TTL is checked via ``authenticated_at``. |

Returns: `bool` — True if the token is non-empty and the session (when given) has not exceeded the 4-day TTL.

## Alias `BROWSER_COMPLETE_PATH`

Re-exported from [`parrot.integrations.telegram.browser_login.BROWSER_COMPLETE_PATH`](API-Reference-parrot.integrations.telegram.browser_login).

## Class `BasicAuthStrategy`

Navigator Basic Auth strategy.

Wraps the existing ``NavigatorAuthClient`` and produces the same WebApp
keyboard / callback handling that the wrapper used before the strategy
refactor.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `auth_url` | `str` |  | Navigator authentication endpoint URL. |
| `login_page_url` | `Optional[str]` | `None` | URL of the static login HTML page served to the Telegram WebApp. |

### Method `BasicAuthStrategy.build_login_keyboard`

Build the Navigator login keyboard for WebApp or browser mode.

`build_login_keyboard(config: Any, state: str, *, next_auth_url: Optional[str] = None, next_auth_required: bool = False) -> Union[ReplyKeyboardMarkup, InlineKeyboardMarkup]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `Any` |  | TelegramAgentConfig (used for login_page_url fallback). |
| `state` | `str` |  | CSRF state token (unused for basic auth, kept for interface    consistency). |
| `next_auth_url` | `Optional[str]` | `None` | Optional URL of a secondary authentication step (e.g., Jira OAuth2 authorization URL) that the login page should redirect to after BasicAuth succeeds. When set, the login page participates in the FEAT-108 combined auth flow. |
| `next_auth_required` | `bool` | `False` | If True, secondary auth is mandatory; the login page reports an error on redirect failure instead of silently falling back to BasicAuth-only ``sendData``. |

Returns: `Union[ReplyKeyboardMarkup, InlineKeyboardMarkup]` — ReplyKeyboardMarkup with a WebApp button or InlineKeyboardMarkup URL button.

Raises:

- `ValueError` — If no login_page_url is configured.

### Method `BasicAuthStrategy.handle_callback`

Handle Navigator login callback data.

Expects ``data`` to contain ``user_id``, ``token``, and optionally
``display_name`` and ``email``.  Tolerates both legacy payloads (no
``auth_method`` key) and FEAT-109 payloads that include
``auth_method: "basic"``.

`handle_callback(data: Dict[str, Any], session: TelegramUserSession) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Dict[str, Any]` |  | Parsed JSON from Telegram WebApp sendData(). |
| `session` | `TelegramUserSession` |  | User session to populate on success. |

Returns: `bool` — True if the callback contained valid user info.

### Method `BasicAuthStrategy.validate_token`

Validate a Navigator session token.

`validate_token(token: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `token` | `str` |  | The session token to validate. |

Returns: `bool` — True if the token is valid.

## Class `CompositeAuthStrategy`

Multi-method auth router.

Owns a dict of per-method strategies keyed by their canonical ``.name``
(``"basic"``, ``"azure"``). At callback time, it reads
``data["auth_method"]`` and dispatches to the matching member. A single
WebApp button points to ``login_multi.html`` which shows all available
sign-in methods to the user.

Note: ``oauth2`` cannot be combined with other methods — ``login_multi.html``
does not implement an OAuth2 flow.  The config validator (TASK-784 /
TASK-I2) enforces this constraint at startup.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `strategies` | `Dict[str, AbstractAuthStrategy]` |  | Mapping of strategy name → strategy instance. Must contain at least one entry. |
| `login_page_url` | `str` |  | URL of ``login_multi.html`` served as the WebApp page. Must be non-empty. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` |  |
| `supports_post_auth_chain` | `bool` | Return True only when all member strategies support the chain. |

### Method `CompositeAuthStrategy.build_login_keyboard`

Build a login keyboard pointing at ``login_multi.html``.

Collects per-method auth URLs from the member strategies and
assembles a merged query string so the multi-method login page has
everything it needs to present each sign-in option.

`build_login_keyboard(config: Any, state: str, *, next_auth_url: Optional[str] = None, next_auth_required: bool = False) -> Union[ReplyKeyboardMarkup, InlineKeyboardMarkup]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `Any` |  | TelegramAgentConfig instance. |
| `state` | `str` |  | CSRF state token (forwarded to members for signing). |
| `next_auth_url` | `Optional[str]` | `None` | Optional post-auth chain URL; forwarded to all members that ``supports_post_auth_chain``. |
| `next_auth_required` | `bool` | `False` | Whether secondary auth is mandatory. |

Returns: `Union[ReplyKeyboardMarkup, InlineKeyboardMarkup]` — ReplyKeyboardMarkup with a WebApp button or InlineKeyboardMarkup URL button.

### Method `CompositeAuthStrategy.handle_callback`

Dispatch the WebApp callback to the matching member strategy.

Reads ``data["auth_method"]`` and delegates to the strategy whose
``.name`` matches. On success, records the originating method in
``session.metadata["auth_method"]`` so that ``validate_token`` can
dispatch to the same strategy without guessing. Unknown methods are
logged and return ``False``.

`handle_callback(data: Dict[str, Any], session: TelegramUserSession) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Dict[str, Any]` |  | Parsed JSON from Telegram WebApp sendData(). |
| `session` | `TelegramUserSession` |  | User session to populate on success. |

Returns: `bool` — True if the delegated strategy authenticated the user.

### Method `CompositeAuthStrategy.validate_token`

Validate a session token against the correct member strategy.

When ``session`` is provided and ``session.metadata["auth_method"]``
is set (written by ``handle_callback``), the token is validated
exclusively by the originating strategy. This prevents cross-type
validation (e.g. an Azure JWT being accepted by the BasicAuth stub
because ``NavigatorAuthClient.validate_token`` returns ``True`` for
any non-empty string).

Falls back to the insertion-order heuristic (``"basic"`` first) only
when the session is absent or the method is not recorded — e.g. for
sessions created before FEAT-109 was deployed.

`validate_token(token: str, session: Optional[TelegramUserSession] = None) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `token` | `str` |  | The session or access token to validate. |
| `session` | `Optional[TelegramUserSession]` | `None` | Optional user session. When provided, the originating auth method is read from ``session.metadata``. |

Returns: `bool` — True if the responsible member strategy considers the token valid.

## Class `GoogleAuthStrategy`

Navigator Google SSO strategy.

Delegates the full OAuth2 flow to Navigator's /api/v1/auth/google/ endpoint.
The bot only captures the JWT token returned via redirect. No signature
verification is performed; Navigator is the trusted issuer.

The redirect flow is identical to AzureAuthStrategy:
1. Telegram WebApp opens login page with ``google_auth_url`` param.
2. User clicks "Sign in with Google"; page redirects to Navigator's
   Google endpoint with ``redirect_uri`` pointing back to the login page.
3. Navigator redirects to Google for OAuth consent.
4. Google redirects back to Navigator's callback.
5. Navigator creates session, generates JWT, redirects back to the
   login page with ``?token=<jwt>&type=Bearer``.
6. Login page sends ``{auth_method: "google", token}`` via
   ``Telegram.WebApp.sendData()``.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `auth_url` | `str` |  | Navigator base authentication endpoint URL (used for token validation via NavigatorAuthClient). |
| `google_auth_url` | `str` |  | Navigator's Google SSO endpoint URL. E.g. ``https://nav.example.com/api/v1/auth/google/``. |
| `login_page_url` | `Optional[str]` | `None` | URL of the static login page served to the Telegram WebApp. |
| `post_auth_registry` | `Optional[Any]` | `None` | Optional ``PostAuthRegistry`` injected at construction time. When provided and non-empty, ``handle_callback`` invokes the chain providers after the JWT is successfully validated. |

### Method `GoogleAuthStrategy.build_login_keyboard`

Build the Google SSO keyboard for WebApp or browser mode.

`build_login_keyboard(config: Any, state: str, *, next_auth_url: Optional[str] = None, next_auth_required: bool = False) -> Union[ReplyKeyboardMarkup, InlineKeyboardMarkup]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `Any` |  | TelegramAgentConfig (used for login_page_url fallback). |
| `state` | `str` |  | CSRF state token (kept for interface consistency; Google flow uses Navigator-managed state internally). |
| `next_auth_url` | `Optional[str]` | `None` | Optional URL of a secondary authentication step. |
| `next_auth_required` | `bool` | `False` | If True, the secondary auth redirect is mandatory. |

Returns: `Union[ReplyKeyboardMarkup, InlineKeyboardMarkup]` — ReplyKeyboardMarkup WebApp button or InlineKeyboardMarkup URL button pointing to the login page with ``google_auth_url=...``.

Raises:

- `ValueError` — If no login_page_url is configured.

### Method `GoogleAuthStrategy.handle_callback`

Process Google SSO callback: decode JWT and populate session.

Expects ``data`` to contain ``token`` (the Navigator JWT returned
after Google SSO redirect). Decodes the payload to extract user
identity fields and calls ``session.set_authenticated()``.

`handle_callback(data: Dict[str, Any], session: TelegramUserSession) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Dict[str, Any]` |  | Parsed JSON from Telegram WebApp sendData(). Must contain ``{"auth_method": "google", "token": "<jwt>"}``. |
| `session` | `TelegramUserSession` |  | User session to populate on success. |

Returns: `bool` — True if authentication succeeded, False otherwise.

### Method `GoogleAuthStrategy.validate_token`

Validate a Navigator JWT token, enforcing the 4-day session TTL.

`validate_token(token: str, session: Optional[TelegramUserSession] = None) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `token` | `str` |  | The JWT session token to validate. |
| `session` | `Optional[TelegramUserSession]` | `None` | Optional authenticated session. When provided, the 4-day TTL is checked via ``authenticated_at``. |

Returns: `bool` — True if the token is non-empty and the session (when given) has not exceeded the 4-day TTL.

## Class `NavigatorAuthClient`

Authenticate Telegram users against Navigator API.

SSL verification is enabled by default.  Set the ``NAVIGATOR_SSL_VERIFY``
environment variable to ``false`` (or ``0`` / ``no``) to disable
verification in environments that use self-signed certificates.  Disabling
verification in production is a security risk — prefer installing the CA
certificate instead.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `auth_url` | `str` |  |  |
| `timeout` | `int` | `15` |  |

### Method `NavigatorAuthClient.login`

Authenticate against Navigator API.

Returns dict with user info on success, None on failure.
Expected response: {"user_id": ..., "display_name": ..., "token": ...}

`login(username: str, password: str) -> Optional[Dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `username` | `str` |  |  |
| `password` | `str` |  |  |

Returns: `Optional[Dict]`

### Method `NavigatorAuthClient.validate_token`

Validate an existing session token (optional future use).

`validate_token(token: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `token` | `str` |  |  |

Returns: `bool`

## Class `OAuth2AuthStrategy`

OAuth2 Authorization Code strategy with PKCE.

Handles the full OAuth2 flow:
1. Build an authorization URL (with PKCE code_challenge).
2. After the user authenticates, exchange the code for tokens.
3. Fetch user profile from the provider's userinfo endpoint.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `Any` |  | TelegramAgentConfig with OAuth2 settings populated. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `provider_label` | `str` | Human-readable label for the OAuth2 provider. |

### Method `OAuth2AuthStrategy.build_authorize_url`

Build the full OAuth2 authorization URL with PKCE.

Used by ``CompositeAuthStrategy.build_login_keyboard()`` to embed the
pre-generated authorization URL in the login page query params, so the
multi-method chooser can redirect to it on click.

The PKCE code_verifier is stored internally under ``state`` and is
consumed later by ``handle_callback()``.

`build_authorize_url(state: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `state` | `str` |  | CSRF state token. |

Returns: `str` — Full authorization URL with PKCE code_challenge.

### Method `OAuth2AuthStrategy.build_login_keyboard`

Build the OAuth2 authorization keyboard for WebApp or browser mode.

Generates PKCE challenge, stores the state, and returns a
ReplyKeyboardMarkup with a WebApp button or InlineKeyboardMarkup URL
button pointing to the provider's authorization URL.

`build_login_keyboard(config: Any, state: str, *, next_auth_url: Optional[str] = None, next_auth_required: bool = False) -> Union[ReplyKeyboardMarkup, InlineKeyboardMarkup]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `Any` |  | TelegramAgentConfig instance. |
| `state` | `str` |  | CSRF state token for the auth flow. |
| `next_auth_url` | `Optional[str]` | `None` | Accepted for interface uniformity; ignored by this strategy (supports_post_auth_chain is False). |
| `next_auth_required` | `bool` | `False` | Accepted for interface uniformity; ignored. |

Returns: `Union[ReplyKeyboardMarkup, InlineKeyboardMarkup]` — A ReplyKeyboardMarkup WebApp button or InlineKeyboardMarkup URL button.

### Method `OAuth2AuthStrategy.handle_callback`

Handle the OAuth2 callback from Telegram WebApp.

Expects ``data`` to contain ``code`` and ``state``.  Exchanges
the code for tokens, fetches userinfo, and populates the session.

`handle_callback(data: Dict[str, Any], session: TelegramUserSession) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Dict[str, Any]` |  | Parsed JSON from Telegram WebApp sendData(). |
| `session` | `TelegramUserSession` |  | User session to populate on success. |

Returns: `bool` — True if authentication succeeded.

### Method `OAuth2AuthStrategy.validate_token`

Check that the token is non-empty and the session hasn't exceeded the 7-day TTL.

`validate_token(token: str, session: Optional[TelegramUserSession] = None) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `token` | `str` |  | The OAuth2 access token to validate. |
| `session` | `Optional[TelegramUserSession]` | `None` | Optional user session; when provided, the 7-day TTL is enforced via ``authenticated_at``. |

Returns: `bool` — True if the token is valid and (if session given) not expired.

### Method `OAuth2AuthStrategy.is_session_expired`

Check if a session's authentication has exceeded the 7-day TTL.

`is_session_expired(session: TelegramUserSession) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session` | `TelegramUserSession` |  | The user session to check. |

Returns: `bool` — True if the session is expired or not authenticated.

### Method `OAuth2AuthStrategy.exchange_code`

Exchange an authorization code for tokens.

`exchange_code(code: str, code_verifier: str) -> Optional[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `code` | `str` |  | The authorization code from the provider redirect. |
| `code_verifier` | `str` |  | PKCE code verifier for this flow. |

Returns: `Optional[Dict[str, Any]]` — Token response dict on success, None on failure.

### Method `OAuth2AuthStrategy.fetch_userinfo`

Fetch user profile from the provider's userinfo endpoint.

`fetch_userinfo(access_token: str) -> Optional[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `access_token` | `str` |  | Bearer token for the userinfo request. |

Returns: `Optional[Dict[str, Any]]` — Userinfo dict on success, None on failure.

## Alias `OAuth2ProviderConfig`

Re-exported from [`parrot.integrations.core.auth.oauth2_providers.OAuth2ProviderConfig`](API-Reference-parrot.integrations.core.auth.oauth2_providers).

## Class `TelegramUserSession`

Cached identity for a Telegram user within a chat session.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `telegram_id` | `int` |  |  |
| `telegram_username` | `Optional[str]` | `None` |  |
| `telegram_first_name` | `Optional[str]` | `None` |  |
| `telegram_last_name` | `Optional[str]` | `None` |  |
| `nav_user_id` | `Optional[str]` | `None` |  |
| `nav_session_token` | `Optional[str]` | `None` |  |
| `nav_display_name` | `Optional[str]` | `None` |  |
| `nav_email` | `Optional[str]` | `None` |  |
| `authenticated` | `bool` | `False` |  |
| `authenticated_at` | `Optional[datetime]` | `None` |  |
| `metadata` | `Dict` | `dict()` |  |
| `oauth2_access_token` | `Optional[str]` | `None` |  |
| `oauth2_id_token` | `Optional[str]` | `None` |  |
| `oauth2_provider` | `Optional[str]` | `None` |  |
| `o365_access_token` | `Optional[str]` | `None` |  |
| `o365_id_token` | `Optional[str]` | `None` |  |
| `o365_provider` | `Optional[str]` | `None` |  |
| `o365_authenticated_at` | `Optional[datetime]` | `None` |  |
| `jira_account_id` | `Optional[str]` | `None` |  |
| `jira_email` | `Optional[str]` | `None` |  |
| `jira_display_name` | `Optional[str]` | `None` |  |
| `jira_cloud_id` | `Optional[str]` | `None` |  |
| `jira_authenticated_at` | `Optional[datetime]` | `None` |  |
| `tool_manager` | `Optional[ToolManager]` | `None` |  |
| `user_agent` | `Optional[AbstractBot]` | `None` |  |
| `post_login_ran` | `bool` | `False` |  |
| `principal_link_persisted` | `bool` | `False` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `telegram_id` | `int` |  |  |
| `telegram_username` | `Optional[str]` | `None` |  |
| `telegram_first_name` | `Optional[str]` | `None` |  |
| `telegram_last_name` | `Optional[str]` | `None` |  |
| `nav_user_id` | `Optional[str]` | `None` |  |
| `nav_session_token` | `Optional[str]` | `None` |  |
| `nav_display_name` | `Optional[str]` | `None` |  |
| `nav_email` | `Optional[str]` | `None` |  |
| `authenticated` | `bool` | `False` |  |
| `authenticated_at` | `Optional[datetime]` | `None` |  |
| `metadata` | `Dict` | `field(default_factory=dict)` |  |
| `oauth2_access_token` | `Optional[str]` | `None` |  |
| `oauth2_id_token` | `Optional[str]` | `None` |  |
| `oauth2_provider` | `Optional[str]` | `None` |  |
| `o365_access_token` | `Optional[str]` | `None` |  |
| `o365_id_token` | `Optional[str]` | `None` |  |
| `o365_provider` | `Optional[str]` | `None` |  |
| `o365_authenticated_at` | `Optional[datetime]` | `None` |  |
| `jira_account_id` | `Optional[str]` | `None` |  |
| `jira_email` | `Optional[str]` | `None` |  |
| `jira_display_name` | `Optional[str]` | `None` |  |
| `jira_cloud_id` | `Optional[str]` | `None` |  |
| `jira_authenticated_at` | `Optional[datetime]` | `None` |  |
| `tool_manager` | `Optional[ToolManager]` | `field(default=None, repr=False, compare=False)` |  |
| `user_agent` | `Optional[AbstractBot]` | `field(default=None, repr=False, compare=False)` |  |
| `post_login_ran` | `bool` | `field(default=False, repr=False, compare=False)` |  |
| `principal_link_persisted` | `bool` | `field(default=False, repr=False, compare=False)` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `user_id` | `str` | Return nav_user_id if authenticated, else telegram identifier. |
| `session_id` | `str` | Stable session key for conversation memory. |
| `display_name` | `str` | Human-readable name for display. |

### Method `TelegramUserSession.set_authenticated`

Mark session as authenticated with Navigator credentials.

`set_authenticated(nav_user_id: str, session_token: str, display_name: Optional[str] = None, email: Optional[str] = None, **extra_meta) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `nav_user_id` | `str` |  |  |
| `session_token` | `str` |  |  |
| `display_name` | `Optional[str]` | `None` |  |
| `email` | `Optional[str]` | `None` |  |
| `**extra_meta` |  | `{}` |  |

### Method `TelegramUserSession.set_jira_authenticated`

Record successful Jira OAuth2 3LO connection on this session.

Called by ``JiraPostAuthProvider.handle_result`` after the combined
auth callback succeeds so downstream code (prompt enrichment, tool
context) can surface the connected Jira identity instead of the
primary Navigator login identity.

`set_jira_authenticated(account_id: str, email: Optional[str], display_name: Optional[str], cloud_id: Optional[str] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `account_id` | `str` |  | Atlassian ``accountId`` (ARI) of the connected user. |
| `email` | `Optional[str]` |  | Atlassian account email (may be ``None`` when the user hides it). |
| `display_name` | `Optional[str]` |  | Atlassian display name. |
| `cloud_id` | `Optional[str]` | `None` | Optional Atlassian cloud_id for the selected site. |

### Method `TelegramUserSession.clear_jira_auth`

Clear the Jira OAuth2 connection fields (disconnect).

`clear_jira_auth() -> None`

### Method `TelegramUserSession.set_o365_authenticated`

Record a delegated Office365 connection for this Telegram session.

`set_o365_authenticated(access_token: str, id_token: Optional[str], provider: Optional[str]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `access_token` | `str` |  |  |
| `id_token` | `Optional[str]` |  |  |
| `provider` | `Optional[str]` |  |  |

### Method `TelegramUserSession.clear_o365_auth`

Clear Office365 delegated auth fields (disconnect).

`clear_o365_auth() -> None`

### Method `TelegramUserSession.clear_auth`

Clear authentication state (logout).

`clear_auth() -> None`

## Alias `ToolManager`

Re-exported from [`parrot.tools.manager.ToolManager`](API-Reference-parrot.tools.manager).

## Alias `get_provider`

Re-exported from [`parrot.integrations.core.auth.oauth2_providers.get_provider`](API-Reference-parrot.integrations.core.auth.oauth2_providers).

## Attribute `logger`
