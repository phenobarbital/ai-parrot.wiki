# parrot.bots.flows.plan.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/bots/flows/plan/models.py)

ExecutionPlan — declarative, tool-only DAG authored by a thinking model.

A plan is written **once** by a long-context model (planner phase), validated
statically against the live ``ToolManager``, and then executed by
``AgentsFlow`` with **zero LLM tokens in the loop**. Tool payloads are stored
in ``WorkingMemory`` under keys the planner itself chose; only small
``facets`` travel back through ``FlowContext.results``.

Design invariants
-----------------

1. **Tool-only by construction.** ``PlanNode`` carries a ``tool`` name and has
   no ``agent_ref``. A plan therefore cannot contain an agent node, which
   makes the agent → tool → flow → agent recursion structurally impossible
   rather than merely forbidden by a validator.
2. **Payloads never enter a context.** Every node writes its result to
   working memory under ``store_as``; the value published to
   ``FlowContext.results`` is an :class:`ArtifactRef`, not the body.
3. **Guards read facets, never bodies.** ``when`` is a CEL expression
   evaluated against the accumulated facet map, so branching costs nothing.
4. **Cardinality is discovered at run time.** ``for_each`` fans out *inside*
   a single DAG node, so the graph stays static and exportable/checkpointable
   while the item count is only known once the source node has run.

Placeholder conventions (two, deliberately distinct)
----------------------------------------------------

``{nodes.<id>.output}``
    The *small* published value of a prior node — its :class:`ArtifactRef`.
    This is the placeholder syntax already understood by
    ``parrot.bots.flows.crew.tool_node.resolve_templates``.

``{artifacts.<id>}``
    The *full body* stored in working memory. Resolved by the executor
    reading the catalog directly (code, zero token cost). Only legal inside
    ``ForEach.source`` and ``PlanNode.args`` — never published anywhere a
    model can see it.

Keeping the two syntaxes separate makes the expensive reference visible in
the plan text itself.

## Attribute `ARTIFACT_REF_RE`

## Attribute `AnyPlanNode`

## Class `ArtifactRef`

What a node publishes to ``FlowContext.results`` — never the body.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `node_id` | `str` |  | The producing node. |
| `keys` | `List[str]` |  | Working-memory keys written by this node (one, or many under ``for_each``). |
| `entry_type` | `Optional[str]` | `None` | ``WorkingMemory`` entry type of the payload(s). |
| `facets` | `Dict[str, Any]` |  | Small structural values extracted per :class:`FacetSpec`; what ``when`` guards read. |
| `status` | `Literal['ok', 'skipped', 'partial', 'error']` | `'ok'` | ``ok``, ``skipped`` (guard was false), ``partial`` (some items failed under ``on_item_error="collect"``) or ``error``. |
| `item_count` | `Optional[int]` | `None` | Items expanded, for ``for_each`` nodes. |
| `errors` | `List[str]` |  | Per-item or node-level error messages, truncated by the executor. |
| `bytes_stored` | `int` | `0` | Total payload bytes written to working memory — the number that makes rehydration cost visible before it is paid. |
| `versions` | `List[str]` |  | Immutable ``artifact_id@version`` evidence references, one per stored key, in ``keys`` order. Populated **only** when task memory is enabled (FEAT-538): an alias is mutable and is therefore not evidence, so a later overwrite of ``keys`` cannot retroactively change what this run proved. Empty in the legacy configuration, which keeps the alias-only manifest byte-shape it has always had. |
| `tracking_degraded` | `bool` | `False` | Whether provenance for this node could not be fully recorded — an unresolved dispatch outcome, or a store that landed without an attributable producer. Never used to claim durability: it is the honest opposite. |
| `escalated` | `int` | `0` | Items a delegate node escalated (on_reject='escalate'); FEAT-590. |

## Class `DelegatePlanNode`

