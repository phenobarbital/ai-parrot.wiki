# parrot.knowledge.ontology.concept_catalog.service

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/knowledge/ontology/concept_catalog/service.py)

Concept Catalog Service — sole SQL writer for ontology_concept* tables.

Implements the five-state machine for Concept entities and is_a edges.
All state-changing operations follow strict transactional discipline:
    1. SELECT ... FOR UPDATE row lock.
    2. Validate transition (state machine + invariants).
    3. UPDATE row.
    4. INSERT audit row.
    5. INSERT outbox row.
All within a single transaction.

## Alias `CascadeAlert`

Re-exported from [`parrot.knowledge.ontology.concept_catalog.models.CascadeAlert`](API-Reference-parrot.knowledge.ontology.concept_catalog.models).

## Class `ConceptCatalogService`

Operational truth for per-tenant Concept entities and is_a edges.

All within a single transaction.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pg_pool` | `Any` |  | asyncpg connection pool. |

### Method `ConceptCatalogService.propose_concept`

Propose a new Concept entity.

`propose_concept(tenant_id: str, slug: str, label: str, asserted_by: str, synonyms: list[str] | None = None, description: str | None = None, domain: str | None = None, rationale: str | None = None) -> UUID`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str` |  | Tenant owning this concept. |
| `slug` | `str` |  | Tenant-local slug identifier. |
| `label` | `str` |  | Human-readable display label. |
| `asserted_by` | `str` |  | Who is asserting this concept. |
| `synonyms` | `list[str] \| None` | `None` | Optional synonym list. |
| `description` | `str \| None` | `None` | Optional description. |
| `domain` | `str \| None` | `None` | Optional domain tag. |
| `rationale` | `str \| None` | `None` | Optional rationale. |

Returns: `UUID` — UUID of the newly created concept row.

Raises:

- `SynonymConflictError` — If any synonym conflicts with an approved concept.

### Method `ConceptCatalogService.propose_isa_edge`

Propose a new is_a (sub-class) edge.

