# parrot.handlers.toolkit_persistence

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-server/src/parrot/handlers/toolkit_persistence.py)

Per-user toolkit overrides (FEAT-593) — DocumentDB ``user_toolkit_configs``.

## Attribute `COLLECTION`

Type: `str`

## Alias `DocumentDb`

Re-exported from [`parrot.interfaces.documentdb.DocumentDb`](API-Reference-parrot.interfaces.documentdb).

## Class `ToolkitConfigService`

CRUD over ``user_toolkit_configs`` keyed ``(user_id, agent_id, slug)``.

### Method `ToolkitConfigService.save`

Upsert an override using its user, agent, and toolkit slug.

`save(override: UserToolkitOverride) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `override` | `UserToolkitOverride` |  |  |

### Method `ToolkitConfigService.load`

Load valid overrides belonging to one user and agent.

`load(user_id: str, agent_id: str) -> list[UserToolkitOverride]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `str` |  |  |

Returns: `list[UserToolkitOverride]`

### Method `ToolkitConfigService.remove`

Delete an override and report whether it existed.

`remove(user_id: str, agent_id: str, slug: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `str` |  |  |
| `slug` | `str` |  |  |

Returns: `bool`

### Method `ToolkitConfigService.purge_agent`

Delete every user's override documents for ``agent_ref`` and return them (spec §2.5c clean-up).

`purge_agent(agent_ref: str) -> list[UserToolkitOverride]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_ref` | `str` |  |  |

Returns: `list[UserToolkitOverride]`

### Method `ToolkitConfigService.revision`

Return the latest override timestamp, or an empty string when none exist.

`revision(user_id: str, agent_id: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `str` |  |  |

Returns: `str`

## Class `UserToolkitOverride`

One user's override of one toolkit on one agent (non-secret params + vault refs).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `str` |  |  |
| `slug` | `str` |  |  |
| `params` | `dict[str, Any]` |  |  |
| `secret_refs` | `dict[str, str]` |  |  |
| `updated_at` | `str` |  |  |

## Attribute `logger`

## Function `set_toolkit_override_store`

Register the Postgres store (``TOOLKIT_OVERRIDES_STORE=postgres``); ``None`` restores DocumentDB.

`set_toolkit_override_store(store: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `Any` |  |  |