A runtime-decided tool call proposed by a ``ToolCallDelegate`` (FEAT-590).

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `type` | `Literal['delegate']` | Always ``"delegate"`` (serialised — it is the discriminator). |
| `instruction` | `str` | Template text for the delegate; same placeholders as args. |
| `facts` | `Dict[str, str]` | Short runtime facts; values are templates too. |
| `tools` | `List[str]` | Candidate tools (1..delegate.max_tools, checked by the validator). |
| `min_confidence` | `Optional[float]` | Threshold; when set, an unscored (``None``) proposal is rejected. |
| `accept_when` | `Optional[str]` | Optional CEL guard over ``ctx.proposal.*`` plus the usual activation. |
| `on_reject` | `Literal['fail', 'retry_backend', 'escalate']` | ``fail`` \| ``retry_backend`` \| ``escalate``. |
| `allow_side_effects` | `bool` | Permit non-``delegate_safe`` tools (host must also allow). |

### Method `DelegatePlanNode.tool_names`

`tool_names() -> frozenset[str]`

Returns: `frozenset[str]`

## Class `ExecutionManifest`

The complete, context-safe result of running a plan.

This is what the ``run_execution_plan`` tool returns to the agent. It is
bounded by construction: facets are capped, errors are truncated and no
payload body appears anywhere.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `plan_name` | `str` |  |  |
| `objective` | `str` |  |  |
| `session_id` | `Optional[str]` | `None` |  |
| `artifacts` | `List[ArtifactRef]` |  |  |
| `nodes_total` | `int` | `0` |  |
| `nodes_ok` | `int` | `0` |  |
| `nodes_skipped` | `int` | `0` |  |
| `nodes_failed` | `int` | `0` |  |
| `duration_seconds` | `float` | `0.0` |  |
| `total_bytes_stored` | `int` | `0` |  |

### Method `ExecutionManifest.artifact`

Return the artifact produced by ``node_id``, if any.

`artifact(node_id: str) -> Optional[ArtifactRef]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node_id` | `str` |  |  |

Returns: `Optional[ArtifactRef]`

### Method `ExecutionManifest.facet_map`

Return ``{node_id: facets}`` — the activation for ``when`` guards.

`facet_map() -> Dict[str, Dict[str, Any]]`

Returns: `Dict[str, Dict[str, Any]]`

### Method `ExecutionManifest.evidence_refs`

Return every immutable ``artifact_id@version`` this run produced.

Only an exact version is evidence: the ``keys`` an artifact was
published under are mutable aliases, and a later write moves them.
The list is empty in the legacy (task-memory disabled)
configuration, where no versions exist to cite.

`evidence_refs() -> List[str]`

Returns: `List[str]` — Evidence references in artifact order, deduplicated while preserving first-seen order.

### Method `ExecutionManifest.is_tracking_degraded`

Whether any artifact in this run reported degraded provenance.

`is_tracking_degraded() -> bool`

Returns: `bool` — ``True`` when at least one node could not fully record where its payload came from. A degraded run is still a run — it just must never be read as tracked.

## Class `ExecutionPlan`

A validated, tool-only DAG ready to compile into a ``FlowDefinition``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `objective` | `str` |  | What this plan achieves; carried into the manifest for audit |
| `nodes` | `List[AnyPlanNode]` |  |  |
| `metadata` | `PlanMetadata` |  |  |

### Method `ExecutionPlan.topological_order`

Return node ids in a stable dependency-respecting order.

Ties are broken by the order nodes appear in the plan, so the result
is deterministic and diffable.

`topological_order() -> List[str]`

Returns: `List[str]` — Node ids, dependencies before dependents.

### Method `ExecutionPlan.node`

Look up a node by id.

