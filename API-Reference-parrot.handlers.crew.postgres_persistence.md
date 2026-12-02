# parrot.handlers.crew.postgres_persistence

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-server/src/parrot/handlers/crew/postgres_persistence.py)

Durable crew definition rows and deletion tombstones.

## Alias `CREW_DEFINITION_PG_DSN`

Re-exported from [`parrot.conf.CREW_DEFINITION_PG_DSN`](API-Reference-parrot.conf).

## Alias `CrewDefinition`

Re-exported from [`parrot.handlers.crew.models.CrewDefinition`](API-Reference-parrot.handlers.crew.models).

## Class `CrewPostgres`

AsyncDB-backed definitions; errors propagate, None means confirmed absence.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dsn` | `str \| None` | `None` | Optional Postgres DSN, defaulting to application configuration. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `configured` | `bool` | Return whether a Postgres DSN is configured. |

### Method `CrewPostgres.ensure_schema`

Apply fixed DDL idempotently; retry on later calls after failure.

`ensure_schema() -> None`

### Method `CrewPostgres.ping`

Ensure schema then SELECT 1; False on unavailable or missing DSN.

`ping() -> bool`

Returns: `bool`

### Method `CrewPostgres.save_crew`

Upsert by name; explicit saves clear tombstones and update UTC time.

`save_crew(crew: CrewDefinition) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `crew` | `CrewDefinition` |  |  |

Returns: `bool`

### Method `CrewPostgres.create_crew`

Create a crew without replacing a live same-name row.

A new name is inserted and a tombstoned name is explicitly revived; a live row of the same
name leaves storage untouched. A ``crew_id`` collision raises the driver's integrity error.

`create_crew(crew: CrewDefinition) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `crew` | `CrewDefinition` |  | Definition to create. |

Returns: `bool` — ``True`` when created, ``False`` when a live crew already holds the name.

### Method `CrewPostgres.tombstone_identity`

Tombstone a stored row by identity, even when its document cannot be decoded.

`tombstone_identity(tenant: str | None, name: str, crew_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant` | `str \| None` |  | Tenant identifier, defaulting to ``"global"``. |
| `name` | `str` |  | Stored crew name. |
| `crew_id` | `str` |  | Stored crew identifier the caller resolved. |

Returns: `bool` — ``True`` once the tombstone is committed.

Raises:

- `ValueError` — If the row no longer carries the expected identity.

### Method `CrewPostgres.insert_if_absent`

Target name conflict only; preserve timestamps and raise on ID collision.

`insert_if_absent(crew: CrewDefinition) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `crew` | `CrewDefinition` |  |  |

Returns: `bool`

### Method `CrewPostgres.delete_crew`

Atomically create/retain a tombstone, refusing conflicting identities.

`delete_crew(crew: CrewDefinition) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `crew` | `CrewDefinition` |  |  |

Returns: `bool`

### Method `CrewPostgres.load_crew`

Return an active validated model, otherwise None.

`load_crew(name: str, tenant: str | None = None) -> CrewDefinition | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `tenant` | `str \| None` | `None` |  |

Returns: `CrewDefinition | None`

### Method `CrewPostgres.load_crew_by_id`

Return an active validated model for a tenant/ID lookup.

`load_crew_by_id(crew_id: str, tenant: str | None = None) -> CrewDefinition | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `crew_id` | `str` |  |  |
| `tenant` | `str \| None` | `None` |  |

Returns: `CrewDefinition | None`

### Method `CrewPostgres.list_all_crews`

List active tenant/name entries across tenants.

`list_all_crews() -> list[dict[str, str]]`

Returns: `list[dict[str, str]]`

### Method `CrewPostgres.get_all_crews`

Decode active models; log malformed rows and skip them.

`get_all_crews(tenant: str | None = None) -> list[CrewDefinition]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant` | `str \| None` | `None` |  |

Returns: `list[CrewDefinition]`

### Method `CrewPostgres.migration_lock`

Try and release the session advisory lock on the same dedicated connection.

`migration_lock() -> AsyncIterator[bool]`

Returns: `AsyncIterator[bool]`

### Method `CrewPostgres.close`

Per-call connections require no persistent close operation.

`close() -> None`

## Class `CrewStoredRow`

Authoritative identity survives malformed definition deserialization.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant` | `str` |  |  |
| `name` | `str` |  |  |
| `crew_id` | `str` |  |  |
| `definition` | `dict[str, Any] \| str` |  |  |
| `deleted_at` | `datetime \| None` | `None` |  |

## Attribute `MIGRATION_LOCK_KEY`

## Attribute `TABLE`

## Alias `crew_definition_from_dict`

Re-exported from [`parrot.handlers.crew.definition_codec.crew_definition_from_dict`](API-Reference-parrot.handlers.crew.definition_codec).

## Alias `crew_definition_to_document`

Re-exported from [`parrot.handlers.crew.definition_codec.crew_definition_to_document`](API-Reference-parrot.handlers.crew.definition_codec).
