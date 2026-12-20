# parrot_tools.whatif_runtime

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-tools/src/parrot_tools/whatif_runtime.py)

Bounded spawn execution for trusted WhatIf jobs.

Every async simulation is solved in a dedicated ``spawn`` child process so the
event loop stays responsive and a job can really be stopped (``Future.cancel``
cannot stop CPU work in Python 3.12). The child receives only data and
host-approved *descriptors* (names, versions, digests, an importable factory
reference); it rebuilds the curated catalog itself and verifies every identity
before running anything. Process isolation here bounds time, memory handling
and cleanup; it is NOT a security sandbox for untrusted code.

## Class `ScenarioRuntime`

Bound CPU work and cleanup; do not pass catalogs/credentials as arguments; this is not a security sandbox.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `limits` | `ExecutionLimits` |  | Host execution limits (workers, queue, rows, bytes, timeout). |
| `transform_catalog_factory` | `Callable[[], Mapping[str, CuratedTransformRegistration]] \| None` | `None` | Importable module-level zero-argument function returning ``{name: CuratedTransformRegistration}``; rebuilt inside every child. |

### Method `ScenarioRuntime.run`

Rebuild/verify approved transforms, run copied snapshot and reap on cancellation, deadline or failure.

`run(df: pd.DataFrame, definition: ScenarioDefinition | None, *, objectives: list[WhatIfObjective], constraints: list[WhatIfConstraint], algorithm: str, max_actions: int, authorized_transforms: tuple[TransformProvenance, ...] = (), mode: str = 'auto', name: str = 'scenario', derived_metrics: Sequence[DerivedMetric] = (), legacy_actions: Sequence[Any] = ()) -> ScenarioResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `df` | `pd.DataFrame` |  | Immutable base snapshot (copied into the child by serialization). |
| `definition` | `ScenarioDefinition \| None` |  | Effective canonical definition, or ``None`` for legacy-only scenarios. |
| `objectives` | `list[WhatIfObjective]` |  | Optimization objectives. |
| `constraints` | `list[WhatIfConstraint]` |  | Optimization constraints. |
| `algorithm` | `str` |  | ``greedy`` / ``exhaustive`` (``genetic`` is a deprecated alias). |
| `max_actions` | `int` |  | Maximum number of legacy actions / greedy rounds. |
| `authorized_transforms` | `tuple[TransformProvenance, ...]` | `()` | Pinned curated identities captured by the host before the call. |
| `mode` | `str` | `'auto'` | ``auto`` / ``simulate`` / ``optimize``. |
| `name` | `str` | `'scenario'` | Scenario name forwarded to the DSL. |
| `derived_metrics` | `Sequence[DerivedMetric]` | `()` | Derived metrics to register. |
| `legacy_actions` | `Sequence[Any]` | `()` | Legacy ``WhatIfAction`` objects/dicts. |

Returns: `ScenarioResult` — The solver's :class:`ScenarioResult`, computed inside the child.

Raises:

- `ValueError` — Coded failures: ``RESOURCE_LIMIT``, ``TIMEOUT``, ``WORKER_FAILED``,
``CANCELLED``, ``TRANSFORM_*`` or the solver's own coded errors.
- `asyncio.CancelledError` — The caller was cancelled; the child is terminated and collected.

### Method `ScenarioRuntime.analyze`

Run one known analysis in a bounded child with pinned transform identities.

`analyze(df: pd.DataFrame, definition: ScenarioDefinition, *, analysis: str, parameters: Dict[str, Any], source: str, authorized_transforms: Tuple[TransformProvenance, ...] = (), legacy_actions: Sequence[Any] = ()) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `df` | `pd.DataFrame` |  | Explicit base or already-solved snapshot selected by the toolkit. |
| `definition` | `ScenarioDefinition` |  | Canonical scenario definition used for metrics/actions. |
| `analysis` | `str` |  | ``sensitivity``, ``monte_carlo`` or ``threshold``. |
| `parameters` | `Dict[str, Any]` |  | Validated JSON-like analysis parameters. |
| `source` | `str` |  | ``base`` varies ``df`` and then runs the declared actions once per sample; ``result`` varies an already solved ``df`` and applies no action again. |
| `authorized_transforms` | `Tuple[TransformProvenance, ...]` | `()` | Host-pinned curated transform identities. |
| `legacy_actions` | `Sequence[Any]` | `()` | Legacy ``WhatIfAction`` objects/dicts that belong to the sequence. |

Returns: `Dict[str, Any]` — JSON-safe analytical results, selected seed and bounded provenance.

Raises:

- `ValueError` — A stable coded validation, resource, timeout or worker failure.

### Method `ScenarioRuntime.close`

Cancel/reap active work and drain queued jobs; remain safe on repeated calls.

`close() -> None`
