# parrot.outputs.a2ui.catalog._model

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/outputs/a2ui/catalog/_model.py)

Catalog JSON Schema -> Pydantic model, for ``structured_output`` (FEAT-755).

The emitter advertises a component's schema to the LLM as a Pydantic model rather
than serializing JSON Schema into the prompt. The catalog's schemas are deliberately
loose, and this generator MUST preserve that looseness: a model stricter than its
schema makes a legal config unauthorable, and the failure is invisible.

The opposite direction lives in ``catalog/parrot/_derive.py`` (Pydantic -> schema).

## Function `clear_model_cache`

Drop every cached model (test isolation, pairs with ``unregister_component``).

`clear_model_cache() -> None`

## Function `component_model`

The model to advertise as ``structured_output`` for ``component``.

Returns ``component_cls.SOURCE_MODEL`` verbatim when the component declares one
(only ``Graph`` does in v1 — round-tripping ``GraphSpec`` through ``GRAPH_SCHEMA``
would discard its validators), else generates from ``definition.schema_``.

`component_model(component: str, catalog_id: Optional[str] = None, *, exclude: tuple[str, ...] = ()) -> type[BaseModel]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `component` | `str` |  | The registered component name. |
| `catalog_id` | `Optional[str]` | `None` | Optional catalog id for an exact lookup. |
| `exclude` | `tuple[str, ...]` | `()` | Property names to drop from the generated model (ignored for SOURCE_MODEL). |

Returns: `type[BaseModel]` — The (cached) Pydantic model class.

Raises:

- `KeyError` — If ``component`` is not registered (same contract as ``get_component``).

## Function `model_from_schema`

Build a Pydantic v2 model from a catalog component's JSON Schema.

Every property is Optional unless listed in ``schema["required"]``; each field
carries the schema's ``description`` verbatim; ``extra="allow"`` so a binding
descriptor (``{"path": "/pointer"}``) is accepted in place of any value.

Returns a NEW type on each call — callers cache (see :func:`component_model`).

`model_from_schema(schema: Mapping[str, Any], *, name: str) -> type[BaseModel]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `schema` | `Mapping[str, Any]` |  | The object JSON Schema (``{"type": "object", "properties": ...}``). |
| `name` | `str` |  | The generated model's class name. |

Returns: `type[BaseModel]` — A freshly created Pydantic model class.
