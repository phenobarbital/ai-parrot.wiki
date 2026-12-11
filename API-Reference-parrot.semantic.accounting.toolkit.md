# parrot.semantic.accounting.toolkit

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-semantic/src/parrot/semantic/accounting/toolkit.py)

Finance tools over the accounting metrics layer (FEAT-713 M8).

Governance posture: metric visibility through DatasetPolicyGuard; with no guard or no permission context every
metric is allowed (as DatasetManager). The ``sl_*`` tools of this package fail closed instead.

## Alias `AbstractToolkit`

Re-exported from [`parrot.tools.toolkit.AbstractToolkit`](API-Reference-parrot.tools.toolkit).

## Alias `AccountingError`

Re-exported from [`parrot.semantic.accounting.errors.AccountingError`](API-Reference-parrot.semantic.accounting.errors).

## Alias `AccountingExecutionError`

Re-exported from [`parrot.semantic.accounting.errors.AccountingExecutionError`](API-Reference-parrot.semantic.accounting.errors).

## Alias `AccountingModel`

Re-exported from [`parrot.semantic.accounting.models.AccountingModel`](API-Reference-parrot.semantic.accounting.models).

## Alias `AccountingModelSpec`

Re-exported from [`parrot.semantic.accounting.models.AccountingModelSpec`](API-Reference-parrot.semantic.accounting.models).

## Class `AccountingToolkit`

Finance tools: the LLM picks metric + grain + filters + period; the compiler writes the SQL.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `models_dir` | `Path \| str \| None` | `None` | Root of ``<tenant>/<model>.yaml`` specs; defaults to ``FINANCE_MODELS_DIR`` or ``./models``. |
| `snapshot_provider` | `SnapshotProvider \| None` | `None` | Async ``(tenant, model, spec) -> ChartSnapshot``; exclusive with ``snapshot_manifests``. |
| `snapshot_manifests` | `Mapping[str, Mapping[str, Path \| str]] \| None` | `None` | ``{tenant: {model: manifest_path}}``; exclusive with ``snapshot_provider``. |
| `database_toolkit` | `DatabaseQueryToolkit \| None` | `None` | Toolkit used by the database runtime; a default one is created when omitted. |
| `frame_provider` | `FrameProvider \| None` | `None` | Async ``name -> frame`` resolver for dataframe-backed journals. |
| `engine` | `Any` | `None` | DuckDB engine; created lazily on first dataframe query when omitted. |
| `policy_guard` | `Any` | `None` | ``DatasetPolicyGuard`` controlling metric visibility; ``None`` allows everything. |
| `signer` | `Any` | `None` | Audit signer for the shared ledger. |
| `audit_storage` | `Callable[[str], Awaitable[None]] \| None` | `None` | Durable async audit sink. |
| `audit_mode` | `AuditMode \| None` | `None` | ``required`` or ``best_effort``; defaults to ``FINANCE_AUDIT_MODE``. |
| `default_tenant` | `str \| None` | `None` | Tenant used when neither the argument nor the permission context names one. |
| `duckdb_threads` | `int` | `4` | Thread count for a lazily created DuckDB engine. |
| `require_context` | `bool` | `False` | With a ``policy_guard``, refuse calls that carry no permission context instead of allowing them (default ``False``: no guard or no context allows everything, per spec AC13). |
| `result_limit` | `int` | `10000` | Maximum result rows per query. |
| `**kwargs` | `Any` | `{}` | Forwarded to ``AbstractToolkit``. |

### Method `AccountingToolkit.list_metrics`

Catalog of metrics visible to the caller (PBAC-filtered).

`list_metrics(tenant: str | None = None) -> list[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant` | `str \| None` | `None` | Tenant whose metrics to list; defaults to the caller's tenant. |

Returns: `list[dict]` — One dict per visible metric: model, metric, description, unit, dimensions.

### Method `AccountingToolkit.explain_metric`

Formula, resolved accounts per set, and covering assertions, as plain text.

