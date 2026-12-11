# parrot.semantic.accounting.audit

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-semantic/src/parrot/semantic/accounting/audit.py)

Accounting audit entries on the shared SemanticAuditLedger (FEAT-713 M7).

## Class `AccountingAuditEntry`

Signed by the shared ledger; satisfies SignableAuditEntry.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `schema_version` | `Literal[1]` | `1` |  |
| `entry_id` | `str` |  |  |
| `created_at` | `datetime` |  |  |
| `user_id` | `str` |  |  |
| `tenant_id` | `str` |  |  |
| `subject_digest` | `str` |  |  |
| `model` | `str` |  |  |
| `version` | `str` |  |  |
| `model_hash` | `str` |  |  |
| `snapshot_hash` | `str` |  |  |
| `sql_hash` | `str` |  |  |
| `plan_hash` | `str` |  |  |
| `dialect` | `str` |  |  |
| `target` | `Literal['database', 'duckdb']` |  |  |
| `tool` | `str` |  |  |
| `request_canonical` | `str` |  |  |
| `lineage_ref` | `str` |  |  |
| `assertion_status` | `Literal['passed', 'failed', 'skipped', 'none']` |  |  |
| `outcome` | `Literal['ok', 'execution_error']` |  |  |
| `row_count` | `int \| None` |  |  |
| `duration_ms` | `int \| None` |  |  |
| `signature` | `str` | `''` |  |

### Method `AccountingAuditEntry.canonical_bytes`

Sorted-key compact JSON without ``signature``.

`canonical_bytes() -> bytes`

Returns: `bytes`

## Alias `AccountingAuditError`

Re-exported from [`parrot.semantic.accounting.errors.AccountingAuditError`](API-Reference-parrot.semantic.accounting.errors).

## Alias `AccountingError`

Re-exported from [`parrot.semantic.accounting.errors.AccountingError`](API-Reference-parrot.semantic.accounting.errors).

## Alias `AccountingModel`

Re-exported from [`parrot.semantic.accounting.models.AccountingModel`](API-Reference-parrot.semantic.accounting.models).

## Alias `AccountingRequest`

Re-exported from [`parrot.semantic.accounting.models.AccountingRequest`](API-Reference-parrot.semantic.accounting.models).

## Alias `AssertionRequest`

Re-exported from [`parrot.semantic.accounting.models.AssertionRequest`](API-Reference-parrot.semantic.accounting.models).

## Attribute `AuditMode`

## Alias `CompiledMetricQuery`

Re-exported from [`parrot.semantic.accounting.models.CompiledMetricQuery`](API-Reference-parrot.semantic.accounting.models).

## Alias `Lineage`

Re-exported from [`parrot.semantic.accounting.models.Lineage`](API-Reference-parrot.semantic.accounting.models).

## Alias `PermissionContext`

Re-exported from [`parrot.auth.permission.PermissionContext`](API-Reference-parrot.auth.permission).

## Alias `SemanticAuditLedger`

Re-exported from [`parrot.semantic.audit.SemanticAuditLedger`](API-Reference-parrot.semantic.audit).

## Alias `SemanticExecutionError`

Re-exported from [`parrot.semantic.errors.SemanticExecutionError`](API-Reference-parrot.semantic.errors).

## Function `append_entry`

ledger.append(entry, required=(mode == 'required')); AccountingAuditError when the sink is missing or fails.

`append_entry(ledger: SemanticAuditLedger, entry: AccountingAuditEntry, *, mode: AuditMode) -> AccountingAuditEntry`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ledger` | `SemanticAuditLedger` |  |  |
| `entry` | `AccountingAuditEntry` |  |  |
| `mode` | `AuditMode` |  |  |

Returns: `AccountingAuditEntry`

## Function `audit_mode_from_env`

FINANCE_AUDIT_MODE, default 'required'; unknown values raise ValueError.

`audit_mode_from_env(env: Mapping[str, str] | None = None) -> AuditMode`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `env` | `Mapping[str, str] \| None` | `None` |  |

Returns: `AuditMode`

## Function `build_entry`

Assemble an unsigned entry; lineage_ref = model_hash:plan_hash:sql_hash.

`build_entry(*, context: 'PermissionContext | None', tenant: str, model: AccountingModel, compiled: CompiledMetricQuery, target: Literal['database', 'duckdb'], tool: str, outcome: str, assertion_status: str, row_count: int | None, duration_ms: int | None) -> AccountingAuditEntry`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `context` | `'PermissionContext \| None'` |  |  |
| `tenant` | `str` |  |  |
| `model` | `AccountingModel` |  |  |
| `compiled` | `CompiledMetricQuery` |  |  |
| `target` | `Literal['database', 'duckdb']` |  |  |
| `tool` | `str` |  |  |
| `outcome` | `str` |  |  |
| `assertion_status` | `str` |  |  |
| `row_count` | `int \| None` |  |  |
| `duration_ms` | `int \| None` |  |  |

Returns: `AccountingAuditEntry`

## Alias `canonical_request`

Re-exported from [`parrot.semantic.accounting.compiler.canonical_request`](API-Reference-parrot.semantic.accounting.compiler).

## Alias `compile_assertion`

Re-exported from [`parrot.semantic.accounting.compiler.compile_assertion`](API-Reference-parrot.semantic.accounting.compiler).

## Alias `compile_metric`

Re-exported from [`parrot.semantic.accounting.compiler.compile_metric`](API-Reference-parrot.semantic.accounting.compiler).

## Function `rebuild_lineage`

Recompile from request_canonical; verify model, plan and SQL hashes and lineage_ref before returning.

`rebuild_lineage(entry: AccountingAuditEntry, model: AccountingModel) -> Lineage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `entry` | `AccountingAuditEntry` |  |  |
| `model` | `AccountingModel` |  |  |

Returns: `Lineage`

Raises:

- `AccountingError` — on any mismatch or when the request cannot be replayed.

## Function `subject_digest`

sha256 of (user_id, tenant_id), or of 'anonymous' when there is no context.

`subject_digest(context: 'PermissionContext | None') -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `context` | `'PermissionContext \| None'` |  |  |

Returns: `str`
