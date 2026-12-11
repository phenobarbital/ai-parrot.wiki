# parrot.knowledge.ontology.sqlite_validation

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/knowledge/ontology/sqlite_validation.py)

Read-only SQLite AST validation for ontology instance queries.

## Alias `QueryValidationError`

Re-exported from [`parrot.knowledge.ontology.exceptions.QueryValidationError`](API-Reference-parrot.knowledge.ontology.exceptions).

## Alias `register_query_validator`

Re-exported from [`parrot.knowledge.ontology.validators.register_query_validator`](API-Reference-parrot.knowledge.ontology.validators).

## Function `validate_sqlite_query`

Return validated query text or raise QueryValidationError; never execute SQL.

`validate_sqlite_query(text: str, max_depth: int | None = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  | SQLite query text to validate. |
| `max_depth` | `int \| None` | `None` | Ignored for user SQL; recursive CTEs are always rejected. |

Returns: `str` — The original query text when it is safe.

Raises:

- `QueryValidationError` — If parsing fails or any statement, table, function, or expression is not allowed.
