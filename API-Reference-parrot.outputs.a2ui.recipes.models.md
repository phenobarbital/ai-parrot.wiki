# parrot.outputs.a2ui.recipes.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/outputs/a2ui/recipes/models.py)

Recipe data models (Module 1, FEAT-324).

An :class:`InfographicRecipe` is the persisted, replayable "construction
instructions" for an A2UI infographic: dataset bindings, a registered
transform chain, a catalog-component layout (v2, FEAT-470 TASK-2542: props
top-level, ``{"path": ...}`` pointers into ``dataModel``), and a render
profile. Recipes are pure data — never stored or executed code (spec G1).

Core-side, dependency-free (spec G8): pydantic v2 + stdlib + PyYAML only.
This module MUST NEVER import ``parrot.tools.dataset_manager``,
``parrot.bots``, or ``parrot.clients``.

## Class `DataSourceSpec`

A single dataset binding consumed by the recipe's transform chain.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `dataset` | `str` |  | Registered ``DatasetManager`` dataset name. |
| `alias` | `str` |  | Key transforms use to reference the fetched frame. |
| `sql` | `Optional[str]` | `None` | Optional SQL template with ``{param}`` placeholders. |
| `conditions` | `Optional[dict[str, Any]]` | `None` | Optional conditions template (values may contain ``{param}`` placeholders). |
| `force_refresh` | `bool` | `True` | Whether replay must force a fresh fetch (spec G3). |

## Class `InfographicRecipe`

The persisted, replayable construction instructions for an infographic.

Serializes losslessly to/from JSON and YAML for both LLM-frozen and
hand-authored recipes (spec G2).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `schema_version` | `int` | `2` | Recipe schema version (bump on breaking model changes). Defaults to 2 (FEAT-470 TASK-2542 — v2 ``LayoutSpec``, top-level props, ``{"path"}`` bindings). A v1 recipe still constructs/validates (``schema_version=1`` is accepted, just no longer the default); stores auto-migrate it in memory on read (see ``recipes/store.py``/``recipes/migrate.py``). |
| `name` | `str` |  | Unique recipe name, scoped per store/owner. |
| `title` | `str` |  | Human-readable title. |
| `description` | `Optional[str]` | `None` | Optional longer description. |
| `owner` | `Optional[str]` | `None` | User/agent scope owning this recipe. |
| `params` | `list[RecipeParam]` |  | Declared parameters available for ``{param}`` substitution. |
| `data_sources` | `list[DataSourceSpec]` |  | Dataset bindings consumed by the transform chain. |
| `transforms` | `list[TransformStep]` |  | Ordered registered-transformer chain. |
| `layout` | `LayoutSpec` |  | Catalog-component layout with ``$bind`` pointers. |
| `render` | `RenderSpec` |  | Render-profile configuration. |
| `schedule` | `Optional[ScheduleSpec]` | `None` | Optional scheduled-replay configuration (spec G8). |
| `updated_at` | `datetime` |  | Last-write timestamp; set by stores on save (overwrite semantics, spec G5) — not auto-populated by the model itself. |
| `section_descriptor` | `Optional[SectionDescriptor]` | `None` | Optional authoring descriptor (FEAT-326) recording the template + render mode + per-section data contract that produced this recipe. Additive/optional — pre-existing recipes (field absent) still load. NOT a schema-version bump (the store gate is a strict equality on ``SUPPORTED_SCHEMA_VERSION``, so a bump would refuse every legacy recipe). |
| `narrative` | `Optional[NarrativeSpec]` | `None` | Optional declarative narrative step (FEAT-420) — a REFERENCE to a skill name, never code (spec G1). Additive/optional — pre-existing recipes (field absent) still load; a `None` narrator injected into the runner also skips the step entirely (spec criterion G-E). NOT a schema-version bump, same rationale as `section_descriptor`. |

### Method `InfographicRecipe.to_yaml`

Serialize this recipe to a YAML document.

`to_yaml() -> str`

Returns: `str` — A YAML string, lossless round-trip via :meth:`from_yaml`.

### Method `InfographicRecipe.from_yaml`

Deserialize a recipe from a YAML document produced by :meth:`to_yaml`.

