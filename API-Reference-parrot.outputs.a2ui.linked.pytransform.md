# parrot.outputs.a2ui.linked.pytransform

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/outputs/a2ui/linked/pytransform.py)

Server-side Python transformers for linked sources (FEAT-636 M2).

One shared code path for every Python lane — executor bake/refresh, ``LinkedSurfaceService.fetch_source`` and
the toolkit build gate — so all lanes produce identical frames by construction. Transformers are resolved BY
REGISTERED NAME from ``transformer_registry`` (G1: never stored or dynamically imported code).

## Alias `PythonTransform`

Re-exported from [`parrot.outputs.a2ui.linked.models.PythonTransform`](API-Reference-parrot.outputs.a2ui.linked.models).

## Attribute `TRANSFORMER_NOT_REGISTERED`

## Attribute `TRANSFORM_FAILED`

## Attribute `TRANSFORM_INVALID_OUTPUT`

## Class `TransformStageError`

A transform-stage failure; ``code`` is a stable key of ``executor.ERROR_STATUS`` (all map to 422).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `code` | `str` |  |  |
| `detail` | `str` |  |  |

## Function `apply_python_transform`

Run the registered transformer off-thread on ``{spec.input_alias: frame}`` and cap the result.

`apply_python_transform(frame: 'pd.DataFrame', spec: 'PythonTransform', *, max_rows: int) -> 'pd.DataFrame'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `frame` | `'pd.DataFrame'` |  |  |
| `spec` | `'PythonTransform'` |  |  |
| `max_rows` | `int` |  |  |

Returns: `'pd.DataFrame'`

Raises:

- `TransformStageError` — ``transformer_not_registered`` | ``transform_failed`` | ``transform_invalid_output``.

## Attribute `logger`

## Function `select_output_frame`

Reduce a transformer's returned dict to ONE frame (rule twin of ``fetch.ts::selectFrame``).

``output`` override → ``"result"`` key → sole key → ambiguous. The selected value must be a DataFrame
or a list of row mappings.

`select_output_frame(result: Any, output: str | None) -> 'pd.DataFrame'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `result` | `Any` |  |  |
| `output` | `str \| None` |  |  |

Returns: `'pd.DataFrame'`

Raises:

- `TransformStageError` — ``transform_invalid_output`` on a non-mapping result, a missing/ambiguous key,
or a value that is neither a DataFrame nor a list of mappings.

## Function `validate_python_transform`

Build/persist-time gate: registry membership + ``input_alias`` vs manifest. Never executes.

`validate_python_transform(spec: 'PythonTransform') -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `spec` | `'PythonTransform'` |  |  |

Returns: `list[str]` — Human-readable problems; an empty list means the spec passes.