`node(node_id: str) -> AnyPlanNode`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node_id` | `str` |  | The node identifier. |

Returns: `AnyPlanNode` — The matching :class:`PlanNode` or :class:`DelegatePlanNode`.

Raises:

- `KeyError` — If no node has that id.

## Class `FacetSpec`

What the executor extracts from a payload into the manifest.

Facets are the *only* thing a model ever sees about a stored payload, so
they must be small, structural and cheap to compute. They are what
``when`` guards read.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `paths` | `Dict[str, str]` |  | Dotted paths whose values are copied verbatim. Use for scalars and short strings, e.g. ``"metadata.scanner"``. |
| `counts` | `Dict[str, str]` |  | ``{facet_name: dotted_path}`` where the path resolves to a list; the facet holds its length. e.g. ``{"n_findings": "findings[]"}``. |
| `group_counts` | `Dict[str, str]` |  | ``{facet_name: dotted_path}`` where the path resolves to a list of scalars; the facet holds a ``{value: occurrences}`` map. e.g. ``{"by_severity": "findings[].severity"}`` → ``{"critical": 12, "high": 341}``. |
| `max_group_keys` | `int` | `25` | Cap on distinct keys retained per group count, so a high-cardinality field cannot blow up the manifest. |

## Class `ForEach`

Fan-out spec: run this node's tool once per item of ``source``.

The expansion happens **inside** one DAG node, not by mutating the graph.
That keeps ``FlowDefinition`` static — so ``to_definition()`` export and
checkpointing keep working — while the item count stays unknown until the
source node has actually run.

Per-item resumability comes from idempotence rather than from
checkpointing: when ``skip_existing`` is set, an item whose ``store_as``
key is already present in working memory is not re-executed, so a
re-run after a crash only does the missing work.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | `str` |  | ``{artifacts.<node_id>}`` — the working-memory body to iterate. Must reference a node listed in ``depends_on``. |
| `select` | `Optional[str]` | `None` | Optional dotted path into the source, with ``[]`` marking a list to flatten. ``"findings[].id"`` yields the list of ids. Omit to iterate the source itself (it must then be a list). |
| `alias` | `str` | `'item'` | Name bound to the current item inside args templates |
| `max_items` | `int` | `1000` | Hard ceiling on expansion. Exceeding it is an execution error, never a silent truncation. |
| `max_concurrency` | `int` | `8` | Concurrent in-flight tool calls for this node. |
| `on_item_error` | `Literal['fail', 'collect', 'skip']` | `'collect'` | ``fail`` aborts the node on the first item error; ``collect`` records per-item errors and continues (default); ``skip`` drops failed items without recording them. |
| `skip_existing` | `bool` | `True` | Skip items whose ``store_as`` key already exists. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `source_node` | `str` | The node id referenced by ``source``. |

## Attribute `NODE_REF_RE`

## Class `PlanMetadata`

Flow-level execution defaults carried into ``FlowMetadata``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `max_parallel_tasks` | `int` | `10` |  |
| `execution_timeout` | `Optional[float]` | `None` |  |
| `checkpoint` | `bool` | `True` |  |
| `durable` | `bool` | `False` |  |

## Class `PlanNode`

A single deterministic tool invocation (or fan-out of invocations).

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `type` | `Literal['tool']` | Always ``"tool"``. Excluded from dumps so ``plan_fingerprint`` of tool-only plans is unchanged (FEAT-590 AC2). |
| `tool` | `str` | Registered tool name. Validated against the live ``ToolManager`` at plan-validation time, not at execution time. |
| `args` | `Dict[str, Any]` | Keyword arguments for the tool. String leaves may contain ``{nodes.<id>.output}``, ``{artifacts.<id>}`` and — inside a ``for_each`` node — ``{item}`` / ``{item.<field>}`` / ``{index}``. |

### Method `PlanNode.tool_names`

`tool_names() -> frozenset[str]`

Returns: `frozenset[str]`

## Class `RetryPolicy`

Per-node retry behaviour for transient tool failures.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `max_attempts` | `int` | `1` |  |
| `backoff_seconds` | `float` | `0.0` |  |
