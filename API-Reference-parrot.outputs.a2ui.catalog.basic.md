# parrot.outputs.a2ui.catalog.basic

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/outputs/a2ui/catalog/basic/__init__.py)

``parrot.outputs.a2ui.catalog.basic`` — vendored official A2UI v1.0 spec.

Ships the six official JSON Schema documents from
``google/A2UI@90157ec10f36cf8e192daa71c95d2684af20c756``
(``specification/v1_0/{catalogs/basic/catalog,json/common_types,
json/agent_to_renderer,json/renderer_to_agent,json/catalog_definition,
json/agent_capabilities}.json``), pinned by commit SHA, plus a
:func:`schema_registry` that resolves every ``$ref`` between them.

This is the ONLY module in ``parrot.outputs.a2ui`` that is allowed to depend
on the exact upstream document shapes — everything else (models, catalog
validation) is verified against these vendored copies, never fetched live.
:func:`load_spec` is the single read path; :func:`schema_registry` builds
the ``referencing.Registry`` jsonschema validators need.

One-way import rule (G8): this module MUST NEVER import from
``parrot.bots``, ``parrot.clients``, agents, or DatasetManager.

## Attribute `BASIC_CATALOG_ID`

## Attribute `SPEC_COMMIT`

## Attribute `SPEC_FILES`

Type: `dict[SpecName, str]`

## Attribute `SpecName`

## Function `basic_components`

Return the :class:`ComponentDefinition` of every registered primitive.

Ensures the 18 primitives are registered (idempotent — ``register_component``
just overwrites the same entry) before listing them.

`basic_components() -> list`

Returns: `list` — The 18 Basic Catalog primitives' definitions, filtered from the full catalog registry.

## Function `basic_functions`

Return the :class:`FunctionDefinition` of every official Basic Catalog function.

Source of truth: the vendored ``catalog.json``'s ``functions`` object
(TASK-2537's ``FunctionEvaluator`` implements their behavior; this just
exposes their metadata). Also registers each into the catalog's function
registry (idempotent — mirrors :func:`basic_components`'s registration
side effect).

`basic_functions() -> list[FunctionDefinition]`

Returns: `list[FunctionDefinition]` — The 14 Basic Catalog functions' definitions (name-sorted).

## Function `load_spec`

Load one of the six vendored, SHA-pinned A2UI v1.0 JSON Schemas.

`load_spec(name: SpecName) -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `SpecName` |  | One of ``"catalog"``, ``"common_types"``, ``"agent_to_renderer"``, ``"renderer_to_agent"``, ``"catalog_definition"``, ``"agent_capabilities"``. |

Returns: `dict` — The parsed JSON Schema document. Cached — treat the result as read-only; callers must not mutate it.

Raises:

- `ValueError` — If ``name`` is not a recognized spec name.

## Function `schema_registry`

Build a ``referencing.Registry`` resolving every vendored ``$ref``.

Registers all six vendored documents under their own ``$id``, plus the
basic catalog a second time under the ``"catalog.json"`` relative-ref
alias the message schemas actually resolve against (see
``_CATALOG_ALIAS_ID``).

Cached (TASK-2548 — the p50<50ms ``validate_envelope``/``validate_message``
benchmark, spec §5 "Rendimiento"): a ``referencing.Registry`` built purely
from :func:`load_spec`'s own already-cached, read-only documents is itself
immutable and safe to reuse across calls — rebuilding it on every single
``validate_message`` call (as before) dominated the benchmark's runtime.

`schema_registry() -> Registry`

Returns: `Registry` — A ``referencing.Registry`` ready to back a ``jsonschema.Draft202012Validator``.
