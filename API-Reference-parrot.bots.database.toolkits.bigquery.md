# parrot.bots.database.toolkits.bigquery

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/bots/database/toolkits/bigquery.py)

BigQueryToolkit — BigQuery-specific overrides of ``SQLToolkit``.

Provides BigQuery-specific schema introspection via
``INFORMATION_SCHEMA.TABLES``/``COLUMNS``, dry-run cost estimation for
EXPLAIN, and support for project/dataset-based DSNs.

BigQuery uses the asyncdb ``bigquery`` driver natively. No SQLAlchemy path.
Parameter style: values are safely inlined into queries using Python
f-strings with SQL-escaped values; builders return ``(sql, ())`` (empty
tuple) since BigQuery's asyncdb driver does not support positional ``$N``
parameters via ``conn.fetch()``.

## Class `BigQueryToolkit`

BigQuery-specific toolkit.

Overrides dialect hooks for BigQuery's introspection, dry-run cost
estimation, and project/dataset DSN format.  Uses asyncdb's BigQuery
driver natively — no SQLAlchemy path.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dsn` | `Optional[str]` | `None` |  |
| `project_id` | `Optional[str]` | `None` |  |
| `credentials_file` | `Optional[str]` | `None` |  |
| `allowed_schemas` | `Optional[List[str]]` | `None` |  |
| `primary_schema` | `Optional[str]` | `None` |  |
| `tables` | `Optional[List[str]]` | `None` |  |
| `read_only` | `bool` | `True` |  |
| `**kwargs` | `Any` | `{}` |  |

## Alias `SQLToolkit`

Re-exported from [`parrot.bots.database.toolkits.sql.SQLToolkit`](API-Reference-parrot.bots.database.toolkits.sql).
