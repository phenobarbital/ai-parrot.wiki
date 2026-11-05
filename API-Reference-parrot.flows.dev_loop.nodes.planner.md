# parrot.flows.dev_loop.nodes.planner

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/flows/dev_loop/nodes/planner.py)

PlannerNode — document-driven planning for the dev-loop feature-mode flow.

Implements **Module 2** of the FEAT-378 spec. The feature-mode replacement
for :class:`~parrot.flows.dev_loop.nodes.research.ResearchNode`: instead of
log triage + mandatory Jira, it takes a
:class:`~parrot.flows.dev_loop.models.FeatureBrief` document
(brainstorm/proposal/spec), dispatches the ``sdd-planner`` subagent to
generate whatever SDD artifacts are still missing (spec via ``/sdd-spec``,
task index via ``/sdd-task``) and the feature worktree, then derives the
effective dev-agent pool size from the task dependency graph.

Sequence (per spec §3 Module 2):

1. Read ``shared["feature_brief"]`` (a :class:`FeatureBrief`, placed by the
   classifier — TASK-1925).
2. Best-effort graph context via ``DevLoopGraphMemory.build_research_context()``
   — degrades to empty context when no facade was injected (the default).
3. Dispatch ``sdd-planner``; parse the final JSON into :class:`PlannerOutput`.
4. Jira: pass ``FeatureBrief.jira_issue_key`` straight through — this node
   NEVER creates, transitions, or comments on a Jira ticket.
5. Resolve the effective :class:`DevAgentPoolConfig`: the brief's
   ``dev_agents`` wins when set; otherwise size from the width of the first
   :class:`TaskScheduler` wave, capped at ``development_pool_max``.

## Class `PlannerNode`

Feature-mode planning node — document-driven, no Jira creation.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dispatcher` | `ClaudeCodeDispatcher` |  | A :class:`ClaudeCodeDispatcher` instance shared by every node in the flow. |
| `development_pool_max` | `int` | `4` | Hard cap on the derived dev-agent pool size when sizing from the task-graph wave width (FEAT-323 parity). |
| `development_pool_config` | `DevAgentPoolConfig \| None` | `None` |  |
| `graph_memory` | `Optional[DevLoopGraphMemory]` | `None` | Optional :class:`DevLoopGraphMemory` used to inject best-effort graph context into the ``sdd-planner`` dispatch. ``None`` (the default) disables the seam entirely. |
| `name` | `str` | `'planner'` | Node id, default ``"planner"``. |

### Method `PlannerNode.execute`

Run the planning phase. Returns a validated :class:`PlannerOutput`.

Reads ``feature_brief`` and ``run_id`` from the shared state; writes
``planner_output`` and (when a Jira key is present) ``jira_issue_key``.

`execute(ctx: Union[FlowContext, Dict[str, Any]], deps: Optional[DependencyResults] = None, **kwargs: Any) -> PlannerOutput`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `Union[FlowContext, Dict[str, Any]]` |  |  |
| `deps` | `Optional[DependencyResults]` | `None` |  |
| `**kwargs` | `Any` | `{}` |  |

Returns: `PlannerOutput`

Raises:

- `ValueError` — Cycle in the generated task index's ``depends_on``
graph (propagated from :class:`TaskScheduler` — no dev
dispatch follows a failed planning phase).
