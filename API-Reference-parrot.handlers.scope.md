# parrot.handlers.scope

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-server/src/parrot/handlers/scope.py)

Neutral request scope seam shared by UI surfaces and Agent Studio (FEAT-605 M1).

## Attribute `EMPTY_SCOPE`

## Attribute `LEGACY_SCOPE_RESOLVER_APP_KEY`

## Class `RequestScope`

Caller identity + host-computed gates for one request.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str \| None` |  |  |
| `tenant` | `str \| None` |  |  |
| `groups` | `frozenset[str]` |  |  |
| `is_superuser` | `bool` | `False` |  |
| `may_author` | `bool` | `True` |  |
| `may_administer` | `bool` | `False` |  |
| `studio_enabled` | `bool` | `True` |  |
| `tenants` | `frozenset[str]` | `frozenset()` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str \| None` |  | Authenticated caller id, or ``None``. |
| `tenant` | `str \| None` |  | The caller's single tenant, or ``None``. |
| `groups` | `frozenset[str]` |  | Opaque group memberships. |
| `is_superuser` | `bool` | `False` | Sees every record of ``tenant`` regardless of visibility. |
| `may_author` | `bool` | `True` | Host gate for authoring operations. Defaults to ``True`` for backward compatibility, which grants authoring to every caller of the scope; a host that installs a ``ScopeResolver`` MUST set it explicitly (the metric, surface and studio write lanes trust it as-is). |
| `may_administer` | `bool` | `False` | Host gate granting tenant-wide administration. |
| `studio_enabled` | `bool` | `True` | Host gate for the Agent Studio surface. |
| `tenants` | `frozenset[str]` | `frozenset()` | Non-empty tenant memberships for opt-in reads; always includes a non-empty tenant. Writes and partitions continue to use tenant. |

## Attribute `SCOPE_RESOLVER_APP_KEY`

## Class `ScopeResolver`

Host-pluggable resolver installed at ``app["scope_resolver"]``.

### Method `ScopeResolver.resolve`

Resolve the caller's scope for this request.

`resolve(request: web.Request) -> RequestScope`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |

Returns: `RequestScope`

## Class `SessionScopeResolver`

Default resolver: reads the navigator-auth session.

Resolves ``tenant`` from ``session[AUTH_SESSION_OBJECT]["programs"]``
ONLY when that list has exactly one entry — never ``programs[0]`` for a
multi-program session. All non-empty string programs populate ``tenants``;
the single-tenant computation and early returns retain their existing
behavior. Every value read from the session ``Mapping`` is type-checked,
never truth-checked.

### Method `SessionScopeResolver.resolve`

Resolve the caller's scope from the navigator-auth session.

`resolve(request: web.Request) -> RequestScope`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  | The incoming aiohttp request. |

Returns: `RequestScope` — class:`RequestScope`; owner-only (no tenant) on any failure.

## Attribute `VISIBILITY_LEVELS`

Type: `frozenset[str]`

## Attribute `VisibilityLevel`

## Function `get_scope_resolver`

``app["scope_resolver"]`` → ``app["ui_surfaces_scope_resolver"]`` → module default.

`get_scope_resolver(app: Any) -> ScopeResolver`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `Any` |  |  |

Returns: `ScopeResolver`

## Function `has_installed_resolver`

True when the host installed a resolver under either key ("opted-in host").

`has_installed_resolver(app: Any) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `Any` |  |  |

Returns: `bool`

## Function `normalize_visibility`

Return ``value`` (str or enum with ``.value``) as a known visibility level; else ``"private"``.

`normalize_visibility(value: Any) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `Any` |  |  |

Returns: `str`

## Function `resolve_request_tenant`

Return the server-resolved tenant for ``request``, never client input.

`resolve_request_tenant(app: Any, request: web.Request) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `Any` |  |  |
| `request` | `web.Request` |  |  |

Returns: `str | None` — The installed resolver's :attr:`RequestScope.tenant`, or ``None`` when no resolver is installed, the resolver reports no tenant (``None`` or an empty string), or the resolver fails unexpectedly. ``None`` means the global skill view.

Raises:

- `web.HTTPException` — Re-raised unchanged when the resolver denies the
request (for example ``HTTPUnauthorized`` / ``HTTPForbidden``), so a
denied request never proceeds with the global skill view.

## Function `scope_grants`

Pure grant rule; ignores ownership.

Returns ``False`` when either tenant is ``None`` or they differ; otherwise
``True`` for superuser/administrator, ``tenant`` visibility, or ``groups``
visibility with intersecting groups.

`scope_grants(*, tenant: str | None, visibility: str, allowed_groups: Iterable[str], scope: RequestScope) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant` | `str \| None` |  |  |
| `visibility` | `str` |  |  |
| `allowed_groups` | `Iterable[str]` |  |  |
| `scope` | `RequestScope` |  |  |

Returns: `bool`

## Function `scope_grants_read`

Pure multi-tenant READ grant rule; ignore ownership, never authorize writes.

Deny None and tenants outside scope.tenants before checking privileges.
Within the set, superusers bypass visibility; administrators bypass it
only for scope.tenant. Otherwise grant tenant visibility or groups
visibility with an intersection. Private and unknown levels deny.

`scope_grants_read(*, tenant: str | None, visibility: str, allowed_groups: Iterable[str], scope: RequestScope) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant` | `str \| None` |  |  |
| `visibility` | `str` |  |  |
| `allowed_groups` | `Iterable[str]` |  |  |
| `scope` | `RequestScope` |  |  |

Returns: `bool`
