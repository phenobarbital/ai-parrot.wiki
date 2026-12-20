# parrot.knowledge.ontology.schema

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/knowledge/ontology/schema.py)

Pydantic v2 models for ontology YAML validation and runtime representation.

These models define the complete schema for the composable ontology YAML system:
base → domain → client layers, merged into a single MergedOntology at runtime.

## Class `AuthorizationRule`

Single declarative authorization rule for an intent pattern.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `rule` | `Literal['target_is_self', 'target_in_management_chain', 'has_role', 'same_department', 'always']` |  |  |
| `role` | `str \| None` | `None` |  |
| `description` | `str \| None` | `None` |  |

## Class `AuthorizationSpec`

Declarative authorization specification for a traversal pattern.

Rules are evaluated with OR semantics: the first matching rule allows access.
If no rule matches and ``default_deny=True``, access is denied.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `rules` | `list[AuthorizationRule]` |  |  |
| `default_deny` | `bool` | `True` |  |

## Class `ContextEnvelope`

Wraps EnrichedContext with state-specific fields for non-happy paths.

Introduced by FEAT-158 to widen the return type of
``OntologyRAGMixin.ontology_process`` so all code paths — happy, ambiguous,
denied, auth-required, render-error, tool-failed — share a single return
type.

Callers previously reading ``result.graph_context`` directly must migrate
to ``result.context.graph_context`` (``context`` is ``None`` for non-``ok``
states).

States:
- ``ok``: Pipeline completed successfully; ``context`` is populated.
- ``ambiguous``: EntityResolver found multiple candidates for a required
  rule; ``clarification`` carries ``rule``, ``mention``, and
  ``candidates``.
- ``entity_not_found``: EntityResolver found no candidates for a required
  rule; ``error`` carries the rule name.
- ``denied``: AuthorizationChecker denied access; ``denial_reason`` is set.
- ``auth_required``: Tool raised ``AuthorizationRequired``; ``auth_prompt``
  carries ``auth_url``, ``provider``, and ``scopes``.
- ``render_error``: Jinja2 template rendering failed (``StrictUndefined``);
  ``error`` carries the template field name and message.
- ``tool_failed``: Tool invocation raised an unexpected exception;
  ``error`` carries the message.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `state` | `Literal['ok', 'disabled', 'not_configured', 'ambiguous', 'entity_not_found', 'denied', 'auth_required', 'render_error', 'tool_failed']` |  |  |
| `context` | `EnrichedContext \| None` | `None` |  |
| `clarification` | `dict[str, Any] \| None` | `None` |  |
| `denial_reason` | `str \| None` | `None` |  |
| `auth_prompt` | `dict[str, Any] \| None` | `None` |  |
| `tool_result` | `dict[str, Any] \| None` | `None` |  |
| `error` | `str \| None` | `None` |  |

## Class `DiscoveryConfig`

Configuration for how relations are discovered in source data.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `strategy` | `Literal['field_match', 'ai_assisted', 'composite']` | `'field_match'` |  |
| `rules` | `list[DiscoveryRule]` |  |  |

## Class `DiscoveryRule`

Rule for discovering relationships between entities in source data.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `source_field` | `str` |  |  |
| `target_field` | `str` |  |  |
| `match_type` | `Literal['exact', 'fuzzy', 'ai_assisted', 'composite']` | `'exact'` |  |
| `threshold` | `float` | `0.85` |  |
| `description` | `str \| None` | `None` |  |

## Class `EnrichedContext`

Enriched context returned by the ontology pipeline.

Contains structural (graph) and semantic (vector) information that
the agent uses to augment its LLM prompt.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | `str` | `'none'` |  |
| `graph_context` | `list[dict[str, Any]] \| None` | `None` |  |
| `vector_context` | `list[dict[str, Any]] \| None` | `None` |  |
| `tool_hint` | `str \| None` | `None` |  |
| `intent` | `ResolvedIntent \| None` | `None` |  |
| `metadata` | `dict[str, Any]` |  |  |

### Method `EnrichedContext.to_cache`

Serialize to JSON string for Redis caching.

`to_cache() -> str`

Returns: `str` — JSON string representation.

