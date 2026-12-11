# parrot.core.ws_auth

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/core/ws_auth.py)

WebSocket / token authentication infrastructure.

Shared, dependency-light auth primitives for any AI-Parrot service that needs
to authenticate connections — typically WebSocket transports that validate a
JWT from the ``Sec-WebSocket-Protocol`` subprotocol or a first ``auth`` message
(browsers cannot set an ``Authorization`` header on a WebSocket).

This module lives in ``parrot.core`` precisely so it carries **no hard
dependencies** on any concrete service (voice bots, form designer, etc.). It
imports only the standard library, ``navconfig.logging`` and — lazily, inside
``validate()`` — ``jwt`` / ``navigator_auth``. Consumers:

- ``parrot.voice.handler`` (VoiceChatHandler) — re-exports for backward compat.
- ``parrot_formdesigner`` audio-form WebSocket handler.
- any future WS service requiring authentication.

## Class `AuthenticatedUser`

Represents an authenticated user from a JWT token.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `username` | `str` |  |  |
| `email` | `str` | `''` |  |
| `roles` | `List[str]` | `list()` |  |
| `permissions` | `List[str]` | `list()` |  |
| `raw_payload` | `Dict[str, Any]` | `dict()` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `username` | `str` |  |  |
| `email` | `str` | `''` |  |
| `roles` | `List[str]` | `field(default_factory=list)` |  |
| `permissions` | `List[str]` | `field(default_factory=list)` |  |
| `raw_payload` | `Dict[str, Any]` | `field(default_factory=dict)` |  |

## Class `TokenValidator`

JWT Token validator.

Supports multiple validation backends:
- navigator_auth (production)
- Custom validator function
- Fallback for testing

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `secret_key` | `Optional[str]` | `None` | JWT secret key (if not using navigator_auth) |
| `algorithm` | `str` | `'HS256'` | JWT algorithm (default HS256) |
| `validator_func` | `Optional[Callable[[str], Optional[Dict[str, Any]]]]` | `None` | Custom async validator function |
| `allow_anonymous` | `bool` | `False` | Allow connections without authentication |

### Method `TokenValidator.validate`

Validate JWT token and return user info.

`validate(token: str) -> Optional[AuthenticatedUser]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `token` | `str` |  | JWT bearer token |

Returns: `Optional[AuthenticatedUser]` — AuthenticatedUser if valid, None otherwise
