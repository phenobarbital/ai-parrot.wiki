# parrot.bots.flows.authoring.orchestrator

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/bots/flows/authoring/orchestrator.py)

``FlowAuthoringOrchestrator`` — drives skeleton → nodes → transitions → compile.

The user-facing entry point. Mirrors ``AgentFactoryOrchestrator``'s shape
(request in, typed result out, progress surfaced along the way) but without
its HITL gates: authoring produces a *definition*, which is inert until
someone runs or persists it, so there is nothing to gate.

Its one judgement call is engine selection under ``engine="auto"``. Everything
else is mechanical: run the stages, validate, repair once, compile, and be
honest in the result about anything that did not work.

## Class `FlowAuthoringOrchestrator`

Turns a natural-language request into a runnable workflow definition.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `planner_llm` | `Optional[Union[str, Dict[str, Any], type, Any]]` | `None` | ``"provider:model"``, an ``AbstractClient`` subclass or instance, or a ``model_config`` dict. |
| `client` | `Any` | `None` | A pre-built client used as-is, bypassing resolution. |
| `tool_manager` | `Any` | `None` | Optional live ``ToolManager``, which lets the catalog carry real tool descriptions and argument summaries. |
| `catalog` | `Optional[ComponentCatalog]` | `None` | Pre-built catalog. Supplying one skips reflection. |
| `concurrency` | `int` | `4` | How many nodes to author at once. |

### Method `FlowAuthoringOrchestrator.build`

Author, validate and compile a workflow.

`build(request: FlowAuthoringRequest, *, on_progress: Optional[ProgressCallback] = None) -> FlowAuthoringResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `FlowAuthoringRequest` |  | The authoring request. |
| `on_progress` | `Optional[ProgressCallback]` | `None` | Optional callback invoked at each stage. May be sync or async; exceptions from it are logged and swallowed, since progress reporting must never fail the run. |

Returns: `FlowAuthoringResult` — class:`FlowAuthoringResult`. ``status`` is ``DEGRADED`` when a workflow was produced but something was lost — a node that could not be authored, or a capability the platform lacks — and ``FAILED`` when there is no usable workflow at all.
