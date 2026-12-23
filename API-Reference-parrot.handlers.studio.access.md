# parrot.handlers.studio.access

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-server/src/parrot/handlers/studio/access.py)

Agent Studio access service (FEAT-605 M2): one rule for every Studio record.

## Attribute `RESERVED_KEYS`

Type: `frozenset[str]`

## Alias `RequestScope`

Re-exported from [`parrot.handlers.scope.RequestScope`](API-Reference-parrot.handlers.scope).

## Class `StudioAccess`

Access decisions for one request's scope (spec §2 "Access rule").

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scope` | `RequestScope` |  |  |
| `opted_in` | `bool` |  |  |
| `app` | `Any` | `None` |  |

### Method `StudioAccess.can_see`

Not opted in: always; else owns ∪ administers ∪ grants (tenant-bound).

`can_see(r: StudioVisibilityRecord) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `r` | `StudioVisibilityRecord` |  |  |

Returns: `bool`

### Method `StudioAccess.can_manage`

Not opted in: FEAT-467 ``_require_owner``; else owns ∪ administers.

`can_manage(r: StudioVisibilityRecord) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `r` | `StudioVisibilityRecord` |  |  |

Returns: `bool`

### Method `StudioAccess.access_tag`

``global`` | ``owner`` | ``admin`` | ``tenant`` | ``groups``.

`access_tag(r: StudioVisibilityRecord) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `r` | `StudioVisibilityRecord` |  |  |

Returns: `str`

### Method `StudioAccess.visibility_fields`

tenant, owner, visibility, allowed_groups, access, can_manage (C14, AC10).

`visibility_fields(r: StudioVisibilityRecord) -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `r` | `StudioVisibilityRecord` |  |  |

Returns: `dict`

### Method `StudioAccess.agent_ref`

Build the agent reference bound into ``studio_scope``.

`agent_ref(r: StudioVisibilityRecord) -> StudioAgentRef`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `r` | `StudioVisibilityRecord` |  |  |

Returns: `StudioAgentRef`

### Method `StudioAccess.reject_reserved_keys`

Return the first reserved key present (⇒ 400 reserved_config_key), else None.

`reject_reserved_keys(payload: Mapping[str, Any]) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `payload` | `Mapping[str, Any]` |  |  |

Returns: `str | None`

### Method `StudioAccess.stamp`

Server-owned owner/tenant/visibility/allowed_groups for a store write (AC8).

`stamp(*, visibility: str, allowed_groups: list[str]) -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `visibility` | `str` |  |  |
| `allowed_groups` | `list[str]` |  |  |

Returns: `dict`

Raises:

- `ValueError` — ``scope.user_id`` is empty (never stamp an ownerless row).

### Method `StudioAccess.validate_visibility`

Return ``tenant_required`` | ``groups_required`` | ``groups_not_allowed``, or None.

`validate_visibility(*, visibility: str, allowed_groups: list[str]) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `visibility` | `str` |  |  |
| `allowed_groups` | `list[str]` |  |  |

Returns: `str | None`

### Method `StudioAccess.agent`

Tenant path: store row (scope.tenant, name). Legacy path: FEAT-467 lookup (DB row, then registry).

`agent(name: str) -> StudioVisibilityRecord | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |

Returns: `StudioVisibilityRecord | None`

### Method `StudioAccess.draft`

Tenant path: draft row (scope.tenant, name). Legacy path: ``StudioDraft`` row.

`draft(name: str) -> StudioVisibilityRecord | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |

Returns: `StudioVisibilityRecord | None`

### Method `StudioAccess.skill`

Tenant path: skill row by id. Legacy path: ``SkillCatalogEntry`` row.

`skill(skill_id: str) -> StudioVisibilityRecord | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `skill_id` | `str` |  |  |

Returns: `StudioVisibilityRecord | None`

## Class `StudioAgentRef`

Satisfies FEAT-622 ``AgentScopeView``.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_id` | `str \| None` |  |  |
| `name` | `str` |  |  |
| `owner` | `str \| None` |  |  |
| `tenant` | `str \| None` |  |  |
| `visibility` | `VisibilityLevel` |  |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_id` | `str \| None` |  |  |
| `name` | `str` |  |  |
| `owner` | `str \| None` |  |  |
| `tenant` | `str \| None` |  |  |
| `visibility` | `VisibilityLevel` |  |  |

## Class `StudioTenantRequired`

Opted in and ``scope.tenant is None`` (handlers: empty list / 404 / 422 ``tenant_required``).

## Class `StudioToolScope`

Satisfies FEAT-622 ``ToolScopeView`` — value of ``RequestContext.kwargs['studio_scope']``.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `caller` | `RequestScope` |  |  |
| `agent` | `StudioAgentRef \| None` |  |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `caller` | `RequestScope` |  |  |
| `agent` | `StudioAgentRef \| None` |  |  |

## Class `StudioVisibilityRecord`

Storage-neutral view of the fields the access rule needs.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `Literal['agent', 'draft', 'skill']` |  |  |
| `key` | `str` |  |  |
| `name` | `str` |  |  |
| `owner` | `str \| None` |  |  |
| `tenant` | `str \| None` |  |  |
| `visibility` | `VisibilityLevel` |  |  |
| `allowed_groups` | `tuple[str, ...]` |  |  |
| `source` | `Literal['store', 'legacy']` |  |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `Literal['agent', 'draft', 'skill']` |  |  |
| `key` | `str` |  |  |
| `name` | `str` |  |  |
| `owner` | `str \| None` |  |  |
| `tenant` | `str \| None` |  |  |
| `visibility` | `VisibilityLevel` |  |  |
| `allowed_groups` | `tuple[str, ...]` |  |  |
| `source` | `Literal['store', 'legacy']` |  |  |

## Alias `VisibilityLevel`

Re-exported from [`parrot.handlers.scope.VisibilityLevel`](API-Reference-parrot.handlers.scope).

## Function `bot_agent_ref`

The :class:`StudioAgentRef` of a Studio-built bot (``bot._studio_key``), or ``None`` for any other bot.

`bot_agent_ref(bot: Any) -> StudioAgentRef | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `bot` | `Any` |  |  |

Returns: `StudioAgentRef | None`

## Function `build_tool_scope`

The one builder for ``studio_scope`` (name frozen for FEAT-622, X11).

`build_tool_scope(scope: RequestScope, agent: StudioAgentRef | None = None) -> StudioToolScope`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scope` | `RequestScope` |  |  |
| `agent` | `StudioAgentRef \| None` | `None` |  |

Returns: `StudioToolScope`

## Attribute `logger`

## Alias `normalize_visibility`

Re-exported from [`parrot.handlers.scope.normalize_visibility`](API-Reference-parrot.handlers.scope).

## Alias `scope_grants`

Re-exported from [`parrot.handlers.scope.scope_grants`](API-Reference-parrot.handlers.scope).

## Function `studio_scope_kwargs`

``{"studio_scope": …}`` for ``chatbot.session(...)`` when the host installed a scope resolver; ``{}`` otherwise.

The scope is the caller's, with the Studio agent reference of ``chatbot`` (``None`` for a non-Studio bot). With no
resolver nothing is bound, so a tenant-bound tool refuses ``no_scope`` (FEAT-622 M5).

`studio_scope_kwargs(app: Any, request: web.Request, chatbot: Any) -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `Any` |  |  |
| `request` | `web.Request` |  |  |
| `chatbot` | `Any` |  |  |

Returns: `dict`
