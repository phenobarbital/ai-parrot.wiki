# parrot.knowledge.ontology.validators

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/knowledge/ontology/validators.py)

AQL security validation for LLM-generated queries.

Ensures that dynamic AQL from the intent resolver is read-only,
depth-limited, and does not access system collections or execute JavaScript.

## Alias `AQLValidationError`

Re-exported from [`parrot.knowledge.ontology.exceptions.AQLValidationError`](API-Reference-parrot.knowledge.ontology.exceptions).

## Alias `QueryValidationError`

Re-exported from [`parrot.knowledge.ontology.exceptions.QueryValidationError`](API-Reference-parrot.knowledge.ontology.exceptions).

## Function `register_query_validator`

Register a dynamic-query validator for a query dialect.

`register_query_validator(dialect: str, validator: Callable[[str, int | None], Awaitable[str]]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dialect` | `str` |  | Query dialect name. |
| `validator` | `Callable[[str, int \| None], Awaitable[str]]` |  | Async function that validates query text and returns it. |

## Function `validate_aql`

Validate LLM-generated AQL for safety.

Checks (in order):
    1. No mutation keywords (INSERT, UPDATE, REMOVE, REPLACE, UPSERT).
    2. No system collection access (_system, _graphs, _modules, etc.).
    3. No inline JavaScript execution (APPLY, CALL, V8).
    4. Traversal depth does not exceed ``max_depth``.

`validate_aql(aql: str, max_depth: int | None = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `aql` | `str` |  | The AQL query string to validate. |
| `max_depth` | `int \| None` | `None` | Maximum allowed traversal depth. If None, uses ``ONTOLOGY_MAX_TRAVERSAL_DEPTH`` from conf. |

Returns: `str` — The validated AQL string (unchanged).

Raises:

- `AQLValidationError` — If any safety check fails, with a message
indicating which check was violated.

## Function `validate_query`

Validate dynamic query text using its registered dialect validator.

`validate_query(dialect: str, text: str, max_depth: int | None = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dialect` | `str` |  | Query dialect name. |
| `text` | `str` |  | Dynamic query text to validate. |
| `max_depth` | `int \| None` | `None` | Optional maximum traversal depth. |

Returns: `str` — The validated query text.

Raises:

- `QueryValidationError` — If no validator is registered for ``dialect``.
