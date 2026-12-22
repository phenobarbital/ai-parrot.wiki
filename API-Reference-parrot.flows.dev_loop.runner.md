# parrot.flows.dev_loop.runner

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/flows/dev_loop/runner.py)

DevLoopRunner — orchestrator-side hosting for the dev-loop flow.

Closes spec G5's orchestrator half: the dispatcher already caps
concurrent Claude Code dispatches (``CLAUDE_CODE_MAX_CONCURRENT_DISPATCHES``);
this runner caps concurrent *flow runs* with an ``asyncio.Semaphore``
sized by ``FLOW_MAX_CONCURRENT_RUNS``.

Responsibilities:

- mint (or accept) the ``run_id`` and seed the :class:`FlowContext`
  (``shared_data['bug_brief']`` / ``['work_brief']`` / ``['run_id']``);
- bind the run_id to the flow's :class:`FlowEventPublisher` so
  node-lifecycle events land on ``flow:{run_id}:flow``;
- track active runs (``active_runs`` / ``is_active``);
- **AHP-style host (FEAT-322)**: own one :class:`SessionHost` per run
  (registry keyed by ``run_id``, never a captured reference — one
  ``AgentsFlow`` serves concurrent runs), the root-channel run catalogue
  (:class:`RunRegistryState`), a periodic gate-expiry sweep, and the
  command methods (:meth:`resolve_gate`, :meth:`cancel_run`) the REST
  layer (TASK-1855) adapts.

## Class `DevLoopRunner`

