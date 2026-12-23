# parrot_formdesigner.services._db_utils

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/parrot-formdesigner/src/parrot_formdesigner/services/_db_utils.py)

Shared database utilities for parrot-formdesigner services.

## Function `is_undefined_table`

True when ``exc`` is a Postgres undefined-table error (driver-agnostic, FEAT-731).

Mirrors :func:`is_unique_violation`: matches the asyncpg ``UndefinedTableError``
type name, SQLSTATE ``42P01``, or the ``relation ... does not exist`` message.

`is_undefined_table(exc: Exception) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `exc` | `Exception` |  |  |

Returns: `bool`

## Function `is_unique_violation`

Return True when ``exc`` is a Postgres UNIQUE constraint violation.

Works for asyncpg (``UniqueViolationError``), psycopg2/3, and drivers
that wrap the original error — without importing driver-specific types.

`is_unique_violation(exc: Exception) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `exc` | `Exception` |  |  |

Returns: `bool`
