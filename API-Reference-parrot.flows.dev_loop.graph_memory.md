# parrot.flows.dev_loop.graph_memory

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/flows/dev_loop/graph_memory.py)

DevLoopGraphMemory — opt-in GraphIndex facade for dev_loop (FEAT-377 G2).

The single integration surface between the agent-fleet flow (``dev_loop``)
and the permanent-memory knowledge graph (``parrot.knowledge.graphindex``).
Node code (TASK-1915) stays thin: it calls this facade, never the
graphindex components directly.

Disabled by default (``DEV_LOOP_GRAPH_MEMORY_PATH`` unset →
:meth:`DevLoopGraphMemory.from_config` returns ``None``) — every seam
this facade backs (research context injection, run write-back, finding
grounding) degrades to a no-op when disabled, so zero-config dev_loop
runs are byte-identical to before this feature landed.

**v1 scope decision (2026-07-26)**: write-back targets the SQLite plane
only — the same components :func:`build_graph_memory_toolkit` composes
internally, built here directly (WITHOUT the ``parrot_tools`` agent
toolkit — this facade needs the graphindex components, not the tool
surface). Arango deployments will project these memory kinds later
through the Module 2 ontology (TASK-1909); no dual publish in v1.

## Class `DevLoopGraphMemory`

Facade wiring GraphIndex into dev_loop nodes (opt-in).

Construct via :meth:`from_config` — never directly — so every caller
shares the same "disabled unless configured" contract.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `publisher` | `GraphPublisher` |  | The :class:`GraphPublisher` write path. |
| `context_builder` | `GraphContextBuilder` |  | The :class:`GraphContextBuilder` read path (research-context injection). |
| `grounding_evaluator` | `GroundingEvaluator` |  | The :class:`GroundingEvaluator` used to ground code-review findings. |
| `agent_id` | `str` |  | Stable identity stamped onto every write (``GraphUpdate.agent_id``). |

### Method `DevLoopGraphMemory.from_config`

Build the facade from ``conf.DEV_LOOP_GRAPH_MEMORY_PATH``.

Mirrors ``build_graph_memory_toolkit``'s load -> assemble -> embed
sequence (``factory.py:203-236``), but stops short of building a
``GraphIndexToolkit`` — this facade needs the raw graphindex
components (persistence, publisher, retriever, context builder,
grounding evaluator), not the agent tool surface, and must not
depend on the sibling ``ai-parrot-tools`` distribution.

`from_config(*, tenant_id: str = 'default', agent_id: str = 'dev-loop', dimension: int = DEFAULT_DIMENSION) -> Optional['DevLoopGraphMemory']`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str` | `'default'` | Tenant identifier inside the SQLite plane. |
| `agent_id` | `str` | `'dev-loop'` | Stable agent identity stamped onto writes. |
| `dimension` | `int` | `DEFAULT_DIMENSION` | Embedding dimension for the offline hashing embedder. |

Returns: `Optional['DevLoopGraphMemory']` — A ready :class:`DevLoopGraphMemory`, or ``None`` when ``DEV_LOOP_GRAPH_MEMORY_PATH`` is unset (the disabled default), blank, or not a ``str``/``Path``.

### Method `DevLoopGraphMemory.build_research_context`

Build budget-capped, citable context for a research dispatch.

`build_research_context(brief: Union[WorkBrief, str]) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `brief` | `Union[WorkBrief, str]` |  | The work brief driving this run's research dispatch, or a bare query string. Feature-mode intake (:class:`~parrot.flows.dev_loop.models.FeatureBrief`) has no ``summary`` field to retrieve on, so ``PlannerNode`` passes a query string derived from its SDD document — the same shape ``DevLoopWikiSearch.build_research_context`` already accepts. |

Returns: `Optional[str]` — Markdown context text ready for prompt injection, or ``None`` when nothing relevant was found (or on any internal error — context injection is best-effort, never fatal).

### Method `DevLoopGraphMemory.publish_run_outcome`

Publish one audited ``GraphUpdate`` recording this run's outcome.

Constructs a ``RUN`` node, one ``CLAIM`` node per verified
(``passed``) criterion in ``report.criterion_results``, and the
edges connecting them: ``PRODUCED`` (run -> claim, work lineage),
``ABOUT`` (claim -> run, "this claim concerns this run") and
``SUPPORTED_BY`` (claim -> run, the run IS the claim's evidence —
no separate entity/evidence source is available at this
signature's narrower scope; TASK-1915's node-level callers pass
whatever ``summary`` they have).

Degrade-never-fail: any exception (closed store, disk full, ...)
is caught, logged as a warning, and degrades to ``None`` — a
graph write must never fail the flow node that triggered it.

`publish_run_outcome(run_id: str, report: Optional[QAReport], outcome: str, summary: str) -> Optional[CommitReceipt]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `run_id` | `str` |  | The flow run id. |
| `report` | `Optional[QAReport]` |  | The final ``QAReport``, or ``None`` for a run that never reached QA (e.g. a hard node error). |
| `outcome` | `str` |  | Terminal outcome label (e.g. ``"closed"``, ``"escalated"``). |
| `summary` | `str` |  | Human-readable run summary (becomes the RUN node's title/summary). |

Returns: `Optional[CommitReceipt]` — class:`CommitReceipt` on success, or ``None`` on any failure.

### Method `DevLoopGraphMemory.ground_findings`

Filter findings to those the graph can ground as ``"grounded"``.

Each finding string is evaluated independently via
``GroundingEvaluator.ground_claim``; findings the evaluator
returns ``decision == "revise"`` for are dropped (callers may
demote them to advisory notes instead of gate-failing — TASK-1915).
A finding whose evaluation itself raises is KEPT (fail toward
keeping human-relevant signal, never silently drops a finding on
an infra error) and logged as a warning.

`ground_findings(findings: List[str]) -> List[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `findings` | `List[str]` |  | Raw finding strings from a code-review verdict. |

Returns: `List[str]` — The subset of ``findings`` grounded by the graph, in order.
