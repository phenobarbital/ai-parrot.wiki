# parrot.knowledge.ontology.merger

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/knowledge/ontology/merger.py)

Multi-layer YAML ontology composition engine.

Merges base → domain → client ontology layers into a single MergedOntology
with deterministic rules for entity extension, relation concatenation, and
traversal pattern overrides.

## Alias `EntityDef`

Re-exported from [`parrot.knowledge.ontology.schema.EntityDef`](API-Reference-parrot.knowledge.ontology.schema).

## Alias `FrameworkOverrideError`

Re-exported from [`parrot.knowledge.ontology.exceptions.FrameworkOverrideError`](API-Reference-parrot.knowledge.ontology.exceptions).

## Alias `GovernanceDef`

Re-exported from [`parrot.knowledge.ontology.schema.GovernanceDef`](API-Reference-parrot.knowledge.ontology.schema).

## Alias `MergedOntology`

Re-exported from [`parrot.knowledge.ontology.schema.MergedOntology`](API-Reference-parrot.knowledge.ontology.schema).

## Alias `OntologyDefinition`

Re-exported from [`parrot.knowledge.ontology.schema.OntologyDefinition`](API-Reference-parrot.knowledge.ontology.schema).

## Alias `OntologyIntegrityError`

Re-exported from [`parrot.knowledge.ontology.exceptions.OntologyIntegrityError`](API-Reference-parrot.knowledge.ontology.exceptions).

## Alias `OntologyMergeError`

Re-exported from [`parrot.knowledge.ontology.exceptions.OntologyMergeError`](API-Reference-parrot.knowledge.ontology.exceptions).

## Class `OntologyMerger`

Merge multiple ontology YAML layers into a single MergedOntology.

Merge rules:

**Entities with extend=True:**
    - properties: concatenated (no name collisions allowed)
    - vectorize: unioned
    - source: overridden (last layer wins)
    - key_field, collection: immutable

**Entities without extend=True:**
    - If entity already exists → OntologyMergeError
    - If entity is new → added

**Relations:**
    - New relation → added (endpoints validated)
    - Same name → from/to immutable, discovery.rules concatenated

**Traversal patterns:**
    - New → added
    - Same name → trigger_intents concatenated (deduped),
      query_template overridden, post_action overridden

### Method `OntologyMerger.merge`

Merge multiple YAML layers sequentially into a MergedOntology.

`merge(yaml_paths: list[Path]) -> MergedOntology`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `yaml_paths` | `list[Path]` |  | Ordered list of YAML file paths (base first, client last). |

Returns: `MergedOntology` — Fully merged and validated MergedOntology.

Raises:

- `OntologyMergeError` — If merge rules are violated.
- `OntologyIntegrityError` — If the final result fails integrity checks.

### Method `OntologyMerger.merge_definitions`

Merge pre-loaded OntologyDefinition objects (no file I/O).

`merge_definitions(definitions: list[OntologyDefinition]) -> MergedOntology`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `definitions` | `list[OntologyDefinition]` |  | Ordered list of OntologyDefinition instances. |

Returns: `MergedOntology` — Fully merged and validated MergedOntology.

### Method `OntologyMerger.merge_with_overlay`

Merge YAML layers + in-memory PG-sourced overlay definitions.

First merges all YAML layers via the standard merge() logic, identifying
the framework layer (first YAML path) whose entity/relation/pattern keys
are immutable. Then merges each overlay definition on top, raising
FrameworkOverrideError if any overlay attempts to redefine a framework item.

Regression safety: when overlay_defs is empty, the output is identical
to merge(yaml_paths).

`merge_with_overlay(yaml_paths: list[Path], overlay_defs: list[OntologyDefinition]) -> MergedOntology`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `yaml_paths` | `list[Path]` |  | Ordered list of YAML file paths (base first, client last). |
| `overlay_defs` | `list[OntologyDefinition]` |  | Ordered list of in-memory OntologyDefinition overlays (e.g. approved PG rows). Applied left-to-right on top of the YAML chain. |

Returns: `MergedOntology` — Fully merged and validated MergedOntology including overlay content.

Raises:

- `FrameworkOverrideError` — An overlay attempts to mutate a framework
entity, relation, or traversal pattern.
- `OntologyMergeError` — If merge rules are violated within the YAML chain.
- `OntologyIntegrityError` — If the final result fails integrity checks.

## Alias `OntologyParser`

Re-exported from [`parrot.knowledge.ontology.parser.OntologyParser`](API-Reference-parrot.knowledge.ontology.parser).

## Alias `OperationDef`

Re-exported from [`parrot.knowledge.ontology.schema.OperationDef`](API-Reference-parrot.knowledge.ontology.schema).

## Alias `PlaneDef`

Re-exported from [`parrot.knowledge.ontology.schema.PlaneDef`](API-Reference-parrot.knowledge.ontology.schema).

## Alias `RelationDef`

Re-exported from [`parrot.knowledge.ontology.schema.RelationDef`](API-Reference-parrot.knowledge.ontology.schema).

## Alias `SearchViewDef`

Re-exported from [`parrot.knowledge.ontology.schema.SearchViewDef`](API-Reference-parrot.knowledge.ontology.schema).

## Alias `ToolGrant`

Re-exported from [`parrot.knowledge.ontology.schema.ToolGrant`](API-Reference-parrot.knowledge.ontology.schema).

## Alias `TraversalPattern`

Re-exported from [`parrot.knowledge.ontology.schema.TraversalPattern`](API-Reference-parrot.knowledge.ontology.schema).

## Attribute `logger`

## Alias `merge_link_field`

Re-exported from [`parrot.knowledge.ontology.schema.merge_link_field`](API-Reference-parrot.knowledge.ontology.schema).
