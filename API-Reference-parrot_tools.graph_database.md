# parrot_tools.graph_database

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-tools/src/parrot_tools/graph_database.py)

Agent-facing facade for the governed graph query runtime.

## Class `GraphDatabaseToolkit`

Expose only the governed graph retrieval and query operations.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `runtime` | `GraphQueryRuntime` |  |  |
| `**kwargs` | `Any` | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `tool_prefix` | `str` |  |
| `prefix_separator` | `str` |  |

### Method `GraphDatabaseToolkit.search_tables`

Search authorized tables and bridges, clarifying an ambiguous connection or join.

A needs_clarification result may list ``alternatives``: each is one join path as an ordered list of
relation ids from ``relations``; paths linking the same two end tables are the options for that pair.
``join_paths`` holds only the unambiguous joins. Ask the user which option to use. A relation whose
state is not "eligible" is an unverified candidate: never join on it, queries using it are rejected.

`search_tables(question: str, connection_id: str | None = None) -> GraphContext`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `question` | `str` |  |  |
| `connection_id` | `str \| None` | `None` |  |

Returns: `GraphContext`

### Method `GraphDatabaseToolkit.describe_table`

Describe the columns visible to the subject without sampling rows.

Each column carries the subject's rights: ``project`` true means it may be returned in the SELECT list;
``use`` true means it may appear in WHERE, JOIN ON, GROUP BY and ORDER BY. Never select a column whose
``project`` is false, even when ``use`` is true.

`describe_table(table_id: str) -> TableNode`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `table_id` | `str` |  |  |

Returns: `TableNode`

### Method `GraphDatabaseToolkit.plan_join`

Return evidenced join paths without presenting ambiguous paths as executable.

``join_paths`` holds only the unambiguous joins. When status is needs_clarification, each entry of
``alternatives`` is one join path as an ordered list of relation ids from ``relations``; paths linking
the same two end tables are the options for that pair, so ask the user which one to use. A relation
whose state is not "eligible" is an unverified candidate: never join on it, queries using it are
rejected.

`plan_join(connection_id: str, table_ids: list[str], question: str = '') -> GraphContext`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `connection_id` | `str` |  |  |
| `table_ids` | `list[str]` |  |  |
| `question` | `str` | `''` |  |

Returns: `GraphContext`

### Method `GraphDatabaseToolkit.validate_query`

Validate SQL without executing it; the report never authorizes later execution.

`validate_query(request: QueryRequest) -> ValidationReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `QueryRequest` |  |  |

Returns: `ValidationReport`

### Method `GraphDatabaseToolkit.execute_query`

Revalidate and execute a bounded read without accepting caller policy or limits.

`execute_query(request: QueryRequest) -> ExecutionResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `QueryRequest` |  |  |

Returns: `ExecutionResult`
