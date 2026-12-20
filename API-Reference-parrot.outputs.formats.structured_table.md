# parrot.outputs.formats.structured_table

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-visualizations/src/parrot/outputs/formats/structured_table.py)

FEAT-218: Structured Table Output Mode renderer.

Deterministically converts an agent response (DataFrame in ``response.data`` or
``response.output``) into a :class:`~parrot.models.outputs.StructuredTableConfig`,
sets ``response.data`` to the canonical row list, and returns
``(out_without_data, explanation)`` so the HTTP envelope mirrors the
STRUCTURED_CHART shape.

Key design decisions (Option C from the brainstorm):
- The **deterministic layer owns data + base schema** — no LLM involvement for
  core types.
- An **optional LLM-refine pass** may annotate ambiguous (``string``/``integer``)
  columns with finer ``format`` hints (``currency``/``percent``/``id``/``code``).
  The LLM cannot change a hard base type; on conflict, **deterministic wins**.
- If the refine pass fails/times out, the renderer falls back to the
  deterministic-only schema and never raises.
- Renderer never raises — on any error it returns ``(None, error_message)``,
  mirroring ``StructuredChartRenderer``.

## Alias `BaseChart`

Re-exported from [`parrot.outputs.formats.chart.BaseChart`](API-Reference-parrot.outputs.formats.chart).

## Attribute `DEFAULT_ROW_LIMIT`

Type: `int`

## Alias `OutputMode`

Re-exported from [`parrot.models.outputs.OutputMode`](API-Reference-parrot.models.outputs).

## Attribute `STRUCTURED_TABLE_SYSTEM_PROMPT`

## Alias `StructuredOutputBase`

Re-exported from [`parrot.outputs.formats.structured_base.StructuredOutputBase`](API-Reference-parrot.outputs.formats.structured_base).

## Alias `StructuredTableConfig`

Re-exported from [`parrot.models.outputs.StructuredTableConfig`](API-Reference-parrot.models.outputs).

## Class `StructuredTableRenderer`

Library-agnostic table renderer for the STRUCTURED_TABLE output mode.

Extracts rows deterministically from ``response.data`` / ``response.output``
via :meth:`TableRenderer._extract_data`, derives per-column storage types via
:func:`~parrot.outputs.formats.table_types.base_column_types`, applies the
row-limit, reuses the producer's ``explanation`` from ``response.response``,
and optionally refines ambiguous column format hints via a narrow LLM pass.

The renderer always:

- Sets ``response.data`` to the canonical ``list[dict]`` rows.
- Returns ``(out_without_data, explanation)`` — the structured-table config
  dict with the ``data`` key excluded, paired with the prose explanation.
- Returns ``(None, error_message)`` on any unrecoverable error — never raises.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `row_limit` | `int` | `DEFAULT_ROW_LIMIT` | Maximum rows to include in the response payload. Defaults to 1000. |
| `**kwargs` |  | `{}` | Forwarded to the base renderer. |

### Method `StructuredTableRenderer.render`

Render a structured table configuration from the agent response.

Pipeline:
1. Capture ``explanation`` from ``response.response`` (best-effort).
2. Extract the DataFrame via :meth:`TableRenderer._extract_data`.
3. Derive base column types via :func:`base_column_types`.
4. Serialize rows canonically via :func:`canonical_records` with row-limit.
5. Optionally refine ambiguous columns via LLM (deterministic wins).
6. Build :class:`StructuredTableConfig`; exclude ``data`` from output.
7. Set ``response.data = cfg.data``; return ``(out, explanation)``.

On any error: return ``(None, error_message)`` — never raise.

`render(response: Any, *, environment: str = 'html', row_limit: Optional[int] = None, **kwargs) -> Tuple[Any, Optional[Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `response` | `Any` |  | An AIMessage-like object with ``data``, ``output``, and ``response`` attributes. |
| `environment` | `str` | `'html'` | Rendering environment (unused; kept for protocol compat). |
| `row_limit` | `Optional[int]` | `None` | Override the instance-level row limit for this call. |
| `**kwargs` |  | `{}` | Unused. |

Returns: `Tuple[Any, Optional[Any]]` — Tuple[Any, Optional[Any]]:
- On success: ``(config_dict_without_data, explanation_or_None)``
- On failure: ``(None, error_message_str)``

## Alias `TableColumn`

Re-exported from [`parrot.models.outputs.TableColumn`](API-Reference-parrot.models.outputs).

## Alias `TableRenderer`

Re-exported from [`parrot.outputs.formats.table.TableRenderer`](API-Reference-parrot.outputs.formats.table).

## Alias `base_column_types`

Re-exported from [`parrot.outputs.formats.table_types.base_column_types`](API-Reference-parrot.outputs.formats.table_types).

## Alias `canonical_records`

Re-exported from [`parrot.outputs.formats.table_types.canonical_records`](API-Reference-parrot.outputs.formats.table_types).

## Attribute `logger`

## Alias `register_renderer`

Re-exported from [`parrot.outputs.formats.register_renderer`](API-Reference-parrot.outputs.formats).