`propose_isa_edge(tenant_id: str, child_id: UUID, parent_tier: Literal['framework', 'tenant'], parent_ref: str, asserted_by: str, rationale: str | None = None) -> UUID`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str` |  | Tenant owning this edge. |
| `child_id` | `UUID` |  | FK to ontology_concept.id (the sub-concept). |
| `parent_tier` | `Literal['framework', 'tenant']` |  | 'framework' or 'tenant'. |
| `parent_ref` | `str` |  | Framework concept name or tenant UUID as str. |
| `asserted_by` | `str` |  | Who is asserting this edge. |
| `rationale` | `str \| None` | `None` | Optional rationale. |

Returns: `UUID` — UUID of the newly created isa_edge row.

Raises:

- `CycleError` — If this edge would create a cycle in the is_a DAG.
- `InvalidTransitionError` — If parent_tier='tenant' pointing at a framework item.

### Method `ConceptCatalogService.submit_for_review`

Submit a proposed concept or edge for review.

`submit_for_review(target_id: UUID, target_kind: str, actor: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `target_id` | `UUID` |  | UUID of the concept or isa_edge. |
| `target_kind` | `str` |  | 'concept' or 'isa_edge'. |
| `actor` | `str` |  | Who is submitting. |

Raises:

- `InvalidTransitionError` — If not in 'proposed' state.

### Method `ConceptCatalogService.approve`

Approve a proposed or pending_review concept/edge.

For is_a edges, runs cycle detection on approve to protect against
concurrent proposals.

`approve(target_id: UUID, target_kind: str, actor: str, reason: str | None = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `target_id` | `UUID` |  | UUID of the concept or isa_edge. |
| `target_kind` | `str` |  | 'concept' or 'isa_edge'. |
| `actor` | `str` |  | Who is approving. |
| `reason` | `str \| None` | `None` | Optional rationale. |

Raises:

- `InvalidTransitionError` — If not in a state that allows approval.
- `CycleError` — If approving this is_a edge would create a cycle.

### Method `ConceptCatalogService.reject`

Reject a proposed or pending_review concept/edge.

`reject(target_id: UUID, target_kind: str, actor: str, reason: str | None = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `target_id` | `UUID` |  | UUID of the concept or isa_edge. |
| `target_kind` | `str` |  | 'concept' or 'isa_edge'. |
| `actor` | `str` |  | Who is rejecting. |
| `reason` | `str \| None` | `None` | Optional rationale. |

### Method `ConceptCatalogService.deprecate`

Deprecate an approved concept or edge.

For concepts, queries the operational topic_authority table for any
edges referencing this concept and returns a CascadeAlert. If the
operational table doesn't exist yet (FEAT-topic-authority-operational
not landed), returns None.

`deprecate(target_id: UUID, target_kind: str, actor: str, reason: str | None = None) -> CascadeAlert | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `target_id` | `UUID` |  | UUID of the concept or isa_edge. |
| `target_kind` | `str` |  | 'concept' or 'isa_edge'. |
| `actor` | `str` |  | Who is deprecating. |
| `reason` | `str \| None` | `None` | Optional rationale. |

Returns: `CascadeAlert | None` — CascadeAlert if target_kind == 'concept', else None.

### Method `ConceptCatalogService.restore`

Restore a deprecated or rejected concept/edge to proposed state.

`restore(target_id: UUID, target_kind: str, actor: str, reason: str | None = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `target_id` | `UUID` |  | UUID of the concept or isa_edge. |
| `target_kind` | `str` |  | 'concept' or 'isa_edge'. |
| `actor` | `str` |  | Who is restoring. |
| `reason` | `str \| None` | `None` | Optional rationale. |

### Method `ConceptCatalogService.modify_metadata`

Update mutable metadata on an approved concept (synonyms, description, domain).

Slug and label are immutable after approval.

`modify_metadata(concept_id: UUID, actor: str, synonyms: list[str] | None = None, description: str | None = None, domain: str | None = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `concept_id` | `UUID` |  | UUID of the concept. |
| `actor` | `str` |  | Who is making the change. |
| `synonyms` | `list[str] \| None` | `None` | New synonym list (replaces existing). |
| `description` | `str \| None` | `None` | New description. |
| `domain` | `str \| None` | `None` | New domain tag. |

Raises:

- `InvalidTransitionError` — If concept is not in 'approved' state.
- `SynonymConflictError` — If new synonyms conflict with other approved concepts.

### Method `ConceptCatalogService.get_live_concepts`

Return all approved concepts for a tenant.

`get_live_concepts(tenant_id: str, domain: str | None = None) -> list[ConceptRow]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str` |  | Tenant to query. |
| `domain` | `str \| None` | `None` | Optional domain filter. |

Returns: `list[ConceptRow]` — List of ConceptRow objects with state='approved'.

### Method `ConceptCatalogService.get_concept_by_id`

Fetch a single concept by its primary key.

S4 fix: replaces the anti-pattern of fetching all concepts and filtering
by ID in the HTTP layer.

`get_concept_by_id(tenant_id: str, concept_id: UUID) -> ConceptRow | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str` |  | Tenant owning the concept (used for access-scoping). |
| `concept_id` | `UUID` |  | UUID primary key of the concept. |

Returns: `ConceptRow | None` — ConceptRow if found, else None.

### Method `ConceptCatalogService.get_isa_subgraph`

Return the is_a ancestor/descendant subgraph for a concept.

`get_isa_subgraph(tenant_id: str, concept_id: UUID) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str` |  | Tenant to query. |
| `concept_id` | `UUID` |  | Root concept UUID. |

Returns: `dict[str, Any]` — Dict with 'concept_id', 'ancestors', and 'descendants' lists.

### Method `ConceptCatalogService.get_history`

Return the audit trail for a concept or isa_edge.

`get_history(target_id: UUID, target_kind: str) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `target_id` | `UUID` |  | UUID of the concept or isa_edge. |
| `target_kind` | `str` |  | 'concept' or 'isa_edge'. |

Returns: `list[dict[str, Any]]` — List of audit entries ordered by occurred_at DESC.

## Alias `ConceptRow`

Re-exported from [`parrot.knowledge.ontology.concept_catalog.models.ConceptRow`](API-Reference-parrot.knowledge.ontology.concept_catalog.models).

## Alias `CycleError`

Re-exported from [`parrot.knowledge.ontology.exceptions.CycleError`](API-Reference-parrot.knowledge.ontology.exceptions).

## Alias `InvalidTransitionError`

Re-exported from [`parrot.knowledge.ontology.exceptions.InvalidTransitionError`](API-Reference-parrot.knowledge.ontology.exceptions).

## Alias `IsaEdgeRow`

Re-exported from [`parrot.knowledge.ontology.concept_catalog.models.IsaEdgeRow`](API-Reference-parrot.knowledge.ontology.concept_catalog.models).

## Alias `SynonymConflictError`

Re-exported from [`parrot.knowledge.ontology.exceptions.SynonymConflictError`](API-Reference-parrot.knowledge.ontology.exceptions).
