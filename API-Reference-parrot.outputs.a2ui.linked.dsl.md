# parrot.outputs.a2ui.linked.dsl

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/outputs/a2ui/linked/dsl.py)

Transform DSL v1 — Python reference executor (FEAT-598, spec §3 M2, §7).

``select`` keeps and orders columns; ``rename`` maps column names; ``filter`` supports
``eq|ne|gt|ge|lt|le|in|contains`` and never matches nulls; ``group_by`` aggregates;
``sort`` is stable with nulls last; ``limit`` truncates; and ``derive`` evaluates a
binary arithmetic tree. ``pivot``, ``join``, and ``union`` complete the closed DSL.
Rows use ``orient="records"``; dates serialise as ISO-8601; numeric dtypes are preserved;
and transform failures carry matching source key and operation index across executors.

Pure: no I/O; inputs are never mutated. ``ref`` transforms are renderer-side TypeScript and are
skipped here (the caller records ``transform_skipped: ref``).

## Class `TransformError`

A DSL op failed: missing column, derive type mismatch, absent join key, …

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source_key` | `str \| None` |  |  |
| `op_index` | `int` |  |  |
| `message` | `str` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `source_key` |  | Linked-source key (dataModel root key), or ``None`` inside :func:`apply_transform` before the caller annotates it. |
| `op_index` |  | 0-based index of the failing operation. |

## Function `apply_transform`

Apply ``spec.ops`` in order and return a new frame.

A ``None`` transform copies the input; a renderer-side ``ref`` returns its
original frame unchanged.

`apply_transform(frame: 'pd.DataFrame', spec: TransformSpec | None, *, frames: Mapping[str, 'pd.DataFrame']) -> 'pd.DataFrame'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `frame` | `'pd.DataFrame'` |  |  |
| `spec` | `TransformSpec \| None` |  |  |
| `frames` | `Mapping[str, 'pd.DataFrame']` |  |  |

Returns: `'pd.DataFrame'`

## Function `frame_from_records`

Build a frame from ``orient="records"`` rows (fixture/renderer shape).

`frame_from_records(rows: list[dict[str, Any]]) -> 'pd.DataFrame'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `rows` | `list[dict[str, Any]]` |  |  |

Returns: `'pd.DataFrame'`

## Function `frame_to_records`

Serialise records with ISO dates, JSON nulls, and preserved numeric values.

pandas' ujson encoder passes ``bytes`` through unvalidated and raises ``OverflowError``
("Unterminated UTF-8 sequence") on non-UTF-8 content — including bytes nested inside
dict/list cells (``jsonb``/array/record columns) and ``S``-dtype columns — and a Unicode
error on strings holding lone surrogates. On such a failure the non-numeric columns are
sanitised with :func:`_json_safe` and serialisation is retried, so clean frames pay nothing.

UUID / IP-address cells are stringified *before* the first attempt: ujson may encode them as
garbage without raising, so a retry-on-failure would not catch every case.

`frame_to_records(frame: 'pd.DataFrame') -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `frame` | `'pd.DataFrame'` |  |  |

Returns: `list[dict[str, Any]]`
