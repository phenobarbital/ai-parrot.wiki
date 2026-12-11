# parrot.integrations.core.auth.post_auth

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-integrations/src/parrot/integrations/core/auth/post_auth.py)

PostAuthProvider protocol and registry for secondary authentication flows.

Secondary auth providers run AFTER a primary authentication succeeds and
before the auth flow completes on the client side. A provider is responsible
for:

1. Building a provider-specific authorization URL that the login page can
   redirect to after the primary auth completes.
2. Handling the provider-specific result payload received from the combined
   callback — exchanging codes for tokens, persisting them, and creating
   identity mapping records.

This module defines only the **generic framework** (protocol + registry).
Concrete providers (e.g., ``JiraPostAuthProvider``) live in their own
modules (see ``parrot.integrations.telegram.post_auth_jira``).

## Class `PostAuthProvider`

Protocol for secondary authentication providers.

Implementations must declare a class-level ``provider_name`` attribute
(the key used in YAML ``post_auth_actions``) and implement the two
async methods below.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `provider_name` | `str` | Unique name of the provider (e.g., ``"jira"``). Matches the ``provider`` field of ``PostAuthAction`` in YAML. |

### Method `PostAuthProvider.build_auth_url`

Return the authorization URL the login page should redirect to.

`build_auth_url(session: Any, config: Any, callback_base_url: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session` | `Any` |  | The current user session (type depends on the calling integration, e.g. ``TelegramUserSession`` for the Telegram integration). |
| `config` | `Any` |  | The agent configuration for the calling integration. |
| `callback_base_url` | `str` |  | Public base URL of the combined callback endpoint (e.g., ``https://host/api/auth/callback``). |

Returns: `str` — An absolute authorization URL for this provider's consent page.

### Method `PostAuthProvider.handle_result`

Process the secondary auth result payload from the callback.

`handle_result(data: Dict[str, Any], session: Any, primary_auth_data: Dict[str, Any]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Dict[str, Any]` |  | Provider-specific payload (e.g., ``{"code", "state"}`` for OAuth2 providers). |
| `session` | `Any` |  | The user session already populated by the primary auth handler (type depends on the calling integration). |
| `primary_auth_data` | `Dict[str, Any]` |  | The payload from the primary auth (e.g., user_id / token / display_name / email). |

Returns: `bool` — True on success, False on any failure (the wrapper decides whether to roll back based on the ``required`` flag).

## Class `PostAuthRegistry`

Registry mapping provider names to ``PostAuthProvider`` instances.

The registry is populated at wrapper initialization from the
``post_auth_actions`` YAML config. Each entry's ``provider`` string
is used as the registry key.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `providers` | `List[str]` | Return the list of registered provider names. |

### Method `PostAuthRegistry.register`

Register a provider under its ``provider_name``.

`register(provider: PostAuthProvider) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `provider` | `PostAuthProvider` |  | A ``PostAuthProvider`` instance. |

Raises:

- `AttributeError` — If the provider does not declare
``provider_name``.

### Method `PostAuthRegistry.get`

Look up a provider by name.

`get(name: str) -> Optional[PostAuthProvider]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | The provider name (case-sensitive). |

Returns: `Optional[PostAuthProvider]` — The registered provider, or None if no match.

## Attribute `logger`
