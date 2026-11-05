# parrot.handlers.studio.storage.overrides_store

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot-server/src/parrot/handlers/studio/storage/overrides_store.py)

Per-user toolkit overrides in Postgres (spec §2.10, M12): ``TOOLKIT_OVERRIDES_STORE=postgres``.

## Class `PgToolkitOverrideStore`

``ToolkitConfigService`` methods over the host pool; ``agent_id`` is the ``agent_ref`` column (X3/X17).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pool` | `Any` |  |  |

### Method `PgToolkitOverrideStore.save`

Upsert one override keyed ``(user_id, agent_ref, slug)``.

`save(override: UserToolkitOverride) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `override` | `UserToolkitOverride` |  |  |

### Method `PgToolkitOverrideStore.load`

Every override of one user on one agent reference.

`load(user_id: str, agent_id: str) -> list[UserToolkitOverride]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `str` |  |  |

Returns: `list[UserToolkitOverride]`

### Method `PgToolkitOverrideStore.remove`

Delete an override; ``True`` when it existed.

`remove(user_id: str, agent_id: str, slug: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `str` |  |  |
| `slug` | `str` |  |  |

Returns: `bool`

### Method `PgToolkitOverrideStore.purge_agent`

Delete every user's override for ``agent_ref`` in one statement and return them (spec §2.5c clean-up).

`purge_agent(agent_ref: str) -> list[UserToolkitOverride]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_ref` | `str` |  |  |

Returns: `list[UserToolkitOverride]`

### Method `PgToolkitOverrideStore.revision`

Latest override timestamp, or an empty string when none exist.

`revision(user_id: str, agent_id: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `str` |  |  |

Returns: `str`

## Alias `UserToolkitOverride`

Re-exported from [`parrot.handlers.toolkit_persistence.UserToolkitOverride`](API-Reference-parrot.handlers.toolkit_persistence).

## Function `get_override_store`

A new store over ``pool``, registered with ``ToolkitConfigService`` (one per app).

`get_override_store(pool: Any) -> PgToolkitOverrideStore`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pool` | `Any` |  |  |

Returns: `PgToolkitOverrideStore`

## Attribute `logger`

## Function `register_override_store`

Called by the server at startup when TOOLKIT_OVERRIDES_STORE=postgres; read by ``ToolkitConfigService``.

`register_override_store(store: 'PgToolkitOverrideStore | None') -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `'PgToolkitOverrideStore \| None'` |  |  |

## Function `release_override_store`

Unregister ``store`` from ``ToolkitConfigService``, but only while it is still the registered one.

`release_override_store(store: 'PgToolkitOverrideStore | None') -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `'PgToolkitOverrideStore \| None'` |  |  |

## Alias `set_toolkit_override_store`

Re-exported from [`parrot.handlers.toolkit_persistence.set_toolkit_override_store`](API-Reference-parrot.handlers.toolkit_persistence).