`explain_metric(metric: str, model: str | None = None, tenant: str | None = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `metric` | `str` |  | Metric name. |
| `model` | `str \| None` | `None` | Model defining the metric; optional when exactly one model of the tenant defines it. |
| `tenant` | `str \| None` | `None` | Tenant; defaults to the caller's tenant. |

Returns: `str` — A plain-text explanation of the metric.

### Method `AccountingToolkit.query_metric`

Compile → execute (database or duckdb) → audit → rows + lineage + sql_hash + audit_id + chart_drift.

`query_metric(metric: str, period_from: str, period_to: str, model: str | None = None, grain: str | None = None, dimensions: list[str] | None = None, filters: dict | None = None, cumulative: str | None = None, tenant: str | None = None) -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `metric` | `str` |  | Metric name. |
| `period_from` | `str` |  | First day of the period (ISO date, inclusive). |
| `period_to` | `str` |  | Last day of the period (ISO date, inclusive). |
| `model` | `str \| None` | `None` | Model defining the metric; optional when exactly one model of the tenant defines it. |
| `grain` | `str \| None` | `None` | Time bucket: day, week, month, quarter or year; omit for a single total. |
| `dimensions` | `list[str] \| None` | `None` | Dimensions to group by. |
| `filters` | `dict \| None` | `None` | ``{dimension: value or [values]}`` equality filters. |
| `cumulative` | `str \| None` | `None` | Period-to-date mode: mtd, qtd or ytd (requires a compatible grain). |
| `tenant` | `str \| None` | `None` | Tenant; defaults to the caller's tenant. |

Returns: `dict` — ``columns``, ``rows`` (amounts as exact decimal strings), ``row_count``, ``lineage``, ``sql_hash``, ``plan_hash``, ``audit_id``, ``chart_drift``, ``assertion_failed`` and ``duration_ms``.

### Method `AccountingToolkit.validate_model`

Require validation privilege and all metric reads; return only the selected model's results.
With live=True refresh its snapshot and run last-closed-month assertions plus drift.

