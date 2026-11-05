# parrot_tools.procedures.retrieval

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot-tools/src/parrot_tools/procedures/retrieval.py)

Deterministic, authorized retrieval over the procedures graph (FEAT-601 M10).

## Class `AuthorizationDenied`

A protected operation was refused before it happened.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `reason` | `str` |  |  |
| `pattern` | `Optional[str]` | `None` |  |

## Attribute `CURATOR_ROLE`

## Class `Clarification`

A typed request for information that deterministic resolution lacks.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `reason` | `str` |  |  |
| `candidates` | `list[EquipmentRef \| ProcedureRef]` |  |  |
| `pattern` | `str \| None` | `None` |  |

## Attribute `PATTERNS`

Type: `tuple[str, ...]`

## Class `PatternPlan`

A classified question with its resolved graph bind values.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `pattern` | `str` |  |  |
| `bind_vars` | `dict[str, Any]` |  |  |
| `manual_id` | `str \| None` | `None` |  |
| `procedure_id` | `str \| None` | `None` |  |
| `step_order` | `int \| None` | `None` |  |
| `as_of` | `date \| None` | `None` |  |

## Class `ProcedureRetrieval`

Authorized deterministic catalog, graph, and PageIndex retrieval.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `catalog` | `ManualCatalogStore` |  |  |
| `graph_store` | `Any` |  |  |
| `tenant_context` | `Any` |  |  |
| `ontology` | `Any` |  |  |
| `authorization` | `Any` |  |  |
| `pageindex` | `Any \| None` | `None` |  |
| `today` | `Callable[[], date]` | `date.today` |  |

### Method `ProcedureRetrieval.authorize`

Enforce authentication, matching tenant, and role access before every read.

`authorize(context: RequestContext, *, pattern: Optional[str] = None, curator_only: bool = False) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `context` | `RequestContext` |  |  |
| `pattern` | `Optional[str]` | `None` |  |
| `curator_only` | `bool` | `False` |  |

### Method `ProcedureRetrieval.resolve_equipment`

Resolve exactly one equipment reference through the tenant catalog.

`resolve_equipment(text: str, context: RequestContext) -> EquipmentRef | Clarification`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |
| `context` | `RequestContext` |  |  |

Returns: `EquipmentRef | Clarification`

### Method `ProcedureRetrieval.resolve_procedure`

Resolve one active procedure without allowing a caller to choose ties.

`resolve_procedure(text: str, equipment: EquipmentRef | None, context: RequestContext) -> ProcedureRef | Clarification`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |
| `equipment` | `EquipmentRef \| None` |  |  |
| `context` | `RequestContext` |  |  |

Returns: `ProcedureRef | Clarification`

### Method `ProcedureRetrieval.plan`

Classify and resolve every required graph bind, otherwise request clarification.

`plan(question: str, context: RequestContext) -> PatternPlan | Clarification`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `question` | `str` |  |  |
| `context` | `RequestContext` |  |  |

Returns: `PatternPlan | Clarification`

### Method `ProcedureRetrieval.execute`

Run a graph plan and select the manual revision active on its effective date.

`execute(plan: PatternPlan, context: RequestContext) -> RetrievalResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `plan` | `PatternPlan` |  |  |
| `context` | `RequestContext` |  |  |

Returns: `RetrievalResult`

### Method `ProcedureRetrieval.execute_graph`

Authorize and execute exactly one ontology allowlisted traversal.

`execute_graph(plan: PatternPlan, context: RequestContext) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `plan` | `PatternPlan` |  |  |
| `context` | `RequestContext` |  |  |

Returns: `list[dict[str, Any]]`

### Method `ProcedureRetrieval.fallback_lookup`

Perform an authorized, LLM-free PageIndex search over a manual tree.

`fallback_lookup(question: str, manual_id: str, context: RequestContext) -> RetrievalResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `question` | `str` |  |  |
| `manual_id` | `str` |  |  |
| `context` | `RequestContext` |  |  |

Returns: `RetrievalResult`

### Method `ProcedureRetrieval.pattern_for`

Return only an ontology-declared traversal pattern, never caller-provided AQL.

`pattern_for(pattern: str) -> TraversalPattern`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pattern` | `str` |  |  |

Returns: `TraversalPattern`

## Attribute `READ_ROLES`

Type: `frozenset[str]`

## Class `RequestContext`

The trusted identity for one request, built by the transport adapter.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `authenticated` | `bool` |  |  |
| `tenant_id` | `str` |  |  |
| `user_id` | `str` |  |  |
| `employee_id` | `str \| None` | `None` |  |
| `roles` | `frozenset[str]` | `frozenset()` |  |
| `channel` | `str \| None` | `None` |  |
| `session_id` | `str \| None` | `None` |  |
| `equipment_serial` | `str \| None` | `None` |  |
| `equipment_model` | `str \| None` | `None` |  |

## Class `RetrievalResult`

Deterministic output for a single manual revision.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `pattern` | `str` |  |  |
| `rows` | `list[dict[str, Any]]` |  |  |
| `manual` | `ManualCard \| None` | `None` |  |
| `revision` | `ManualVersion \| None` | `None` |  |
| `fallback_sections` | `list[dict[str, Any]]` |  |  |

## Function `classify`

Return the first ordered trigger match, or ``None`` to fail closed.

`classify(question: str) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `question` | `str` |  |  |

Returns: `str | None`

## Attribute `logger`
