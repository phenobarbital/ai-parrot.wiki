# parrot.security.sql_analysis

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/security/sql_analysis.py)

Shared physical-column usage and output-lineage analysis.

## Class `PhysicalColumnUse`

Structured physical-column reference and its consuming SQL context.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `table_parts` | `tuple[str, ...]` |  |  |
| `column_path` | `tuple[str, ...]` |  |  |
| `context` | `str` |  |  |

## Class `SqlAnalysis`

Qualified AST together with physical uses and root-output lineage.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `tree` | `Any` |  |  |
| `uses` | `tuple[PhysicalColumnUse, ...]` |  |  |
| `outputs` | `dict[str, tuple[PhysicalColumnUse, ...]]` |  |  |

## Class `SqlAnalysisError`

Stable SQL-analysis failure translated by domain adapters.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `code` | `str` |  | Stable machine-readable error code. |
| `message` | `str` |  | Sanitized human-readable message. |

## Function `analyze_sql`

Parse and qualify exactly one SELECT before resolving physical lineage.

`analyze_sql(sql: str, *, dialect: str, schema: dict[str, Any]) -> SqlAnalysis`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `sql` | `str` |  | SQL text to analyze. |
| `dialect` | `str` |  | SQLGlot input dialect. |
| `schema` | `dict[str, Any]` |  | Explicit SQLGlot schema map. |

Returns: `SqlAnalysis` — Qualified AST, clause uses, and root-output dependencies.

Raises:

- `SqlAnalysisError` — If parsing, qualification, or lineage resolution fails.

## Function `resolve_output_dependencies`

Resolve physical dependencies for each uniquely named root projection.

`resolve_output_dependencies(tree: exp.Expression, *, schema: dict[str, Any]) -> dict[str, tuple[PhysicalColumnUse, ...]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree` | `exp.Expression` |  | Qualified SQLGlot query AST. |
| `schema` | `dict[str, Any]` |  | Explicit SQLGlot schema map. |

Returns: `dict[str, tuple[PhysicalColumnUse, ...]]` — Projection names mapped to their deterministic physical dependencies.

Raises:

- `SqlAnalysisError` — If an output is ambiguous or cannot be resolved safely.

## Function `resolve_positional_dependencies`

Resolve physical dependencies of each root projection by position.

`resolve_positional_dependencies(tree: exp.Expression, *, schema: dict[str, Any]) -> tuple[tuple[PhysicalColumnUse, ...], ...]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree` | `exp.Expression` |  | Qualified SQLGlot query AST. |
| `schema` | `dict[str, Any]` |  | Explicit SQLGlot schema map. |

Returns: `tuple[tuple[PhysicalColumnUse, ...], ...]` — One tuple of dependencies per root projection; output names may repeat.

Raises:

- `SqlAnalysisError` — If an output cannot be resolved safely.

## Function `resolve_qualified_uses`

Resolve physical uses from an already-qualified AST without rewriting it.

`resolve_qualified_uses(tree: exp.Expression, *, schema: dict[str, Any]) -> tuple[PhysicalColumnUse, ...]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree` | `exp.Expression` |  | Qualified SQLGlot query AST. |
| `schema` | `dict[str, Any]` |  | Explicit SQLGlot schema map. |

Returns: `tuple[PhysicalColumnUse, ...]` — Deterministic, de-duplicated physical-column uses.

Raises:

- `SqlAnalysisError` — If any source or column cannot be resolved safely.