### Method `EnrichedContext.from_cache`

Deserialize from cached JSON string.

`from_cache(cached: str) -> EnrichedContext`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cached` | `str` |  | JSON string from Redis. |

Returns: `EnrichedContext` — EnrichedContext instance.

## Class `EntityDef`

Definition of a vertex collection (entity) in the ontology.

When ``extend`` is True, this entity definition is merged with a parent
layer's definition of the same entity. Properties and vectorize fields
are concatenated; source is overridden.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `collection` | `str \| None` | `None` |  |
| `source` | `str \| None` | `None` |  |
| `key_field` | `str \| None` | `None` |  |
| `properties` | `list[dict[str, PropertyDef]]` |  |  |
| `vectorize` | `list[str]` |  |  |
| `extend` | `bool` | `False` |  |

### Method `EntityDef.get_property_names`

Return the set of all property names defined on this entity.

`get_property_names() -> set[str]`

Returns: `set[str]`

## Class `EntityExtractionRule`

Rule describing how to extract and resolve a named entity from a query.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `str` |  |  |
| `resolver` | `Literal['exact_id_match', 'fuzzy_name_match', 'ai_assisted', 'hybrid_concept_match']` |  |  |
| `scope` | `Literal['same_tenant', 'same_department', 'anywhere']` | `'same_tenant'` |  |
| `ambiguity_strategy` | `Literal['ask_user', 'pick_first', 'use_context', 'fail', 'rerank_by_authority']` | `'ask_user'` |  |
| `required` | `bool` | `True` |  |
| `description` | `str \| None` | `None` |  |

## Class `GovernanceDef`

Entities for policies, knowledge and optional group titles, plus operation groups.

``group_entity=None`` means titles fall back to the YAML group id. When set, its entity's
``key_field`` stores that id and ``group_title_field`` names the declared title property.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `policy_entity` | `str` |  |  |
| `knowledge_entity` | `str` |  |  |
| `group_entity` | `str \| None` | `None` |  |
| `group_title_field` | `str` | `'title'` |  |
| `principal` | `PrincipalDef \| None` | `None` |  |
| `groups` | `dict[str, str]` |  |  |

## Class `MergedOntology`

Fully resolved ontology after merging all YAML layers.

This is the runtime representation used by the intent resolver,
graph store, and mixin.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `version` | `str` |  |  |
| `entities` | `dict[str, EntityDef]` |  |  |
| `relations` | `dict[str, RelationDef]` |  |  |
| `traversal_patterns` | `dict[str, TraversalPattern]` |  |  |
| `search_views` | `dict[str, SearchViewDef]` |  |  |
| `planes` | `dict[str, PlaneDef]` |  |  |
| `operations` | `dict[str, OperationDef]` |  |  |
| `governance` | `GovernanceDef \| None` | `None` |  |
| `layers` | `list[str]` |  |  |
| `merge_timestamp` | `datetime` |  |  |

### Method `MergedOntology.get_entity_collections`

Return all vertex collection names.

`get_entity_collections() -> list[str]`

Returns: `list[str]`

### Method `MergedOntology.get_edge_collections`

Return all edge collection names.

`get_edge_collections() -> list[str]`

Returns: `list[str]`

### Method `MergedOntology.get_vectorizable_fields`

Return fields that should be embedded in PgVector for an entity.

`get_vectorizable_fields(entity_name: str) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `entity_name` | `str` |  | Name of the entity. |

Returns: `list[str]` — List of field names to vectorize.

### Method `MergedOntology.build_schema_prompt`

Generate a natural language description of the ontology for the LLM.

This is injected into the system prompt so the LLM understands what
entities and relations are available for graph queries.

`build_schema_prompt() -> str`

Returns: `str` — Formatted string describing the ontology schema.

## Class `OntologyDefinition`

Root model for a single ontology YAML layer.