`from_yaml(text: str) -> 'InfographicRecipe'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  | YAML document text. |

Returns: `'InfographicRecipe'` — The parsed :class:`InfographicRecipe`.

## Class `LayoutSpec`

The catalog-component definition for the recipe's rendered layout.

v2 (schema_version >= 2, FEAT-470 TASK-2542): catalog properties live
TOP-LEVEL (``extra="allow"``), mirroring the A2UI v1.0 wire
:class:`~parrot.outputs.a2ui.models.Component` shape — NOT nested under a
``properties`` key. Data-model bindings use ``{"path": "/pointer"}`` (the
wire's ``DataBinding`` shape) — never an inline sibling ``"optional"``
key (the wire's own ``DataBinding`` is ``extra="forbid"`` and has no such
key). A binding that may legitimately be absent at run time is instead
listed by its pointer in THIS layout's own
``metadata.extensions.parrot_optional`` (spec criterion G-E), mirroring
how :mod:`parrot.outputs.a2ui.baking` reads the same convention off a
wire ``Component``'s own metadata — consumed by
:class:`~parrot.tools.infographic_recipes.runner.RecipeRunner`'s
bind-pointer bookkeeping (``runner._optional_paths``). A v1 layout
(``{"component", "properties"}`` + legacy ``{"$bind": ...,
"optional": ...}``) is migrated via
:func:`parrot.outputs.a2ui.recipes.migrate.migrate_layout`, which hoists
every promoted binding's ``optional`` marker into ``metadata`` exactly
this way (it reuses :func:`parrot.outputs.a2ui.compat.normalize_legacy_component`,
whose hoisting behavior this docstring describes).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `component` | `str` |  | Catalog component name (e.g. ``"Infographic"``). |
| `child` | `Optional[str]` | `None` | Optional single-child reference, mirroring the wire ``Component.child`` (shape parity with the wire — unused by the current single-node recipe layout). |
| `children` | `Optional[list[Any]]` | `None` | Optional multi-child reference, mirroring the wire ``Component.children`` (shape parity — unused by the current single-node recipe layout). |
| `metadata` | `Optional[ComponentMetadata]` | `None` | Layout-level metadata; ``extensions.parrot_optional`` lists data-model pointers (anywhere in the nested tree) allowed to be absent at run time without aborting the replay. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `props` | `dict[str, Any]` | Every top-level catalog property (everything but ``component``/``child``/``children``). |

## Class `NarrativeSpec`

Declarative narrative step: a REFERENCE to a skill, never code (spec G1).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `skill` | `str` |  | Registered skill name that teaches an LLM to render the facts as prose (e.g. ``"budget-narrative"``). Never a prompt or template string — resolving the skill's content is the narrator's job. |
| `facts_key` | `str` |  | ``data_model`` key holding the deterministic facts to render (typically a transform step's ``output_key``, e.g. ``"narrative_facts"``). |
| `output_key` | `str` | `'narrative'` | ``data_model`` key the generated prose is written to. |

## Class `RecipeParam`

A declared recipe parameter available for ``{param}`` substitution.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Parameter name, referenced as ``{name}`` in templated strings. |
| `default` | `Optional[str]` | `None` | Literal default value, or the name of a built-in relative-date resolver (e.g. ``"current_month"``). ``None`` means no default — the param must be supplied as an override at run time. |
| `description` | `Optional[str]` | `None` | Human-readable description of the parameter's purpose. |

## Class `RecipeRunError`

Structured fail-fast diagnostic for a failed recipe run (spec G4).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `recipe` | `str` |  | Recipe name that failed. |
| `stage` | `Literal['params', 'data', 'gate', 'transform', 'layout', 'render']` |  | The pipeline stage that raised the error. |
| `transformer` | `Optional[str]` | `None` | Offending transformer name, if applicable. |
| `dataset` | `Optional[str]` | `None` | Offending dataset name, if applicable. |
| `missing_columns` | `list[str]` |  | Required columns absent from the input frame. |
| `detail` | `str` |  | Human-readable diagnostic message. |

## Class `RenderSpec`

Render-profile configuration for a recipe.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `profile` | `str` | `'interactive-html'` | Renderer name resolved via ``get_a2ui_renderer()``. |
| `theme` | `Optional[str]` | `None` | Optional theme name. Passed to the resolved renderer's constructor as ``theme=`` when it accepts that parameter (FEAT-493 TASK-2714) — the HTML renderers (``interactive-html``, ``ssr-html``, ``pdf``) do; a renderer without a ``theme`` parameter (e.g. ``echarts``, ``folium-map``, ``adaptive-cards``) ignores this field and constructs exactly as before. On the ``Infographic`` layout branch, this value is ALSO threaded into ``build_infographic(theme=...)`` as an ``Infographic.theme`` prop (unchanged by this task). |
| `layout` | `Optional[str]` | `None` | Optional design-system layout name (e.g. ``"report"``, ``"analytics"``, ``"print"``). Passed to the resolved renderer's constructor as ``layout=`` when it accepts that parameter — same detect-don't-assume rule as ``theme``. ``None`` lets the renderer use its own default (FEAT-493 TASK-2714). |
| `delivery` | `Optional[dict[str, Any]]` | `None` | Optional delivery config (provider/recipients) for ``deliver_artifact``. |

## Class `ScheduleSpec`

Scheduled-replay configuration for a recipe (spec G8).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `principal` | `str` |  | Explicit run-as principal for scheduled replays. Scheduled jobs NEVER run under a server identity — only this principal. |
| `tenant_id` | `Optional[str]` | `None` | Optional tenant/org id for the principal's resolved ``PermissionContext``. Defaults to ``principal`` when unset (see ``parrot.auth.permission.build_principal_context``) — set this explicitly for any multi-tenant PBAC policy keyed on a real tenant id rather than the bare principal string. |
| `roles` | `list[str]` |  | Optional role claims for the principal's resolved ``PermissionContext``. Defaults to none — role-gated PBAC policies will deny scheduled replays until real roles are set here. |

## Class `TransformStep`

A single step in the recipe's registered transform chain.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `transformer` | `str` |  | Registered transformer name (e.g. ``"division_breakdown"``). |
| `inputs` | `list[str]` |  | Data-source aliases and/or prior steps' ``output_key`` values. |
| `params` | `dict[str, Any]` |  | Transformer parameters; string values may contain ``{param}`` placeholders. |
| `output_key` | `str` |  | The ``dataModel`` key that receives this step's result. |

## Class `TransformerManifest`

Discoverable contract for a registered transformer (spec G4 / LLM discovery).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Registered transformer name. |
| `description` | `str` |  | Human-readable description. |
| `requires_columns` | `dict[str, list[str]]` |  | Required input columns keyed by input alias. |
| `params_schema` | `dict[str, Any]` |  | JSON schema of accepted params. |
