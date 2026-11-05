# parrot.flows.dev_loop.nodes.base

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/flows/dev_loop/nodes/base.py)

DevLoopNode — shared base for the dev-loop flow nodes.

Adapts the dev-loop nodes to the FEAT-163 ``AgentsFlow`` scheduler
contract:

- carries the ``dependencies`` / ``successors`` / ``fsm`` fields the
  event-driven scheduler expects (the FSM is auto-created per node and
  re-created per run by ``AgentsFlow._materialize_nodes``);
- normalizes the execute signature to ``execute(ctx, deps, **kwargs)``
  where ``ctx`` is a :class:`FlowContext`. For unit-test ergonomics a
  plain dict is also accepted and treated as the shared state itself.

Cross-node payloads (``bug_brief``, ``research_output``,
``development_output``, ``qa_report``, ``run_id``, …) travel in
``FlowContext.shared_data``.

## Class `DevLoopNode`

Base node for the dev-loop flow (FEAT-129 / FEAT-132).

Subclasses implement ``execute(ctx, deps, **kwargs)`` and use
:meth:`shared_state` to read/write cross-node payloads.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `dependencies` | `Set[str]` |  |
| `successors` | `Set[str]` |  |
| `fsm` | `Optional[AgentTaskMachine]` |  |
| `name` | `str` | Node identifier used by the flow router. |

### Method `DevLoopNode.model_post_init`

Auto-create the FSM; initialise the base logger.

`model_post_init(__context: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `__context` | `Any` |  |  |

### Method `DevLoopNode.shared_state`

Return the mutable cross-node state dict for *ctx*.

`shared_state(ctx: Union[FlowContext, Dict[str, Any]]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `Union[FlowContext, Dict[str, Any]]` |  | The flow execution context. A :class:`FlowContext` yields its ``shared_data``; a plain dict (unit tests) is returned as-is. |

Returns: `Dict[str, Any]` — The shared mutable mapping.

Raises:

- `TypeError` — When *ctx* is neither a FlowContext nor a dict.

### Method `DevLoopNode.report_progress`

Narrate what this node is about to do / is doing / concluded.

Applies a ``node/progress`` action on the run's ``SessionHost`` (when
one is bound under ``shared["session_host"]``), so the line reaches
the ``view=state`` stream, the persisted action log, the terminal
snapshot and the run bundle in one move — the same route
``QaAttemptRecorded`` and ``DocsArtifactLinked`` already take. It
deliberately does NOT go through the raw ``flow:{run}:flow`` XADD
precedent, which only the legacy event views can see.

Best-effort by contract: a missing host, a non-``NodeId`` node
(pool seats), or a host that refuses the action must never break a
run — every failure is swallowed and logged at DEBUG.

`report_progress(ctx: Union[FlowContext, Dict[str, Any]], phase: str, headline: str, detail: str = '', *, seat: str = '', task_id: str = '') -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `Union[FlowContext, Dict[str, Any]]` |  | The flow execution context (or the shared dict in tests). |
| `phase` | `str` |  | ``"started"``, ``"working"`` or ``"finished"``. |
| `headline` | `str` |  | One-line message (clamped to 160 chars by the action). |
| `detail` | `str` | `''` | Optional second line (clamped to 400 chars). |
| `seat` | `str` | `''` | Pool seat the line belongs to, if any. |
| `task_id` | `str` | `''` | Task the line belongs to, if any. |

### Method `DevLoopNode.initial_prompt`

Return the run's initial task/prompt string.

`initial_prompt(ctx: Union[FlowContext, Dict[str, Any]]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `Union[FlowContext, Dict[str, Any]]` |  | The flow execution context. |

Returns: `str` — ``FlowContext.initial_task`` (or the dict's ``"initial_task"`` key), empty string when absent.

## Function `condense_qa_failure`

Condense a failed :class:`QAReport` into a compact feedback summary.

FEAT-377 TASK-1911 (Module 3 repair loop): shared by ``QANode`` (the
``QaAttemptRecorded.qa_notes`` persisted to session state) and
``DevelopmentNode`` (the redispatch brief's feedback) so both surfaces
describe the same failure the same way. Per the spec: no new field is
added to ``QAReport`` — the summary is composed from
``criterion_results`` + ``lint_output`` + ``notes`` +
``code_review_findings``, all budget-capped so this never balloons an
LLM prompt with full logs.

`condense_qa_failure(report: QAReport, *, max_chars: int = 2000) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `report` | `QAReport` |  | The failing QA report to summarize. |
| `max_chars` | `int` | `2000` | Hard cap on the returned string's length. |

Returns: `str` — A short, human-readable failure summary (never raises).

## Function `register_dev_loop_node`

Idempotent ``@register_node`` for the dev-loop node types (FEAT-250).

The engine's :func:`register_node` deliberately raises on a duplicate
registration. The dev-loop's lazy-import guarantee (spec §7 R1, exercised
by ``test_lazy_import``) re-imports ``parrot.flows.dev_loop`` after purging
it from ``sys.modules`` while the engine's ``NODE_REGISTRY`` persists — so a
plain ``@register_node`` decorator would raise on the second import. This
wrapper makes registration a no-op when ``name`` is already registered.

`register_dev_loop_node(name: str)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |

## Function `scrub_git_output`

Redact credentials from raw git CLI output before surfacing it.

Scrubs the userinfo of any https remote URL and, defensively, the value of
``GITHUB_TOKEN`` if it appears verbatim. Used by the push paths so a
``git push`` failure message never leaks a token.

`scrub_git_output(text: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |

Returns: `str`

## Function `transition_issue_with_candidates`

Apply the first candidate Jira transition that the workflow exposes.

The dev-loop drives many Jira projects, each with its own workflow
transition names — a single hard-coded label (e.g. ``"Ready to Deploy"``)
only exists in one of them. Callers therefore pass an *ordered* list of
synonym labels (most specific first). Each is handed to
``jira_transition_to``, which walks the project's declared workflow path
(``JIRA_WORKFLOW_PATH`` / ``JIRA_WORKFLOW_PATH_<PROJECT>``) hop-by-hop when
the target status is several transitions away, and otherwise falls back to
a single direct transition. The first label that resolves is applied and
its result returned.

A non-matching label raises ``ValueError`` inside the toolkit (it lists the
available transitions) — that is treated as "try the next candidate", not a
failure. Any other exception (network/auth) propagates so the caller's own
error handling sees it. Returns ``None`` when no candidate matched, leaving
the decision of whether that is fatal to the caller.

`transition_issue_with_candidates(jira: Any, issue: str, candidates: Sequence[str], *, logger: logging.Logger, **kwargs: Any) -> Optional[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `jira` | `Any` |  | A ``JiraToolkit`` instance. |
| `issue` | `str` |  | Issue key (e.g. ``"NAV-6239"``). |
| `candidates` | `Sequence[str]` |  | Ordered transition-label synonyms; empties are skipped. |
| `logger` | `logging.Logger` |  | Logger for diagnostics. |
| `**kwargs` | `Any` | `{}` | Forwarded to ``jira_transition_issue`` (``fields``, ``resolution``, ``assignee`` …). |

Returns: `Optional[Dict[str, Any]]` — The toolkit's ``jira_transition_issue`` result on success, else ``None``.