Each YAML file is parsed into this model. Multiple OntologyDefinition
instances are then merged by OntologyMerger to produce a MergedOntology.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `version` | `str` | `'1.0'` |  |
| `extends` | `str \| None` | `None` |  |
| `description` | `str \| None` | `None` |  |
| `entities` | `dict[str, EntityDef]` |  |  |
| `relations` | `dict[str, RelationDef]` |  |  |
| `traversal_patterns` | `dict[str, TraversalPattern]` |  |  |
| `search_views` | `dict[str, SearchViewDef]` |  |  |
| `planes` | `dict[str, PlaneDef]` |  |  |
| `operations` | `dict[str, OperationDef]` |  |  |
| `governance` | `GovernanceDef \| None` | `None` |  |

## Class `OperationDef`

Contract of one governed operation (YAML ``operations.<id>``).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `group` | `str` |  |  |
| `description` | `str` |  |  |
| `skill` | `str \| None` | `None` |  |
| `tools` | `list[ToolGrant]` |  |  |

## Class `PlaneDef`

One knowledge plane declared by an ontology layer (FEAT-1008).

kind 'graph': an ontology graph store (a registered backend name); several graph planes
form owner layers ordered by `precedence`. kind 'wiki': a built wikitoolkit page plane,
read-only, addressed like a WikiNamespaceConfig. kind 'schema': a schema plane directory.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `Literal['graph', 'wiki', 'schema']` |  |  |
| `owner` | `str` |  |  |
| `required` | `bool` | `True` |  |
| `backend` | `str` | `'sqlite'` |  |
| `options` | `dict[str, Any]` |  |  |
| `options_env` | `dict[str, str]` |  |  |
| `tenant` | `str` | `'{tenant}'` |  |
| `precedence` | `int` | `0` |  |
| `collections` | `list[str] \| None` | `None` |  |
| `writable` | `bool` | `False` |  |
| `wiki` | `dict[str, Any] \| None` | `None` |  |
| `path` | `str \| None` | `None` |  |

## Class `PrincipalDef`

Which entity represents the authenticated caller and how to find it.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `entity` | `str` |  |  |
| `user_field` | `str` | `'user_id'` |  |
| `display_fields` | `list[str]` |  |  |

## Class `PropertyDef`

Single property definition for an entity.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `Literal['string', 'int', 'float', 'boolean', 'date', 'list', 'dict', 'plane_ref']` |  |  |
| `required` | `bool` | `False` |  |
| `unique` | `bool` | `False` |  |
| `default` | `Any` | `None` |  |
| `enum` | `list[str] \| None` | `None` |  |
| `description` | `str \| None` | `None` |  |

## Class `RelationDef`

Definition of an edge collection (relation) in the ontology.

Uses ``from`` and ``to`` as YAML keys via aliases.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `from_entity` | `str` |  |  |
| `to_entity` | `str` |  |  |
| `edge_collection` | `str` |  |  |
| `properties` | `list[dict[str, PropertyDef]]` |  |  |
| `discovery` | `DiscoveryConfig` |  |  |

## Class `ResolvedIntent`

Result of intent resolution.

New optional fields (FEAT-158):
- ``resolved_entities``: Mapping from rule name to resolved ``_id``.
- ``tool_call``: Tool invocation spec from the matched pattern.
- ``denial_reason``: Human-readable reason for authorization denial.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `action` | `Literal['graph_query', 'vector_only']` |  |  |
| `pattern` | `str \| None` | `None` |  |
| `query` | `str \| None` | `None` |  |
| `dialect` | `str` | `'aql'` |  |
| `params` | `dict[str, Any]` |  |  |
| `collection_binds` | `dict[str, str]` |  |  |
| `post_action` | `str` | `'none'` |  |
| `post_query` | `str \| None` | `None` |  |
| `source` | `str` | `'none'` |  |
| `resolved_entities` | `dict[str, str]` |  |  |
| `tool_call` | `ToolCallSpec \| None` | `None` |  |
| `denial_reason` | `str \| None` | `None` |  |

## Class `SearchViewDef`

Declarative ArangoSearch view definition (FEAT-449 R15).

The view NAME is the dict key under ``search_views:`` in the ontology
YAML — there is no ``name`` field here, so there is no risk of the
key and an internal name field drifting apart.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `links` | `list[SearchViewLink]` |  |  |

## Class `SearchViewField`