Hosts dev-loop flow runs behind a global concurrency cap.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `flow` | `AgentsFlow` |  | The :class:`AgentsFlow` built by ``build_dev_loop_flow``. Used as-is for every run whose caller does NOT supply a stable ``run_id`` (the historical, byte-identical fresh-only path). |
| `max_concurrent_runs` | `Optional[int]` | `None` | Cap on simultaneously executing runs. Defaults to ``conf.FLOW_MAX_CONCURRENT_RUNS``. |
| `dispatcher` | `Optional[Any]` | `None` |  |
| `jira_toolkit` | `Optional[Any]` | `None` |  |
| `git_toolkit` | `Optional[Any]` | `None` |  |
| `wiki_toolkit` | `Optional[Any]` | `None` |  |
| `redis_url` | `Optional[str]` | `None` |  |
| `codereview_dispatcher` | `Optional[Any]` | `None` |  |
| `graph_memory` | `Optional[Any]` | `None` |  |
| `checkpoint_store` | `Optional[Union[str, CheckpointStore]]` | `None` | FEAT-480 — ephemeral ``CheckpointStore`` name/ instance/None (env fallback) used by the checkpoint-aware recovery path (below). Ignored entirely when no caller ever passes ``run_id=`` to :meth:`run`. |
| `dev_loop_flow_kwargs` | `Optional[Dict[str, Any]]` | `None` | FEAT-480 — the SAME keyword arguments the caller used to build ``flow`` via ``build_dev_loop_flow(...)`` in the first place (``dispatcher``, ``jira_toolkit``, ``log_toolkits``, ``redis_url``, ...). Required for the checkpoint-aware recovery path: :meth:`run` uses it to build a genuinely fresh per-run ``AgentsFlow`` (spec §7 "shared flow instances are concurrent today; per-run construction is mandatory") every time a caller supplies ``run_id=``, instead of reusing ``self.flow``. ``None`` (default) keeps every existing caller working unchanged — :meth:`run` simply never takes the recovery path for them (``run_id=`` still accepted and still used as this run's identity, just without checkpoint recovery, exactly as before FEAT-480). |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `CHECKPOINT_WORKFLOW` | `Literal['dev-loop', 'dev-flow']` |  |
| `registry_state` | `RunRegistryState` | The root-channel run catalogue (``parrot-root://``). |
| `active_runs` | `Set[str]` | Run IDs currently HOLDING a concurrency slot (copy).  Excludes parked runs (FEAT-377 TASK-1917) — a parked run's flow is still in flight (blocked on a gate) but has released its slot, so it does not count against ``FLOW_MAX_CONCURRENT_RUNS``. See :attr:`parked_runs` for the other half. |
| `parked_runs` | `Set[str]` | Run IDs whose flow is in flight but has released its slot (FEAT-377 TASK-1917 — awaiting a gate with ``DEV_LOOP_GATE_PARK`` enabled). Copy. |
| `recovery_enabled` | `bool` | Whether this runner can resume a run from a checkpoint at all.  ``True`` only when ``dev_loop_flow_kwargs`` was supplied, since the recovery path must build a genuinely fresh per-run flow (spec §7). A server exposes this so an operator is never offered a "resume" control that would silently start a full fresh run instead. |

### Method `DevLoopRunner.get_host`

Return the live :class:`SessionHost` for ``run_id``, if any.

Returns ``None`` once the run has terminated and its host was
discarded — callers (e.g. the ``view="state"`` multiplexer) fall
back to folding ``flow:{run_id}:actions`` from seq 0 in that case.

`get_host(run_id: str) -> Optional[SessionHost]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `run_id` | `str` |  |  |

Returns: `Optional[SessionHost]`

### Method `DevLoopRunner.get_run_ledger`

Return the per-run usage ledger for ``run_id``, if tracked.

``None`` when no ledger is tracked for this run — e.g. a run that
never went through this runner instance, or a cross-process resume
that lost its in-memory ledger (spec §8 Q1). Report building
(rendering, §8 Q1's ``mark_partial`` labelling) is out of scope for
this method; callers detecting a missing ledger decide how to
render that.

`get_run_ledger(run_id: str) -> Optional[RunLedgerRecorder]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `run_id` | `str` |  |  |

Returns: `Optional[RunLedgerRecorder]`

### Method `DevLoopRunner.resolve_gate`

Resolve a pending gate on ``run_id``'s host.

`resolve_gate(run_id: str, gate_id: str, resolution: str, resolved_by: str, comment: str = '', origin: Optional[ActionOrigin] = None, answers: Optional[Dict[str, str]] = None) -> ActionEnvelope`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `run_id` | `str` |  | The target run. |
| `gate_id` | `str` |  | The gate to resolve. |
| `resolution` | `str` |  | ``"approved"`` or ``"rejected"``. |
| `resolved_by` | `str` |  | Identity of the resolving client/user. |
| `comment` | `str` | `''` | Optional free-text audit comment. |
| `origin` | `Optional[ActionOrigin]` | `None` | Optional multi-client attribution (FEAT-322 TASK-1855 — the REST command layer passes the calling client here). |
| `answers` | `Optional[Dict[str, str]]` | `None` | FEAT-412 — structured ``question -> answer`` mapping for an ``open_questions`` gate (dev-flow ideation rounds). Required when approving such a gate; ignored otherwise. |

Returns: `ActionEnvelope` — The sequenced :class:`ActionEnvelope` for the resolution.

Raises:

- `KeyError` — ``run_id`` has no live host (unknown or already
terminated run).
- `GateNotFoundError` — ``gate_id`` does not exist on this run.
- `GateAlreadyResolvedError` — the gate is no longer pending.
- `ValueError` — An ``open_questions`` gate is approved with no answers.

### Method `DevLoopRunner.cancel_run`

Request cancellation of ``run_id`` (terminal-sticky).

`cancel_run(run_id: str, requested_by: str) -> ActionEnvelope`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `run_id` | `str` |  | The target run. |
| `requested_by` | `str` |  | Identity of the requesting client/user. |

Returns: `ActionEnvelope` — The sequenced :class:`ActionEnvelope` for ``run/cancelled``.

Raises:

- `KeyError` — ``run_id`` has no live host.

### Method `DevLoopRunner.is_active`

True while *run_id* is holding a concurrency slot.

`is_active(run_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `run_id` | `str` |  |  |

Returns: `bool`

### Method `DevLoopRunner.is_parked`

True while *run_id* is parked (awaiting a gate, slot released).

`is_parked(run_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `run_id` | `str` |  |  |

Returns: `bool`

### Method `DevLoopRunner.resume_run`

Re-acquire a slot for a parked run and await its eventual result.

Safe to call whether or not ``run_id`` is currently parked (a
no-op re-acquire step is skipped when it is not — e.g. called
twice, or called after the run already resumed on its own) — the
run's flow continues on its own once the gate resolves (via
``SessionHost.wait_gate``'s internal ``asyncio.Event``,
independent of slot bookkeeping); this method's job is purely to
restore the concurrency-slot invariant and hand back the run's
eventual :class:`FlowResult` to whoever calls it (the automatic
gate-resolution hook does not consume it; a REST caller might).

`resume_run(run_id: str) -> FlowResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `run_id` | `str` |  | The run to resume. |

Returns: `FlowResult` — The same :class:`FlowResult` the original :meth:`run` call for ``run_id`` will eventually return.

Raises:

- `KeyError` — No in-progress run is tracked for ``run_id`` (never
started, or already finished and cleaned up).

### Method `DevLoopRunner.run`

Execute one dev-loop run for *brief*, respecting the run cap.

Blocks (cooperatively) while ``max_concurrent_runs`` runs are
already in flight.

FEAT-378: ``brief`` accepts the ``Brief`` discriminated union
(``WorkBrief | FeatureBrief``, TASK-1918). A :class:`FeatureBrief`
is routed to :meth:`_run_feature` (the feature-mode topology,
lazily built/reused like ``run_revision``'s ``_rev_flow``); the
``WorkBrief`` path below is otherwise byte-identical to before.

`run(brief: Union[WorkBrief, FeatureBrief], *, run_id: Optional[str] = None, initial_task: str = '', extra_shared: Optional[Dict[str, Any]] = None, flow_kwargs_overrides: Optional[Dict[str, Any]] = None) -> FlowResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `brief` | `Union[WorkBrief, FeatureBrief]` |  | The validated :class:`WorkBrief` / ``BugBrief`` / :class:`FeatureBrief` to process. |
| `run_id` | `Optional[str]` | `None` | Optional externally-minted run identifier; one is generated (``run-<hex8>``) when omitted. |
| `initial_task` | `str` | `''` | Optional human-readable task line stored as the context's ``initial_task``. |
| `extra_shared` | `Optional[Dict[str, Any]]` | `None` | Extra entries merged into ``shared_data``. |
| `flow_kwargs_overrides` | `Optional[Dict[str, Any]]` | `None` | FEAT-490 — optional per-run overrides merged over ``self._dev_loop_flow_kwargs`` when building a fresh flow on the recovery path (cache miss). Passed as a call argument and closed over per call — never stored on ``self``, since this runner executes up to ``max_concurrent_runs`` runs concurrently. ``None`` (the default) leaves every existing caller byte-identical. TASK-2691: an ops embedder threads a per-run ``DevFlowModelPlan`` (Module 7's new ``build_dev_loop_flow(model_plan=...)`` kwarg, TASK-2690) by passing ``flow_kwargs_overrides={"model_plan": plan}`` here — this base class stays a dev-flow-agnostic generic mapping by design (spec §8 Q5); it does not, and must not, gain a typed ``model_plan`` parameter of its own. The ops console is not wired to send one (spec §1 Non-Goals) — this is library-level parity only. |

Returns: `FlowResult` — The aggregated :class:`FlowResult` for the run.

### Method `DevLoopRunner.inspect_checkpoint`

Report whether ``run_id`` can be resumed — WITHOUT starting a run.

Read-only preflight for a caller that wants to hand ``run_id=`` to
:meth:`run` and continue an interrupted run instead of paying for
intake/research/ideation/planning again. Without it the two ways a
resume fails (an unknown or TTL-expired id, and an input that no
longer fingerprints the same) only surface once :meth:`run` is
already in flight, as an exception inside the caller's background
task — after the console has already reported "running".

`inspect_checkpoint(run_id: str, *, brief: Optional[BaseModel] = None) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `run_id` | `str` |  | The run identity to probe. |
| `brief` | `Optional[BaseModel]` | `None` | The brief the caller intends to resume with. Supply it to get a real ``resumable`` verdict; omit it to probe mere existence (``resumable`` is then ``None`` — "unknown", not "no"). |

Returns: `Dict[str, Any]` — A JSON-serialisable report::

{"run_id", "workflow", "flow_id", "recovery_enabled",
 "found", "resumable", "reason", "status",
 "checkpoint_id", "created_at", "completed_nodes"} ``reason`` is ``None`` when resumable, else one of ``"recovery_disabled"`` (this runner was built without ``dev_loop_flow_kwargs``), ``"unsupported_brief"``, ``"no_checkpoint"`` (never written, or expired — the Redis tier's TTL is 24h by default), ``"fingerprint_unchecked"`` (no *brief* given) or ``"fingerprint_mismatch"``.

Raises:

- `CheckpointPersistenceError` — The checkpoint store could not be
reached (e.g. Redis down) — deliberately NOT folded into a
``found: False`` report, which would read as "this run is
gone" and invite a fresh, expensive re-run.

### Method `DevLoopRunner.run_revision`

Execute a revision-mode run for *brief* (FEAT-250 G6).

Builds the short revision flow (``development → qa → revision_handoff →
close`` / fail → ``failure_handler``), seeds the shared state to reuse
the existing clone + branch (no Intent/BugIntake/Research/clone), and
runs it. ``RevisionHandoffNode`` pushes to the existing branch and
comments the same PR — it never opens a new PR.

`run_revision(brief: RevisionBrief, *, run_id: Optional[str] = None) -> FlowResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `brief` | `RevisionBrief` |  | The :class:`RevisionBrief` describing the existing clone, branch, PR and reviewer feedback. |
| `run_id` | `Optional[str]` | `None` | Optional externally-minted id (``rev-<hex8>`` otherwise). |

Returns: `FlowResult` — The aggregated :class:`FlowResult` for the revision run.

Raises:

- `RuntimeError` — If the runner was constructed without the deps needed
to build the revision flow.

## Function `build_dev_loop_feature_flow`

Build the feature-mode ``AgentsFlow`` (FEAT-378).

Mirrors ``build_dev_loop_flow``'s declarative-materialize-then-explicit
execution pattern (precedent: ``build_dev_loop_revision_flow`` above):
the nodes come from ``build_dev_loop_definition(feature=True)`` via the
node factories, and the graph runs in the engine's explicit-edge mode
(OR-join on the ``feature_handoff``/``failure_handler`` fan-ins — see
``definition.py``'s ``_build_feature_definition`` docstring).

Topology: ``intent_classifier`` -(kind=="feature")-> ``planner`` ->
``development`` -> ``synthesis`` -> ``qa`` -(passed)-> ``feature_handoff``
-> ``close`` / -(failed)-> ``feedback_router`` -(escalate)->
``failure_handler`` / -(accept_with_notes)-> ``feature_handoff`` /
-(retry)-> ``development`` (bounded repair loop, FEAT-377/A — the
stop rule lives in ``FeedbackRouterNode._retry_allowed()``, not on
this edge; see ``flow._feedback_retry``'s docstring).

`build_dev_loop_feature_flow(*, dispatcher: Any, jira_toolkit: Optional[Any] = None, git_toolkit: Optional[Any] = None, wiki_toolkit: Optional[Any] = None, redis_url: str, codereview_dispatcher: Optional[Any] = None, development_dispatcher_builder: Optional[Any] = None, development_pool_config: Optional[Any] = None, development_pool_max: int = 4, graph_memory: Optional[Any] = None, require_plan_approval: bool = False, skip_qa: bool = False, name: str = 'dev-loop-feature', publish_flow_events: bool = True, lifecycle_events: bool = True) -> AgentsFlow`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dispatcher` | `Any` |  | Shared ``ClaudeCodeDispatcher`` for Planner/Synthesis/ QA/FeedbackRouter. |
| `jira_toolkit` | `Optional[Any]` | `None` | Optional service-account ``JiraToolkit`` — feature-mode Jira is link-only; ``None`` means zero Jira calls anywhere. |
| `git_toolkit` | `Optional[Any]` | `None` | Optional ``GitToolkit`` (parity with the bug/revision flows — currently unused by the bare HTTP PR fallback). |
| `wiki_toolkit` | `Optional[Any]` | `None` | Optional pre-wired ``LLMWikiToolkit`` for ``FeatureHandoffNode``'s docs-page ingest. |
| `redis_url` | `str` |  | Redis URL for intake/flow-lifecycle events. |
| `codereview_dispatcher` | `Optional[Any]` | `None` | Optional ``AbstractCodeReviewDispatcher`` for ``QANode`` (typically a ``JudgePanelReviewDispatcher``, TASK-1920). |
| `development_dispatcher_builder` | `Optional[Any]` | `None` | Optional ``(DevAgentSpec) -> (dispatcher, profile)`` callable (FEAT-323) for ``DevelopmentNode`` pool-worker materialization. |
| `development_pool_config` | `Optional[Any]` | `None` | Optional :class:`DevAgentPoolConfig` (FEAT-323/486) forwarded via ``build_dev_loop_node_factories`` to BOTH ``DevelopmentNode`` (default pool when the brief carries no ``dev_agents``) and ``PlannerNode`` (so ``suggested_pool`` names the operator's real backends instead of the claude-code default). ``None`` (default) preserves the single-agent behaviour exactly — same semantics as ``build_dev_loop_flow``'s kwarg of the same name. |
| `development_pool_max` | `int` | `4` | Hard cap on total pool workers (FEAT-323), also passed to ``PlannerNode`` for its own pool-sizing cap. |
| `graph_memory` | `Optional[Any]` | `None` | FEAT-377 TASK-1914/1915 (G2) — an optional ``DevLoopGraphMemory`` (from ``DevLoopGraphMemory. from_config()``) forwarded to ``QANode``, ``DevLoopCloseNode`` and ``FailureHandlerNode`` via ``build_dev_loop_node_factories`` (feature-mode has no ``ResearchNode``, so seam 2 — research context injection — does not apply here). ``None`` (default) makes every graph-memory seam a strict no-op, same as bug/revision mode. |
| `require_plan_approval` | `bool` | `False` | FEAT-377 TASK-1916 (G5) — forwarded to ``DevelopmentNode`` via ``build_dev_loop_node_factories``. ``False`` (default) preserves current behavior exactly; set ``True`` to require a ``plan_approval`` HITL gate before the agent fleet dispatches — arguably even more apt in feature mode, since ``PlannerNode`` produces the very plan being approved. |
| `skip_qa` | `bool` | `False` |  |
| `name` | `str` | `'dev-loop-feature'` | Flow name (default ``"dev-loop-feature"``). |
| `publish_flow_events` | `bool` | `True` | When True (default), attach a :class:`FlowEventPublisher` to the engine's ``on_node_event`` hook. |
| `lifecycle_events` | `bool` | `True` | When True (default), also attach a :class:`parrot.bots.flows.flow.telemetry.FlowLifecycleAdapter` (FEAT-479). |

Returns: `AgentsFlow` — A wired :class:`AgentsFlow` instance ready to ``run_flow()``.

## Function `build_dev_loop_revision_flow`

Build the short revision-mode ``AgentsFlow`` (FEAT-250 G6).

Mirrors ``build_dev_loop_flow``'s declarative-materialize-then-explicit
execution: the nodes come from ``build_dev_loop_definition(revision=True)``
via the node factories, and the graph runs in explicit-edge mode (OR-join
on the ``failure_handler`` fan-in). Topology: ``development → qa →
(pass) revision_handoff → close`` / ``(fail) failure_handler``.

`build_dev_loop_revision_flow(*, dispatcher: Any, jira_toolkit: Any, git_toolkit: Any, redis_url: str, codereview_dispatcher: Optional[Any] = None, graph_memory: Optional[Any] = None, name: str = 'dev-loop-revision', publish_flow_events: bool = True, lifecycle_events: bool = True) -> AgentsFlow`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dispatcher` | `Any` |  |  |
| `jira_toolkit` | `Any` |  |  |
| `git_toolkit` | `Any` |  |  |
| `redis_url` | `str` |  |  |
| `codereview_dispatcher` | `Optional[Any]` | `None` |  |
| `graph_memory` | `Optional[Any]` | `None` | FEAT-377 TASK-1915 — optional ``DevLoopGraphMemory`` forwarded to ``QANode``/``DevLoopCloseNode``/ ``FailureHandlerNode`` (this graph has no ``research`` node, so seam 2 does not apply here). ``None`` (default) is a no-op. |
| `name` | `str` | `'dev-loop-revision'` |  |
| `publish_flow_events` | `bool` | `True` |  |
| `lifecycle_events` | `bool` | `True` |  |

Returns: `AgentsFlow`

## Function `gate_ttl_for`

Return the conf-configured TTL (seconds) for a gate ``kind``.

Conf stays out of the transport-free ``session_state`` module — this
helper is the single place gate-opening nodes and the runner read the
per-kind default from. Callers may still override per-gate via
``SessionHost.open_gate(ttl_seconds=...)``.

`gate_ttl_for(kind: GateKind) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `GateKind` |  | The gate kind. |

Returns: `int` — The TTL in seconds (``conf.DEV_LOOP_GATE_TTL_*``).
