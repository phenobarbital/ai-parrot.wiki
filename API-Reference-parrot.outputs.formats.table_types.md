# parrot.outputs.formats.table_types

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/outputs/formats/table_types.py)

FEAT-218: Deterministic dtype→vocabulary map + canonical value serialization.

Provides two pure functions that the ``StructuredTableRenderer`` uses to build
the deterministic half of the structured-table schema:

- :func:`base_column_types` — maps ``DatasetManager.categorize_columns`` output
  onto the FEAT-218 storage vocabulary.
- :func:`canonical_records` — serializes DataFrame rows to plain dicts with
  type-safe, JSON-boundary-safe values (ISO-8601 UTC datetimes, big-ints-as-strings,
  NaN/None → None).

Neither function performs I/O or LLM calls; both are fully deterministic and
independently unit-testable.

## Alias `DatasetManager`

Re-exported from [`parrot.tools.dataset_manager.tool.DatasetManager`](API-Reference-parrot.tools.dataset_manager.tool).

## Function `base_column_types`

Map DataFrame column dtypes to the FEAT-218 storage vocabulary.

Calls :meth:`DatasetManager.categorize_columns` (read-only) and maps its
coarse categories to the compact storage vocabulary used by
:class:`~parrot.models.outputs.TableColumn`:

- ``integer`` → ``"integer"``
- ``float`` → ``"number"``
- ``datetime`` → ``"datetime"``
- ``boolean`` → ``"boolean"``
- ``categorical`` / ``categorical_text`` / ``text`` → ``"string"``
- anything else → ``"any"``

`base_column_types(df: pd.DataFrame) -> dict[str, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `df` | `pd.DataFrame` |  | Source DataFrame.  The function is read-only — it never mutates the DataFrame or its columns. |

Returns: `dict[str, str]` — A ``{column_name: storage_type}`` dict with one entry per column.

## Function `canonical_records`

Serialize DataFrame rows to canonical, JSON-boundary-safe dicts.

Applies ``row_limit`` truncation and serializes cell values so that the
resulting list can be safely round-tripped through JSON without precision
loss or type ambiguity:

- **datetime / Timestamp** → ISO-8601 UTC string (``"2026-01-01T00:00:00Z"``).
- **integer > 2^53** → ``str`` (avoids IEEE-754 precision loss in JSON).
- **NaN / pd.NaT / None** → Python ``None`` (serializes as JSON ``null``).
- **All other scalar types** → passed through as-is (int, float, bool, str).

`canonical_records(df: pd.DataFrame, row_limit: int = 1000) -> tuple[list[dict], int, bool]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `df` | `pd.DataFrame` |  | Source DataFrame.  The function is read-only. |
| `row_limit` | `int` | `1000` | Maximum number of rows to include in the output list. Defaults to 1000. |

Returns: `tuple[list[dict], int, bool]` — A three-tuple ``(rows, total_rows, truncated)`` where: - ``rows`` is a ``list[dict]`` of at most ``row_limit`` records. - ``total_rows`` is the original row count of ``df`` (before capping). - ``truncated`` is ``True`` when ``len(df) > row_limit``.
