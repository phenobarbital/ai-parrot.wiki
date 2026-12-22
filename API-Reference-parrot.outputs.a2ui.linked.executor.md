# parrot.outputs.a2ui.linked.executor

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/outputs/a2ui/linked/executor.py)

Python reference executor for linked A2UI surfaces (FEAT-598 spec §3 M5).

Fetches every ``parrot_data_sources`` entry through ``QuerySlugSource`` (tenant-aware, optional FEAT-150
principal), applies the declarative DSL off the event loop and returns per-source outcomes. Never raises
for data errors: a failing source yields ``SourceOutcome(error=<stable code>)``.

## Alias `DerivedDataSource`

Re-exported from [`parrot.outputs.a2ui.linked.models.DerivedDataSource`](API-Reference-parrot.outputs.a2ui.linked.models).

## Attribute `ERROR_STATUS`

Type: `dict[str, int]`

## Class `ExecutionOutcome`

Outcomes of every source of one surface, keyed by dataModel root key.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `outcomes` | `dict[str, SourceOutcome]` |  |  |
| `frames` | `dict[str, Any]` |  |  |

### Method `ExecutionOutcome.data_model_patch`

``{root_key: {"rows": [...]}}`` for successful sources only (failed sources keep their old snapshot).

`data_model_patch() -> dict[str, Any]`

Returns: `dict[str, Any]`

## Alias `HostDataSource`

Re-exported from [`parrot.outputs.a2ui.linked.models.HostDataSource`](API-Reference-parrot.outputs.a2ui.linked.models).

## Alias `Join`

Re-exported from [`parrot.outputs.a2ui.linked.models.Join`](API-Reference-parrot.outputs.a2ui.linked.models).

## Alias `LinkedDataSource`

Re-exported from [`parrot.outputs.a2ui.linked.models.LinkedDataSource`](API-Reference-parrot.outputs.a2ui.linked.models).

## Alias `LinkedSource`

Re-exported from [`parrot.outputs.a2ui.linked.models.LinkedSource`](API-Reference-parrot.outputs.a2ui.linked.models).

## Attribute `PROBE_FETCH_ROWS`

## Alias `PermissionContext`

Re-exported from [`parrot.auth.permission.PermissionContext`](API-Reference-parrot.auth.permission).

## Alias `Pivot`

Re-exported from [`parrot.outputs.a2ui.linked.models.Pivot`](API-Reference-parrot.outputs.a2ui.linked.models).

## Class `SourceOutcome`

Result of executing one linked source.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `key` | `str` |  |  |
| `rows` | `list[dict[str, Any]] \| None` | `None` |  |
| `snapshot_at` | `datetime \| None` | `None` |  |
| `truncated` | `bool` | `False` |  |
| `error` | `str \| None` | `None` |  |
| `ignored_params` | `list[str]` |  |  |

## Alias `Union_`

Re-exported from [`parrot.outputs.a2ui.linked.models.Union_`](API-Reference-parrot.outputs.a2ui.linked.models).

## Function `dependencies_of`

Sibling keys ``src`` needs before it can run: ``from`` (derived) plus ``join.with`` / ``union.sources``.

`dependencies_of(src: LinkedSource) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `src` | `LinkedSource` |  |  |

Returns: `list[str]`

## Alias `derive_conditions`

Re-exported from [`parrot.outputs.a2ui.linked.conditions.derive_conditions`](API-Reference-parrot.outputs.a2ui.linked.conditions).

## Function `execute_sources`

Fetch + transform every source (dependencies first); per-source failure isolation (spec §3 M5).

A ``derived`` source is never fetched: it is computed from its parent's frame once the parent has run, and a
parent failure propagates to it through :func:`execution_order` (``data_stage``).

``probe=True`` is the definition-only mode used by the surface builders: every query_slug source runs with
``querylimit=PROBE_FETCH_ROWS`` (one row) so its columns and dtypes can be validated, the transformed
frame is kept in ``frames`` for that validation, and the outcome carries ``rows=None`` — a probe is never
a snapshot (``data_model_patch`` skips it). ``join``/``union`` on one-row sibling frames and a derived view
over a one-row parent keep the column set and dtypes, which is all axis validation reads; a ``pivot`` derives
its columns from the data, so a pivoting source (or the parent of a pivoting derived view) falls back to the
full fetch. ``ref`` transforms are skipped in Python either way. A probe that matches no row (QuerySource
raises ``DataNotFound``, the HTTP lanes see a 204) is NOT a failure: the source — and any derived view over
it — gets an empty, column-less frame and its axes go unvalidated (the renderer treats it as zero rows).

`execute_sources(sources: Mapping[str, LinkedSource], *, param_overrides: Mapping[str, Mapping[str, Any]] | None = None, pctx: 'PermissionContext | None' = None, guard: Any | None = None, max_snapshot_rows: int | None = None, max_fetch_rows: int = 5000, probe: bool = False) -> ExecutionOutcome`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `sources` | `Mapping[str, LinkedSource]` |  |  |
| `param_overrides` | `Mapping[str, Mapping[str, Any]] \| None` | `None` |  |
| `pctx` | `'PermissionContext \| None'` | `None` |  |
| `guard` | `Any \| None` | `None` |  |
| `max_snapshot_rows` | `int \| None` | `None` |  |
| `max_fetch_rows` | `int` | `5000` |  |
| `probe` | `bool` | `False` |  |

Returns: `ExecutionOutcome`

## Function `execution_order`

Topological order (dependencies first). Returns (order, failed{key: code}).

``failed`` holds every key that can never run: a missing sibling reference, a (transitive) dependency on a
failed key, or membership in a dependency cycle — each mapped to the stable ``data_stage`` code.

`execution_order(sources: Mapping[str, LinkedSource]) -> tuple[list[str], dict[str, str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `sources` | `Mapping[str, LinkedSource]` |  |  |

Returns: `tuple[list[str], dict[str, str]]`

## Function `is_empty_result`

True when ``exc`` (or a cause within ``_MAX_CAUSE_DEPTH``) is QuerySource's "no rows" signal.

`is_empty_result(exc: BaseException) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `exc` | `BaseException` |  |  |

Returns: `bool`

## Attribute `logger`

## Function `map_query_error`

Map a fetch exception to ``(http_status, code)`` (spec §3 M5 table; walks __cause__/__context__).

`map_query_error(exc: BaseException) -> tuple[int, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `exc` | `BaseException` |  |  |

Returns: `tuple[int, str]`

## Function `static_source_keys`

Keys the server lanes never execute (FEAT-972): every host source and every source that
depends on one, directly or transitively, through ``dependencies_of``. Unknown references and
cycles are ignored here (``execution_order`` reports them).

`static_source_keys(sources: Mapping[str, LinkedSource]) -> set[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `sources` | `Mapping[str, LinkedSource]` |  |  |

Returns: `set[str]`
