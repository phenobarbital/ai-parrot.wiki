# parrot.memory.dream.scope

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/memory/dream/scope.py)

Brain scope — map a (tenant, agent) pair to a contained brain directory (FEAT-889 M1).

A brain is scoped by the server-resolved tenant of the request and the agent. Each scope lives
under ``<brain_root>/tenants/<tenant_id>/`` (``wiki.db`` + ``dream_state.json``). The set of
directories under ``tenants/`` is the set of known scopes, so it survives a restart with no
registry file. A FEAT-390 ``wiki.db`` directly under ``brain_root`` is legacy: detected, never
read or written.

## Class `BrainRegistry`

Resolves and caches one ``BrainStore`` per tenant for a single agent.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `brain_root` | `Path` |  |  |
| `agent_id` | `str` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `brain_root` |  | The agent's brain root directory. |
| `agent_id` |  | The owning agent. |

### Method `BrainRegistry.get`

Return the scope's store, creating its directory on first use.

`get(tenant_id: str) -> BrainStore`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str` |  |  |

Returns: `BrainStore`

Raises:

- `ValueError` — For an unsafe, reserved or escaping tenant id (no directory is created).

### Method `BrainRegistry.find`

Return the scope's store, or ``None`` when the scope does not exist. Creates nothing.

`find(tenant_id: str) -> BrainStore | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str` |  |  |

Returns: `BrainStore | None`

Raises:

- `ValueError` — For an unsafe, reserved or escaping tenant id.

### Method `BrainRegistry.known_tenants`

Tenant ids with a directory under ``brain_root/tenants``, sorted.

`known_tenants() -> list[str]`

Returns: `list[str]`

## Class `BrainScope`

Identity of one brain: the request tenant and the agent.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str` |  |  |
| `agent_id` | `str` |  |  |

## Alias `BrainStore`

Re-exported from [`parrot.memory.dream.brain.BrainStore`](API-Reference-parrot.memory.dream.brain).

## Attribute `LOCK_FILENAME`

Type: `Final[str]`

## Attribute `STATE_FILENAME`

Type: `Final[str]`

## Attribute `TENANTS_DIRNAME`

Type: `Final[str]`

## Attribute `WIKI_FILENAME`

Type: `Final[str]`

## Function `has_legacy_brain`

True when a FEAT-390 un-scoped ``wiki.db`` sits directly under ``brain_root``.

`has_legacy_brain(brain_root: Path) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `brain_root` | `Path` |  |  |

Returns: `bool`

## Attribute `logger`

## Function `scope_dir`

Return ``brain_root/tenants/<tenant_id>``, contained in ``brain_root``. Creates nothing.

`scope_dir(brain_root: Path, tenant_id: str) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `brain_root` | `Path` |  |  |
| `tenant_id` | `str` |  |  |

Returns: `Path`

Raises:

- `ValueError` — If tenant_id is unsafe or reserved, or the path escapes brain_root.

## Alias `secure_path`

Re-exported from [`parrot.utils.paths.secure_path`](API-Reference-parrot.utils.paths).
