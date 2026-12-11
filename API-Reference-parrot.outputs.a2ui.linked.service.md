# parrot.outputs.a2ui.linked.service

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/outputs/a2ui/linked/service.py)

LinkedSurfaceService — the ONE persistence/refresh entry point for linked surfaces (FEAT-598 S1/S2/S11).

Every save path (REST pin/save, PublishSurfaceTool, InfographicAuthoringMixin.publish_surface) and the refresh
lane delegate here. Unlike RecipeRunner (fail-open on a falsy pctx), this service FAILS CLOSED: a linked
envelope is never validated, snapshotted or refreshed without a configured data-plane guard. Note: the guard
itself fails open when navigator-auth is not installed (DataPlanePolicyGuard.authorize_source) — deployments
exposing linked surfaces must ship navigator-auth.

## Alias `AuthorizationRequired`

Re-exported from [`parrot.auth.exceptions.AuthorizationRequired`](API-Reference-parrot.auth.exceptions).

## Alias `CreateSurface`

Re-exported from [`parrot.outputs.a2ui.models.CreateSurface`](API-Reference-parrot.outputs.a2ui.models).

## Alias `DerivedDataSource`

Re-exported from [`parrot.outputs.a2ui.linked.models.DerivedDataSource`](API-Reference-parrot.outputs.a2ui.linked.models).

## Alias `ExecutionOutcome`

Re-exported from [`parrot.outputs.a2ui.linked.executor.ExecutionOutcome`](API-Reference-parrot.outputs.a2ui.linked.executor).

## Alias `HostDataSource`

Re-exported from [`parrot.outputs.a2ui.linked.models.HostDataSource`](API-Reference-parrot.outputs.a2ui.linked.models).

## Alias `LinkedDataSource`

Re-exported from [`parrot.outputs.a2ui.linked.models.LinkedDataSource`](API-Reference-parrot.outputs.a2ui.linked.models).

## Class `LinkedGuardRequired`

A linked envelope reached persistence/refresh with no data-plane guard configured (→ HTTP 403).

## Alias `LinkedSource`

Re-exported from [`parrot.outputs.a2ui.linked.models.LinkedSource`](API-Reference-parrot.outputs.a2ui.linked.models).

## Alias `LinkedSources`

Re-exported from [`parrot.outputs.a2ui.linked.models.LinkedSources`](API-Reference-parrot.outputs.a2ui.linked.models).

## Class `LinkedSurfaceService`

Validate, snapshot and refresh linked surfaces with owner context and a mandatory guard (spec §3 M5).

Owner authorization gates every ``(tenant, slug)`` descriptor as an opaque data-plane source: resource
identity is ``source_type="query_slug"``, ``source_id=f"{tenant or 'public'}:{slug}"`` (PBAC policies key
on ``query_slug:<tenant|public>:<slug>`` under the existing ``source:read`` gate — confirmed by the owner,
see TASK-3781's Codebase Contract; not ``dataset:<slug>``, no new ``slug:execute`` action).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `guard` | `Any \| None` |  |  |
| `max_fetch_rows` | `int` | `5000` |  |
| `max_snapshot_rows` | `int` | `500` |  |

### Method `LinkedSurfaceService.validate_for_persistence`

No-op for baked envelopes (AC11); for linked ones: TOOL-origin validation + guard + owner check (AC14).

Static sources (host-served, and every source depending on one) are never authorized or executed: each
needs a snapshot to be pinned. ``recipe_backed`` surfaces refuse host sources outright (FEAT-972).

`validate_for_persistence(envelope: CreateSurface, *, owner_pctx: 'PermissionContext', recipe_backed: bool = False) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `envelope` | `CreateSurface` |  |  |
| `owner_pctx` | `'PermissionContext'` |  |  |
| `recipe_backed` | `bool` | `False` |  |

### Method `LinkedSurfaceService.ensure_snapshot`

Execute once (owner ctx) when any target lacks rows/snapshot_at; raise SnapshotError on any failure.

`ensure_snapshot(envelope: dict[str, Any], *, owner_pctx: 'PermissionContext') -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `envelope` | `dict[str, Any]` |  |  |
| `owner_pctx` | `'PermissionContext'` |  |  |

Returns: `dict[str, Any]`

### Method `LinkedSurfaceService.refresh`

Re-authorise, execute with overrides, patch successful sources; never persists (S11).

`refresh(envelope: dict[str, Any], *, params: Mapping[str, Any], owner_pctx: 'PermissionContext') -> RefreshOutcome`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `envelope` | `dict[str, Any]` |  |  |
| `params` | `Mapping[str, Any]` |  |  |
| `owner_pctx` | `'PermissionContext'` |  |  |

Returns: `RefreshOutcome`

### Method `LinkedSurfaceService.fetch_source`

Fetch one guarded source with optional Python transformation without persisting it.

``params`` are placeholder overrides only. Conditions are rebuilt from the persisted descriptor by
``execute_sources``; locked and undeclared names are ignored and reported as warnings.

`fetch_source(envelope: dict[str, Any], key: str, *, params: Mapping[str, Any], pctx: 'PermissionContext') -> SourceFetchOutcome`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `envelope` | `dict[str, Any]` |  |  |
| `key` | `str` |  |  |
| `params` | `Mapping[str, Any]` |  |  |
| `pctx` | `'PermissionContext'` |  |  |

Returns: `SourceFetchOutcome`

Raises:

- `LinkedGuardRequired` — No data-plane guard is configured.
- `AuthorizationRequired` — ``pctx`` cannot read the requested source.

## Alias `PermissionContext`

Re-exported from [`parrot.auth.permission.PermissionContext`](API-Reference-parrot.auth.permission).

## Class `RefreshOutcome`

Result of LinkedSurfaceService.refresh — the caller persists `envelope` conditionally (S11).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `envelope` | `dict[str, Any]` |  |  |
| `snapshot_at` | `datetime \| None` | `None` |  |
| `warnings` | `list[str]` |  |  |
| `error_status` | `int \| None` | `None` |  |
| `error_code` | `str \| None` | `None` |  |

## Class `SnapshotError`

Save-time snapshot failed; nothing may be persisted. Carries the HTTP status + stable code.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `status` | `int` |  |  |
| `code` | `str` |  |  |

## Class `SourceFetchOutcome`

Result of LinkedSurfaceService.fetch_source — one source, never persisted (FEAT-636 S1).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `key` | `str` |  |  |
| `rows` | `list[dict[str, Any]]` |  |  |
| `truncated` | `bool` | `False` |  |
| `snapshot_at` | `datetime \| None` | `None` |  |
| `warnings` | `list[str]` |  |  |
| `error_status` | `int \| None` | `None` |  |
| `error_code` | `str \| None` | `None` |  |

## Alias `has_data_sources`

Re-exported from [`parrot.outputs.a2ui.linked.has_data_sources`](API-Reference-parrot.outputs.a2ui.linked).
