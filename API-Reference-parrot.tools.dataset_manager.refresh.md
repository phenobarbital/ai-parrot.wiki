# parrot.tools.dataset_manager.refresh

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/tools/dataset_manager/refresh.py)

Strict dataset refresh contracts for FEAT-1027 (spec §2/§3, module M1).

This module owns the model block of the dataset background-refresh feature:
the manual/interval policy, the trusted fixed recipe, the Python-only
registration config, the safe consumer-facing status and the typed error.
It is a core-only module: it must never import ``DatasetManager``,
``DatasetEntry`` or any server package at runtime (later service code in
this same file imports them under ``TYPE_CHECKING`` only).

Stable error codes recorded here (spec §2, no new public enum):
``refresh_not_configured``, ``refresh_unsupported_source``,
``refresh_scope_required``, ``refresh_recipe_mismatch``,
``refresh_config_conflict``, ``refresh_unavailable``, ``refresh_timeout``,
``refresh_fetch_failed``, ``refresh_invalid_result``,
``refresh_schema_changed``, ``refresh_transform_failed``,
``refresh_unserializable``, ``refresh_in_progress`` and
``refresh_superseded``.

## Alias `AuthorizingDataSource`

Re-exported from [`parrot.tools.dataset_manager.sources.authorizing.AuthorizingDataSource`](API-Reference-parrot.tools.dataset_manager.sources.authorizing).

## Alias `DatasetEntry`

Re-exported from [`parrot.tools.dataset_manager.tool.DatasetEntry`](API-Reference-parrot.tools.dataset_manager.tool).

## Alias `DatasetManager`

Re-exported from [`parrot.tools.dataset_manager.tool.DatasetManager`](API-Reference-parrot.tools.dataset_manager.tool).

## Class `DatasetRefreshConfig`

Python-only refresh registration passed to ``service.bind``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `recipe` | `DatasetRefreshRecipe` |  |  |
| `policy` | `DatasetRefreshPolicy` |  |  |

## Class `DatasetRefreshError`

Typed refresh failure carrying a stable §2 code and sanitized text.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `code` | `str` |  | One of the stable §2 codes (see ``REFRESH_ERROR_CODES``). |
| `message` | `str` |  | Sanitized, credential-free text safe for metadata/logs. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `code` | `str` |  |

## Class `DatasetRefreshPolicy`

Strict manual/interval refresh policy; numeric booleans are invalid.

Bounds (spec §2): interval mode requires ``interval_seconds`` of at
least 30 and at least the timeout; ``timeout_seconds`` is 1-300;
``max_stale_seconds`` is positive and, in interval mode, at least
``interval_seconds + timeout_seconds``. Manual mode forbids an
interval. Extra fields are rejected.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `mode` | `Literal['manual', 'interval']` | `'manual'` |  |
| `interval_seconds` | `int \| None` | `None` |  |
| `max_stale_seconds` | `int` | `900` |  |
| `timeout_seconds` | `int` | `60` |  |
| `on_error` | `Literal['keep_last_good']` | `'keep_last_good'` |  |

## Class `DatasetRefreshRecipe`

Trusted fixed query without execution overrides or embedded credentials.

``scope_id`` and ``source_revision`` are trusted, non-empty identities;
``conditions`` must be JSON values and must not use reserved
execution/credential keys (spec §2, AC2, AC9).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `scope_id` | `str` |  |  |
| `source_revision` | `str` |  |  |
| `sql` | `str \| None` | `None` |  |
| `conditions` | `dict[str, JsonValue]` |  |  |

## Class `DatasetRefreshService`

Application-owned refresh service with fenced version publication.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `redis` | `aioredis.Redis` |  |  |
| `namespace` | `str` |  |  |
| `max_concurrency` | `int` | `4` |  |

### Method `DatasetRefreshService.bind`

Join/register a trusted lazy source, leaving the entry unchanged on failure.

