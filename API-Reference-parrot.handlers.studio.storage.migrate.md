# parrot.handlers.studio.storage.migrate

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-server/src/parrot/handlers/studio/storage/migrate.py)

Studio schema migrations: file format, checksum and listing (spec §2.12). Never imported at startup.

## Attribute `LEDGER_MARKER`

Type: `str`

## Class `LedgerState`

What the (read-only) probe found: ledger presence, applied versions and server version.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `present` | `bool` |  |  |
| `applied` | `dict[int, str]` |  |  |
| `server_version_num` | `int` |  |  |
| `skills_name_unique_index` | `bool` | `False` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `present` | `bool` |  |  |
| `applied` | `dict[int, str]` |  |  |
| `server_version_num` | `int` |  |  |
| `skills_name_unique_index` | `bool` | `False` |  |

### Method `LedgerState.complete_for`

True iff the ledger is present and every version 1..required is there with the manifest checksum.

`complete_for(required: int, manifest: Mapping[int, str]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `required` | `int` |  |  |
| `manifest` | `Mapping[int, str]` |  |  |

Returns: `bool`

### Method `LedgerState.problems`

Human-readable problems: 'server < 14', 'missing N', 'drift N', 'unknown N'.

`problems(required: int, manifest: Mapping[int, str]) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `required` | `int` |  |  |
| `manifest` | `Mapping[int, str]` |  |  |

Returns: `list[str]`

### Method `LedgerState.warnings`

Non-fatal findings (do not affect ``complete_for``).

`warnings() -> list[str]`

Returns: `list[str]`

## Attribute `MANIFEST_NAME`

Type: `str`

## Attribute `MIGRATIONS_PACKAGE`

Type: `str`

## Attribute `STUDIO_MIGRATION_LOCK_KEY`

Type: `int`

## Attribute `STUDIO_MIN_SERVER_VERSION_NUM`

Type: `int`

## Attribute `STUDIO_SCHEMA_REQUIRED`

Type: `int`

## Class `StudioMigration`

One migration file: body, trailer and the body's sha256.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `version` | `int` |  |  |
| `name` | `str` |  |  |
| `body` | `bytes` |  |  |
| `trailer` | `bytes` |  |  |
| `checksum` | `str` |  |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `version` | `int` |  |  |
| `name` | `str` |  |  |
| `body` | `bytes` |  |  |
| `trailer` | `bytes` |  |  |
| `checksum` | `str` |  |  |

## Function `apply_studio_migrations`

Per pending file: studio_transaction → body (advisory lock first) → re-read ledger → skip if
recorded → trailer → commit. Returns versions applied (or pending, when ``dry_run``). Never called at startup.

`apply_studio_migrations(pool: Any, *, dry_run: bool = False) -> list[int]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pool` | `Any` |  |  |
| `dry_run` | `bool` | `False` |  |

Returns: `list[int]`

## Function `body_checksum`

sha256 hex of the body of a migration file (the trailer is not hashed).

`body_checksum(raw: bytes) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `raw` | `bytes` |  |  |

Returns: `str`

## Function `list_migrations`

Package data via importlib.resources, sorted; validated against MANIFEST.json.

`list_migrations() -> list[StudioMigration]`

Returns: `list[StudioMigration]`

## Attribute `logger`

## Function `main`

CLI: --dsn, --dry-run, --verify, --print, --stamp.

`main(argv: list[str] | None = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `list[str] \| None` | `None` |  |

Returns: `int`

## Function `read_ledger`

SHOW server_version_num; to_regclass(...); SELECT version, checksum ... Never DDL.

`read_ledger(conn: Any) -> LedgerState`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `conn` | `Any` |  |  |

Returns: `LedgerState`

## Function `split_body`

Split a file into (body, trailer).

Body = bytes up to and including the LF before the marker line. Raises ``ValueError``
when the marker line is absent, repeated, or the file starts with it.

`split_body(raw: bytes) -> tuple[bytes, bytes]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `raw` | `bytes` |  |  |

Returns: `tuple[bytes, bytes]`

## Function `stamp_migrations`

Release tooling: rewrite every trailer hex and MANIFEST.json from the bodies (repository only).

`stamp_migrations(directory: Path | None = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `directory` | `Path \| None` | `None` |  |
