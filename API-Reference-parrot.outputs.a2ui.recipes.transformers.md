# parrot.outputs.a2ui.recipes.transformers

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/outputs/a2ui/recipes/transformers.py)

Transformer registry + fail-fast validation gate (Module 2, FEAT-324).

Recipes reference transformations by registered name — never stored/executed
code (spec G1). ``@infographic_transformer`` registers pure functions
``(inputs, params) -> dict`` by decorator side effect at import time,
mirroring :func:`parrot.outputs.a2ui.catalog.register_component`. The
:func:`validate_inputs` gate checks a transform step's declared
``requires_columns`` against real DataFrames BEFORE anything executes
(spec G4), producing a list of :class:`~parrot.outputs.a2ui.recipes.models.RecipeRunError`
diagnostics.

Core-side, dependency-free (spec G8): pandas is allowed here (it is not on
the G8 forbidden-import list — only DatasetManager/agents/LLM clients are).

## Class `RegisteredTransformer`

A registered transformer: its callable plus its discoverable manifest.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `func` | `TransformerFunc` |  |  |
| `manifest` | `TransformerManifest` |  |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `func` | `TransformerFunc` |  | The pure function ``(inputs, params) -> dict`` implementing the transform. |
| `manifest` | `TransformerManifest` | `field(compare=False)` | The :class:`TransformerManifest` describing this transformer for the fail-fast gate and for LLM discovery. |

## Class `TransformerRegistry`

Module-level registry of registered transformers.

Registration is by decorator side effect (import time) — there is no
dynamic import of user-supplied dotted paths, which would reopen the G1
"stored code" hole. Re-registering the SAME function under the same name
is a no-op (idempotent under pytest re-imports); registering a DIFFERENT
function under an already-used name raises.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `builtins_module` | `str \| None` | `None` | Dotted module whose import registers the built-in transformers (side effect). Imported once, lazily, on the first register/get/manifest/list call. ``None`` = no built-ins. |

### Method `TransformerRegistry.register`

Register ``func`` under ``name``.

`register(name: str, func: TransformerFunc, *, requires_columns: dict[str, list[str]] | None = None, description: str = '', params_schema: dict[str, Any] | None = None) -> RegisteredTransformer`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Registered transformer name, referenced by ``TransformStep.transformer``. |
| `func` | `TransformerFunc` |  | The pure function ``(inputs, params) -> dict``. |
| `requires_columns` | `dict[str, list[str]] \| None` | `None` | Required input columns keyed by input alias. |
| `description` | `str` | `''` | Human-readable description (LLM discovery). |
| `params_schema` | `dict[str, Any] \| None` | `None` | JSON schema of accepted params. |

Returns: `RegisteredTransformer` — The stored :class:`RegisteredTransformer`.

Raises:

- `ValueError` — If ``name`` is already registered to a DIFFERENT
function.

### Method `TransformerRegistry.get`

Look up a registered transformer by name.

`get(name: str) -> RegisteredTransformer`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Registered transformer name. |

Returns: `RegisteredTransformer` — class:`RegisteredTransformer`.

Raises:

- `KeyError` — If ``name`` is not registered; lists available names.

### Method `TransformerRegistry.manifest`

Return the :class:`TransformerManifest` for a registered transformer.

`manifest(name: str) -> TransformerManifest`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Registered transformer name. |

Returns: `TransformerManifest` — The transformer's manifest.

Raises:

- `KeyError` — If ``name`` is not registered.

### Method `TransformerRegistry.list`

List manifests for all registered transformers.

`list() -> list[TransformerManifest]`

Returns: `list[TransformerManifest]` — class:`TransformerManifest` per registered transformer.

## Function `infographic_transformer`

Decorator registering a pure transform function under ``name``.

`infographic_transformer(name: str, *, requires_columns: dict[str, list[str]] | None = None, description: str = '', params_schema: dict[str, Any] | None = None) -> Callable[[TransformerFunc], TransformerFunc]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Registered transformer name, referenced by ``TransformStep.transformer``. |
| `requires_columns` | `dict[str, list[str]] \| None` | `None` | Required input columns keyed by input alias (the alias names in ``TransformStep.inputs``, NOT dataset names). |
| `description` | `str` | `''` | Human-readable description (LLM discovery). |
| `params_schema` | `dict[str, Any] \| None` | `None` | JSON schema of accepted params. |

Returns: `Callable[[TransformerFunc], TransformerFunc]` — The decorator, which registers and returns the function unchanged.

## Attribute `transformer_registry`

## Function `validate_inputs`

Validate a transform step's inputs against its registered requirements.

Checks BEFORE the transform runs (spec G4 fail-fast): every input alias
the step references must be present in ``frames``, non-empty, and carry
every column the transformer declares as required for that alias. All
problems are collected (not just the first) so a ``dry_run`` can report
everything at once.

`validate_inputs(step: TransformStep, frames: dict[str, pd.DataFrame], *, recipe_name: str = '') -> list[RecipeRunError]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `step` | `TransformStep` |  | The :class:`TransformStep` about to be executed. |
| `frames` | `dict[str, pd.DataFrame]` |  | Available DataFrames keyed by input alias. |
| `recipe_name` | `str` | `''` | Owning recipe name, echoed into each diagnostic. |

Returns: `list[RecipeRunError]` — A list of :class:`RecipeRunError` (empty if the gate passes).