`validate_model(model: str, tenant: str | None = None, live: bool = False) -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `model` | `str` |  | Model to validate. |
| `tenant` | `str \| None` | `None` | Tenant; defaults to the caller's tenant. |
| `live` | `bool` | `False` | Refresh the chart snapshot, detect drift and run every assertion over the last closed month. |

Returns: `dict` — ``{"tenant", "model", "problems": [...]}``. Live: the model's live status.

## Alias `AssertionRequest`

Re-exported from [`parrot.semantic.accounting.models.AssertionRequest`](API-Reference-parrot.semantic.accounting.models).

## Alias `AssertionResult`

Re-exported from [`parrot.semantic.accounting.models.AssertionResult`](API-Reference-parrot.semantic.accounting.models).

## Alias `AuditMode`

Re-exported from [`parrot.semantic.accounting.audit.AuditMode`](API-Reference-parrot.semantic.accounting.audit).

## Alias `AuthorizationRequired`

Re-exported from [`parrot.auth.exceptions.AuthorizationRequired`](API-Reference-parrot.auth.exceptions).

## Alias `BinOp`

Re-exported from [`parrot.semantic.accounting.grammar.BinOp`](API-Reference-parrot.semantic.accounting.grammar).

## Alias `ChartSnapshot`

Re-exported from [`parrot.semantic.accounting.models.ChartSnapshot`](API-Reference-parrot.semantic.accounting.models).

## Alias `CompileCache`

Re-exported from [`parrot.semantic.cache.CompileCache`](API-Reference-parrot.semantic.cache).

## Alias `CompiledMetricQuery`

Re-exported from [`parrot.semantic.accounting.models.CompiledMetricQuery`](API-Reference-parrot.semantic.accounting.models).

## Alias `ConnectionResolver`

Re-exported from [`parrot.semantic.execution.ConnectionResolver`](API-Reference-parrot.semantic.execution).

## Alias `DatabaseQueryToolkit`

Re-exported from [`parrot.tools.databasequery.toolkit.DatabaseQueryToolkit`](API-Reference-parrot.tools.databasequery.toolkit).

## Alias `DatabaseRuntime`

Re-exported from [`parrot.semantic.accounting.runtime.database.DatabaseRuntime`](API-Reference-parrot.semantic.accounting.runtime.database).

## Alias `DuckDBEngine`

Re-exported from [`parrot.interfaces.duckdb_engine.DuckDBEngine`](API-Reference-parrot.interfaces.duckdb_engine).

## Alias `DuckDBRuntime`

Re-exported from [`parrot.semantic.accounting.runtime.duckdb.DuckDBRuntime`](API-Reference-parrot.semantic.accounting.runtime.duckdb).

## Alias `Executor`

Re-exported from [`parrot.semantic.execution.Executor`](API-Reference-parrot.semantic.execution).

## Alias `Expr`

Re-exported from [`parrot.semantic.accounting.grammar.Expr`](API-Reference-parrot.semantic.accounting.grammar).

## Alias `FrameProvider`

Re-exported from [`parrot.semantic.accounting.runtime.duckdb.FrameProvider`](API-Reference-parrot.semantic.accounting.runtime.duckdb).

## Alias `MetricRequest`

Re-exported from [`parrot.semantic.accounting.models.MetricRequest`](API-Reference-parrot.semantic.accounting.models).

## Alias `ModelCatalog`

Re-exported from [`parrot.semantic.accounting.catalog.ModelCatalog`](API-Reference-parrot.semantic.accounting.catalog).

## Alias `ModelValidationError`

Re-exported from [`parrot.semantic.accounting.errors.ModelValidationError`](API-Reference-parrot.semantic.accounting.errors).

## Alias `Neg`

Re-exported from [`parrot.semantic.accounting.grammar.Neg`](API-Reference-parrot.semantic.accounting.grammar).

## Alias `Num`

Re-exported from [`parrot.semantic.accounting.grammar.Num`](API-Reference-parrot.semantic.accounting.grammar).

## Alias `Period`

Re-exported from [`parrot.semantic.accounting.models.Period`](API-Reference-parrot.semantic.accounting.models).

## Alias `Ref`

Re-exported from [`parrot.semantic.accounting.grammar.Ref`](API-Reference-parrot.semantic.accounting.grammar).

## Alias `RequestValidationError`

Re-exported from [`parrot.semantic.accounting.errors.RequestValidationError`](API-Reference-parrot.semantic.accounting.errors).

## Alias `RuntimeResult`

Re-exported from [`parrot.semantic.accounting.models.RuntimeResult`](API-Reference-parrot.semantic.accounting.models).

## Alias `SemanticAuditLedger`

Re-exported from [`parrot.semantic.audit.SemanticAuditLedger`](API-Reference-parrot.semantic.audit).

## Alias `SnapshotProvider`

Re-exported from [`parrot.semantic.accounting.catalog.SnapshotProvider`](API-Reference-parrot.semantic.accounting.catalog).

## Alias `Sum`

Re-exported from [`parrot.semantic.accounting.grammar.Sum`](API-Reference-parrot.semantic.accounting.grammar).

## Alias `TRUSTED_INTERNAL`

Re-exported from [`parrot.datacatalog.models.TRUSTED_INTERNAL`](API-Reference-parrot.datacatalog.models).

## Alias `append_entry`

Re-exported from [`parrot.semantic.accounting.audit.append_entry`](API-Reference-parrot.semantic.accounting.audit).

## Alias `audit_mode_from_env`

Re-exported from [`parrot.semantic.accounting.audit.audit_mode_from_env`](API-Reference-parrot.semantic.accounting.audit).

## Alias `build_entry`

Re-exported from [`parrot.semantic.accounting.audit.build_entry`](API-Reference-parrot.semantic.accounting.audit).

## Alias `canonical_request`

Re-exported from [`parrot.semantic.accounting.compiler.canonical_request`](API-Reference-parrot.semantic.accounting.compiler).

## Alias `compile_assertion`

Re-exported from [`parrot.semantic.accounting.compiler.compile_assertion`](API-Reference-parrot.semantic.accounting.compiler).

## Alias `compile_metric`

Re-exported from [`parrot.semantic.accounting.compiler.compile_metric`](API-Reference-parrot.semantic.accounting.compiler).

## Alias `parse_assertion`

Re-exported from [`parrot.semantic.accounting.grammar.parse_assertion`](API-Reference-parrot.semantic.accounting.grammar).

## Alias `parse_expr`

Re-exported from [`parrot.semantic.accounting.grammar.parse_expr`](API-Reference-parrot.semantic.accounting.grammar).

## Alias `references`

Re-exported from [`parrot.semantic.accounting.grammar.references`](API-Reference-parrot.semantic.accounting.grammar).

## Alias `snapshot_from_manifest`

Re-exported from [`parrot.semantic.accounting.snapshot.snapshot_from_manifest`](API-Reference-parrot.semantic.accounting.snapshot).

## Alias `subject_digest`

Re-exported from [`parrot.semantic.accounting.audit.subject_digest`](API-Reference-parrot.semantic.accounting.audit).
