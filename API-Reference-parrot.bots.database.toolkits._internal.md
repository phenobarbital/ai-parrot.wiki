# parrot.bots.database.toolkits._internal

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/bots/database/toolkits/_internal.py)

DatabaseAgentToolkit — internal helper tools for DatabaseAgent.

Ports 16 utility helpers from AbstractDBAgent into a standalone, LLM-callable
toolkit. Gating logic (OutputComponent / QueryIntent filtering) lives at the
agent layer (Module 5 / TASK-1128); this module is component-agnostic.

Module 3 of FEAT-164 (database-agent-homologation).

## Alias `AbstractToolkit`

Re-exported from [`parrot.tools.toolkit.AbstractToolkit`](API-Reference-parrot.tools.toolkit).

## Class `DatabaseAgentToolkit`

Internal helper toolkit for DatabaseAgent.

Provides 16 stateless utilities for formatting, extracting, and generating
database-related content. All methods are decorated with ``@tool`` so the
LLM can call them directly. Async methods (#7, #10, #16) require ``await``.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_maker` | `Optional[Callable]` | `None` | Optional async session factory used by ``get_schema_counts_direct``. When ``None``, that method returns ``(0, 0)`` immediately. |
| `**kwargs` | `Any` | `{}` |  |

### Method `DatabaseAgentToolkit.format_explain_plan`

Format a PostgreSQL EXPLAIN ANALYZE JSON string into readable text.

`format_explain_plan(plan_json: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `plan_json` | `str` |  | JSON string produced by ``EXPLAIN (ANALYZE, FORMAT JSON)``. |

Returns: `str` — Human-readable execution plan summary with cost, rows, and node details.

### Method `DatabaseAgentToolkit.simplify_column_type`

Simplify a verbose SQL column type to its base name.

`simplify_column_type(raw_type: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `raw_type` | `str` |  | Full column type string (e.g. ``"numeric(10,2)"`` or ``"timestamp without time zone"``). |

Returns: `str` — Base type name in lowercase (e.g. ``"numeric"``, ``"timestamp"``).

### Method `DatabaseAgentToolkit.extract_sql_from_response`

Extract a SQL query from an LLM response that may contain markdown.

`extract_sql_from_response(response_text: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `response_text` | `str` |  | Raw LLM response text, optionally with ```sql blocks. |

Returns: `str` — Extracted SQL string, or empty string when none is found.

### Method `DatabaseAgentToolkit.extract_table_name_from_query`

Extract the primary table name from a natural-language query or SQL.

`extract_table_name_from_query(query: str) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | User query or SQL fragment to extract a table name from. |

Returns: `Optional[str]` — Extracted table name string, or ``None`` when not found.

### Method `DatabaseAgentToolkit.extract_table_names_from_metadata`

Extract table names referenced in a YAML/text metadata context block.

`extract_table_names_from_metadata(metadata_context: str) -> List[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `metadata_context` | `str` |  | Raw metadata string (YAML or plain text) describing schema. |

Returns: `List[str]` — Deduplicated list of table names, up to 5 results.

### Method `DatabaseAgentToolkit.generate_create_table_statement`

Generate a CREATE TABLE DDL statement from a YAML table descriptor.

`generate_create_table_statement(table_yaml: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `table_yaml` | `str` |  | YAML string describing the table with keys ``name``, ``schema``, and ``columns`` (list of name/type/nullable dicts). |

Returns: `str` — CREATE TABLE SQL statement string.

### Method `DatabaseAgentToolkit.generate_optimization_tips`

Generate query optimization tips from SQL and execution plan text.

Analyses the execution plan with pattern matching and returns actionable
tips. When an LLM is available this can be overridden for richer output.

`generate_optimization_tips(sql_query: str, query_plan: str) -> List[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `sql_query` | `str` |  | The SQL statement that was executed. |
| `query_plan` | `str` |  | EXPLAIN ANALYZE text output for the statement. |

Returns: `List[str]` — List of optimization tip strings.

### Method `DatabaseAgentToolkit.generate_basic_optimization_tips`

Generate pattern-based optimization tips without an LLM call.

`generate_basic_optimization_tips(sql_query: str, query_plan: str) -> List[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `sql_query` | `str` |  | The SQL statement that was executed. |
| `query_plan` | `str` |  | EXPLAIN ANALYZE text output for the statement. |

Returns: `List[str]` — List of optimization tip strings; at least one entry is always returned.

### Method `DatabaseAgentToolkit.generate_table_specific_tips`

Generate query-development tips based on a YAML table descriptor.

`generate_table_specific_tips(table_yaml: str) -> List[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `table_yaml` | `str` |  | YAML string describing tables (name, column count, row_count, has_indexes keys are optional). |

Returns: `List[str]` — List of up to 4 targeted optimization and usage tips.

### Method `DatabaseAgentToolkit.generate_examples`

Generate SQL usage examples from a schema context and query intent.

`generate_examples(schema_context: str, intent: str) -> List[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `schema_context` | `str` |  | Text description of available tables and columns. |
| `intent` | `str` |  | Short description of what the user wants to accomplish. |

Returns: `List[str]` — List of example SQL query strings.

### Method `DatabaseAgentToolkit.extract_performance_metrics`

Extract key performance metrics from EXPLAIN ANALYZE text or JSON.

`extract_performance_metrics(explain_analyze: str) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `explain_analyze` | `str` |  | EXPLAIN ANALYZE output (text or JSON string). |

Returns: `Dict[str, Any]` — Dictionary with keys ``execution_time_ms``, ``estimated_cost``, ``rows_examined``, ``index_usage``, ``scan_types``, and ``join_types``.

### Method `DatabaseAgentToolkit.format_as_text`

Format arbitrary data into a human-readable string based on active components.

`format_as_text(data: Any, components: int = 0) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Any` |  | Data to format — may be a string, list, dict, or ``None``. |
| `components` | `int` | `0` | Bitmask of ``OutputComponent`` flags indicating what to include. Accepts an int (the underlying Flag value) — the type hint is ``int`` instead of ``OutputComponent`` because Gemini's ``FunctionDeclaration`` rejects enum members whose values are integers (it requires string enums). |

Returns: `str` — Formatted string representation of the data.

### Method `DatabaseAgentToolkit.format_query_history`

Format a list of previous query attempts into an LLM-readable string.

`format_query_history(history: List[Dict[str, Any]]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `history` | `List[Dict[str, Any]]` |  | List of attempt dicts with keys ``attempt``, ``error_type``, and ``error``. |

Returns: `str` — Multi-line string summarising each attempt, or ``"No previous attempts."``.

### Method `DatabaseAgentToolkit.parse_tips`

Parse structured optimization tips from an LLM response.

`parse_tips(response_text: str) -> List[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `response_text` | `str` |  | Raw LLM response expected to contain emoji-prefixed tip blocks. |

Returns: `List[str]` — List of tip strings (only substantial tips with 50+ characters are kept).

### Method `DatabaseAgentToolkit.is_explanatory_response`

Detect whether an LLM response is an explanation rather than SQL.

`is_explanatory_response(response_text: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `response_text` | `str` |  | Raw LLM response text to classify. |

Returns: `bool` — ``True`` when the response contains explanation language but no SQL.

### Method `DatabaseAgentToolkit.get_schema_counts_direct`

Return the number of tables and views in a schema via information_schema.

`get_schema_counts_direct(schema_name: str) -> Tuple[int, int]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `schema_name` | `str` |  | PostgreSQL schema name to count objects in. |

Returns: `Tuple[int, int]` — Tuple of ``(table_count, view_count)``. Returns ``(0, 0)`` when no session maker is configured.

## Alias `OutputComponent`

Re-exported from [`parrot.bots.database.models.OutputComponent`](API-Reference-parrot.bots.database.models).

## Attribute `logger`

## Alias `tool`

Re-exported from [`parrot.tools.tool`](API-Reference-parrot.tools).
