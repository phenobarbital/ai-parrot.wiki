# parrot.integrations.msteams.formdesigner_identity

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-integrations/src/parrot/integrations/msteams/formdesigner_identity.py)

Tenant + bearer resolution for FormDesigner serving (FEAT-734 M2). Pure functions, no I/O.

## Class `LocalFormAuthorizer`

Host adapter to the embedded app's authoritative membership policy (NEW contract).

Missing adapter, rejection or lookup failure all deny. Neither the AAD map nor
client-supplied tenant metadata proves membership.

### Method `LocalFormAuthorizer.require_membership`

Return only for an authorized principal; otherwise raise PermissionError.

`require_membership(*, tenant: str, bearer_token: str, user_id: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant` | `str` |  |  |
| `bearer_token` | `str` |  |  |
| `user_id` | `str` |  |  |

## Class `TeamsSessionStoreLike`

The subset of MSTeamsSessionStore (auth.py:102) this feature may call.

``get_or_create`` is read-only and never exchanges (the ``_effective_user_id``
precedent, wrapper.py:345). NEVER call MSTeamsAuthStrategy.ensure_authenticated()
(auth.py:301): it may send a sign-in card as a side effect.

### Method `TeamsSessionStoreLike.get_or_create`

`get_or_create(turn_context: 'TurnContext') -> UserSessionLike`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `turn_context` | `'TurnContext'` |  |  |

Returns: `UserSessionLike`

### Method `TeamsSessionStoreLike.is_expired`

`is_expired(session: UserSessionLike) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session` | `UserSessionLike` |  |  |

Returns: `bool`

## Class `TenantResolution`

Which tenant won, and why -- logged on every fetch.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant` | `str` |  |  |
| `source` | `Literal['aad_map', 'session_aad_map', 'config']` |  |  |

## Class `TenantUnresolved`

No tier yielded a FormDesigner tenant slug -- never guess one.

## Class `UserSessionLike`

The subset of FEAT-729's MSTeamsUserSession (auth.py:45) this feature consumes.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `authenticated` | `bool` |  |
| `nav_session_token` | `str \| None` |  |
| `nav_user_id` | `str \| None` |  |
| `tenant_id` | `str \| None` |  |

## Function `resolve_bearer`

Return the authenticated, unexpired session bearer or ``None``.

`resolve_bearer(session: UserSessionLike | None, *, expired: bool = False) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session` | `UserSessionLike \| None` |  | User session containing the Navigator bearer, when available. |
| `expired` | `bool` | `False` | Whether the caller determined that the session has expired. |

Returns: `str | None` — The Navigator session token, or ``None`` when it is unsafe to use.

## Function `resolve_form_tenant`

Resolve the FormDesigner tenant using the required three-tier precedence.

`resolve_form_tenant(*, asserted_tenant_id: str | None, session_tenant_id: str | None, tenant_map: dict[str, str] | None, config_tenant: str | None) -> TenantResolution`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `asserted_tenant_id` | `str \| None` |  | AAD tenant GUID asserted by the current activity. |
| `session_tenant_id` | `str \| None` |  | AAD tenant GUID cached on the user's session. |
| `tenant_map` | `dict[str, str] \| None` |  | Mapping from AAD tenant GUIDs to FormDesigner tenant slugs. |
| `config_tenant` | `str \| None` |  | Last-resort FormDesigner tenant slug from bot config. |

Returns: `TenantResolution` — The resolved tenant slug and the source tier that supplied it.

Raises:

- `TenantUnresolved` — When no tier yields a slug.