One indexed field within a ``SearchViewLink`` (FEAT-449 R15).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  |  |
| `analyzers` | `list[str]` |  |  |

## Class `SearchViewLink`

One entity link within a ``SearchViewDef`` (FEAT-449 R15).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `entity` | `str` |  |  |
| `fields` | `list[SearchViewField]` |  |  |

## Class `TenantContext`

Runtime context for a specific tenant.

Created by TenantOntologyManager and passed through the entire pipeline.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str` |  |  |
| `arango_db` | `str` |  |  |
| `pgvector_schema` | `str` |  |  |
| `ontology` | `MergedOntology` |  |  |

## Class `ToolCallSpec`

Specification for a tool invocation after graph traversal.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `toolkit` | `str` |  |  |
| `method` | `str` |  |  |
| `credential_mode` | `Literal['requesting_user', 'service_account', 'agent_owner']` | `'requesting_user'` |  |
| `parameters` | `dict[str, Any]` |  |  |
| `result_binding` | `str` |  |  |
| `empty_team_behavior` | `Literal['short_circuit', 'call_anyway', 'fail']` | `'short_circuit'` |  |

## Class `ToolGrant`

One tool an operation grants, with its declarative guards.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `toolkit` | `str` |  |  |
| `method` | `str` |  |  |
| `allowed_from` | `dict[str, str]` |  |  |
| `principal_argument` | `str \| None` | `None` |  |
| `max_rows_argument` | `str \| None` | `None` |  |
| `guards` | `list[str]` |  |  |

## Class `TraversalPattern`

Predefined graph traversal pattern for a known query type.

Traversal patterns are the "fast path" — when the user's query matches
a trigger_intent keyword, the system skips LLM intent detection and
executes the AQL template directly.

New optional sections (FEAT-158):
- ``entity_extraction``: Named entity rules keyed by rule name.
- ``authorization``: Declarative access rules for this pattern.
- ``tool_call``: Tool invocation spec run after graph traversal.

Patterns without new sections load unchanged (backwards compatible).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `description` | `str` |  |  |
| `trigger_intents` | `list[str]` |  |  |
| `query_template` | `str` |  |  |
| `query_templates` | `dict[str, str]` |  |  |
| `post_action` | `Literal['vector_search', 'tool_call', 'none']` | `'none'` |  |
| `post_query` | `str \| None` | `None` |  |
| `entity_extraction` | `dict[str, EntityExtractionRule]` |  |  |
| `authorization` | `AuthorizationSpec \| None` | `None` |  |
| `tool_call` | `ToolCallSpec \| None` | `None` |  |
| `plane` | `str \| None` | `None` |  |

## Function `merge_link_field`

Expand one ``SearchViewField.path`` into an ArangoSearch link ``fields`` dict.

Pure, schema-level grammar for ``SearchViewField.path`` (FEAT-449
R15) — lives alongside the models it operates on so both
``merger.py`` (merge-time validation) and ``graph_store.py``
(provisioning) share one source of truth without either importing a
"private" helper from the other.

ArangoSearch auto-expands array elements under a nested link — no
``trackListPositions`` in v1 (view match positions are never used for
spans; spans always slice the stored payload).

`merge_link_field(fields: dict[str, Any], path: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `fields` | `dict[str, Any]` |  | The ``fields`` sub-dict of a view link's properties, mutated in place. |
| `path` | `str` |  | The field path from ``SearchViewField.path``. |

Raises:

- `ValueError` — If ``path`` uses more than one nesting level (e.g.
``"a[*].b[*].c"``) or is otherwise malformed.

## Function `view_properties_match`

Whether a live ArangoSearch view's declared ``links`` match ``properties``.

Compares only the ``links`` sub-dict we declare (``analyzers`` as sets,
``fields`` structurally) — extra server-added keys (e.g.
``includeAllFields``, ``storeValues``) are tolerated.

`view_properties_match(existing: dict[str, Any], properties: dict[str, Any]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `existing` | `dict[str, Any]` |  | The view description returned by ``connection.view(name)``. |
| `properties` | `dict[str, Any]` |  | The properties this store would provision. |

Returns: `bool` — ``True`` when every declared link's analyzers and fields already match the live view.