`bind(manager: DatasetManager, name: str, config: DatasetRefreshConfig) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `manager` | `DatasetManager` |  |  |
| `name` | `str` |  |  |
| `config` | `DatasetRefreshConfig` |  |  |

### Method `DatasetRefreshService.unbind`

Fence owner attempts and retire shared records before detaching locally.

`unbind(manager: DatasetManager, name: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `manager` | `DatasetManager` |  |  |
| `name` | `str` |  |  |

### Method `DatasetRefreshService.set_policy`

Atomically revise owner policy and next due time, fencing older work.

`set_policy(manager: DatasetManager, name: str, policy: DatasetRefreshPolicy) -> DatasetRefreshStatus`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `manager` | `DatasetManager` |  |  |
| `name` | `str` |  |  |
| `policy` | `DatasetRefreshPolicy` |  |  |

Returns: `DatasetRefreshStatus`

### Method `DatasetRefreshService.local_snapshot_status`

Describe one process snapshot (or None) without touching the shared store.

The version and success time come from the snapshot the caller actually serves, so a
pinned operation reports its own version's true age; process-local conflict or outage
state is overlaid without leaking details.

`local_snapshot_status(binding: _RefreshBinding, snapshot: Any) -> DatasetRefreshStatus`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `binding` | `_RefreshBinding` |  | The entry's refresh binding (holds the trusted policy). |
| `snapshot` | `Any` |  | The pinned or newest process snapshot, or None when nothing is loaded. |

Returns: `DatasetRefreshStatus` — The safe local status of exactly that snapshot.

### Method `DatasetRefreshService.binding_status`

Read the shared control record of one binding as a safe status.

This is the public remote-read counterpart of :meth:`local_snapshot_status`; on a store
outage it reports the local snapshot's true age, exactly like the private path.

`binding_status(binding: _RefreshBinding) -> DatasetRefreshStatus`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `binding` | `_RefreshBinding` |  | The entry's refresh binding. |

Returns: `DatasetRefreshStatus` — The status described by the shared control record (or the local fallback on outage).

### Method `DatasetRefreshService.adopt`

Load complete newer process snapshots and return names new to this manager.

`adopt(manager: DatasetManager) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `manager` | `DatasetManager` |  |  |

Returns: `list[str]`

### Method `DatasetRefreshService.refresh`

Fetch and publish under a unique lease; retain last good data on failure.

`refresh(manager: DatasetManager, name: str) -> DatasetRefreshStatus`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `manager` | `DatasetManager` |  |  |
| `name` | `str` |  |  |

Returns: `DatasetRefreshStatus`

### Method `DatasetRefreshService.run_due`

Start bounded tracked attempts and return; only cancellation may escape.

`run_due() -> None`

### Method `DatasetRefreshService.close`

Idempotently drain owned work and CPU executor, leaving Redis open.

`close() -> None`

## Class `DatasetRefreshStatus`

Safe refresh metadata for the exact version the consumer sees.

Contains no recipe SQL/conditions, connection strings, credential
values or runtime binding objects (spec §2/§3).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `policy` | `DatasetRefreshPolicy` |  |  |
| `version` | `str \| None` | `None` |  |
| `latest_version` | `str \| None` | `None` |  |
| `last_attempt_at` | `datetime \| None` | `None` |  |
| `last_success_at` | `datetime \| None` | `None` |  |
| `next_attempt_at` | `datetime \| None` | `None` |  |
| `age_seconds` | `float \| None` | `None` |  |
| `freshness` | `Literal['unloaded', 'fresh', 'stale', 'expired']` | `'unloaded'` |  |
| `activity` | `Literal['idle', 'running', 'error']` | `'idle'` |  |
| `error_code` | `str \| None` | `None` |  |
| `last_error` | `str \| None` | `None` |  |

## Attribute `MAX_TIMEOUT_SECONDS`

Type: `int`

## Attribute `MIN_INTERVAL_SECONDS`

Type: `int`

## Attribute `MIN_TIMEOUT_SECONDS`

Type: `int`

## Alias `QuerySlugSource`

Re-exported from [`parrot.tools.dataset_manager.sources.query_slug.QuerySlugSource`](API-Reference-parrot.tools.dataset_manager.sources.query_slug).

## Attribute `REFRESH_ERROR_CODES`

Type: `frozenset[str]`

## Attribute `RESERVED_CONDITION_KEYS`

Type: `frozenset[str]`

## Alias `SQLQuerySource`

Re-exported from [`parrot.tools.dataset_manager.sources.sql.SQLQuerySource`](API-Reference-parrot.tools.dataset_manager.sources.sql).

## Alias `TableSource`

Re-exported from [`parrot.tools.dataset_manager.sources.table.TableSource`](API-Reference-parrot.tools.dataset_manager.sources.table).

## Alias `get_computed_function`

Re-exported from [`parrot.tools.dataset_manager.computed.get_computed_function`](API-Reference-parrot.tools.dataset_manager.computed).
