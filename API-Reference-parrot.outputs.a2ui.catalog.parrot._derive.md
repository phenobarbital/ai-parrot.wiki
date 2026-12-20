# parrot.outputs.a2ui.catalog.parrot._derive

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/outputs/a2ui/catalog/parrot/_derive.py)

Derive parrot-catalog component schemas from the structured config models.

FEAT-473 (G2 — schema parity by construction, brainstorm Option D): the
``Chart``/``DataTable``/``Map`` parrot-catalog schemas are generated at
import time from ``StructuredChartConfig``/``StructuredTableConfig``/
``StructuredMapConfig.model_json_schema(by_alias=True)`` instead of being
hand-maintained, so every config field is representable on the wire, by
construction.

Two adjustments on top of the raw Pydantic schema:

* the INPUT-ONLY row fields (``data``, and ``datasets`` for maps) are
  replaced by the data-model binding descriptor (``{"path": "/pointer"}``);
* Pydantic-generated ``title`` annotations are stripped (noise for the wire
  schema) while ``$defs`` (``MapLayer``, ``MapViewport``, ``MapQuery``,
  ``MapColumn``, ``TableColumn``) are KEPT verbatim — verified valid against
  the vendored ``catalog_definition.json`` (spike 2026-08-29).

A handful of config fields (``StructuredTableConfig.total_rows``/
``truncated``) have no Pydantic ``alias`` set, so ``by_alias=True`` leaves
them in ``snake_case``. Rather than touch the config models (out of scope —
spec §1 Non-Goals), any remaining top-level ``snake_case`` property name is
converted to ``camelCase`` here, matching the wire convention used
everywhere else.

## Function `derive_schema`

Derive a parrot-catalog component ``SCHEMA`` from a config model.

`derive_schema(model: type[BaseModel], *, binding_fields: Sequence[str], required: Sequence[str] = ()) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `model` | `type[BaseModel]` |  | The ``StructuredXConfig`` Pydantic model to derive from. |
| `binding_fields` | `Sequence[str]` |  | Top-level field names that are INPUT-ONLY row/feature lists (e.g. ``("data",)`` or ``("data", "datasets")``) — replaced by the data-model binding descriptor instead of their raw (array) schema. |
| `required` | `Sequence[str]` | `()` | Override for the schema's ``required`` list. When empty (default), the model's own computed ``required`` list is kept (camelCased, binding fields excluded — they are never required). |

Returns: `dict[str, Any]` — A JSON-Schema dict: Pydantic ``title`` annotations stripped, ``$defs`` kept verbatim, binding fields replaced, remaining property names camelCased.
