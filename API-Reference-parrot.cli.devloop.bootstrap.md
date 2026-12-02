# parrot.cli.devloop.bootstrap

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/cli/devloop/bootstrap.py)

Embedded runtime bootstrap and preflight for ``parrot devloop``.

Checks real-mode prerequisites (Redis, claude CLI, Jira credentials,
worktree base path) and constructs the ``DevLoopRunner`` with all the
kwargs needed for both ``run()`` and ``run_revision()``.

Heavy imports (``parrot.conf``, ``parrot.flows.dev_loop.*``) are deferred
to function bodies so that ``parrot devloop --help`` stays fast.

## Class `DevFlowRuntime`

Wired dev-flow runtime (FEAT-412 topology) — mirror of DevLoopRuntime.

Captures every dependency ``build_dev_flow_runtime()`` assembled, so the
headless child (FEAT-555) can drive ``DevFlowRunner.run(...)`` and the
example console can inspect the exact kwargs the flow was built with.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `runner` | `Any` |  |  |
| `flow` | `Any` |  |  |
| `dispatcher` | `Any` |  |  |
| `dev_loop_flow_kwargs` | `Dict[str, Any]` | `dict()` |  |
| `jira_toolkit` | `Any` | `None` |  |
| `redis_url` | `str` | `''` |  |
| `model_plan` | `Any` | `None` |  |
| `graph_memory` | `Any` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `runner` | `Any` |  |  |
| `flow` | `Any` |  |  |
| `dispatcher` | `Any` |  |  |
| `dev_loop_flow_kwargs` | `Dict[str, Any]` | `field(default_factory=dict)` |  |
| `jira_toolkit` | `Any` | `None` |  |
| `redis_url` | `str` | `''` |  |
| `model_plan` | `Any` | `None` |  |
| `graph_memory` | `Any` | `None` |  |

## Class `DevLoopRuntime`

Holds the fully wired runtime components.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `runner` | `Any` |  |  |
| `flow` | `Any` |  |  |
| `dispatcher` | `Any` |  |  |
| `jira_toolkit` | `Any` | `None` |  |
| `redis_url` | `str` | `''` |  |
| `reporter` | `str` | `''` |  |
| `escalation_assignee` | `str` | `''` |  |
| `graph_memory` | `Any` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `runner` | `Any` |  |  |
| `flow` | `Any` |  |  |
| `dispatcher` | `Any` |  |  |
| `jira_toolkit` | `Any` | `None` |  |
| `redis_url` | `str` | `''` |  |
| `reporter` | `str` | `''` |  |
| `escalation_assignee` | `str` | `''` |  |
| `graph_memory` | `Any` | `None` |  |

## Class `PreflightCheck`

One preflight check result.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `passed` | `bool` |  |  |
| `hint` | `str` | `''` |  |

## Class `PreflightResult`

Aggregated preflight outcome.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `ok` | `bool` |  |  |
| `checks` | `List[PreflightCheck]` |  |  |

## Attribute `Topology`

## Function `build_dev_flow_runtime`

Preflight (dev_flow topology), then wire the FEAT-412 dev-flow runtime.

Applies the FEAT-555 decided defaults (spec §3 Module 2): the
model-plan review pair (``codereview_dispatcher=None``), the resolved
``DevFlowModelPlan``, and the same dispatcher/toolkit wiring
``build_runtime()`` uses for the dev-loop topology. Never imports from
``examples/`` (AC5).

`build_dev_flow_runtime(*, console: Optional[Console] = None) -> DevFlowRuntime`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `console` | `Optional[Console]` | `None` | Optional Rich console for preflight rendering. |

Returns: `DevFlowRuntime` — A fully wired :class:`DevFlowRuntime`.

Raises:

- `SystemExit` — If preflight fails (same contract as ``build_runtime``).

## Function `build_runtime`

Preflight, then construct the full DevLoopRunner.

Mirrors the wiring from ``examples/dev_loop/quickstart.py``.

`build_runtime(*, console: Optional[Console] = None) -> DevLoopRuntime`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `console` | `Optional[Console]` | `None` |  |

Returns: `DevLoopRuntime`

Raises:

- `SystemExit` — If preflight fails.

## Function `default_identities`

Resolve reporter and escalation identities.

Falls back to ``$USER`` when Jira identity resolution is unavailable.

`default_identities(jira_toolkit: Any) -> Tuple[str, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `jira_toolkit` | `Any` |  |  |

Returns: `Tuple[str, str]`

## Alias `get_console`

Re-exported from [`parrot.cli.console.get_console`](API-Reference-parrot.cli.console).

## Function `load_headless_brief`

Load a YAML/JSON brief for the headless child, routing on ``kind``.

``new_feature``/``enhancement`` route through
:func:`~parrot.flows.dev_flow.models.parse_dev_brief` (``DevRequestBrief``);
``feature``/``bug``/absent route through
:func:`~parrot.flows.dev_loop.models.parse_brief` (``FeatureBrief`` /
``WorkBrief``). Mirrors ``DevLoopConsole._read_brief_data``'s YAML/JSON
detection (try YAML first, fall back to JSON).

`load_headless_brief(path: str) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  | Path to the brief file. |

Returns: `Any` — A validated ``DevRequestBrief``, ``FeatureBrief``, or ``WorkBrief``.

Raises:

- `FileNotFoundError` — If ``path`` does not resolve to a file.
- `ValueError` — If ``kind`` is not one of the recognized values.

## Attribute `logger`

## Function `preflight`

Run preflight checks and render results.

Never raises — returns a PreflightResult with ``ok=False`` on failure.
FEAT-555 (S3): ``topology="dev_flow"`` makes the ``jira`` check
advisory (the dev-flow never creates issues); both topologies PING
Redis (3 s timeout) instead of only checking that a URL is configured.

`preflight(*, console: Optional[Console] = None, topology: Topology = 'dev_loop') -> PreflightResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `console` | `Optional[Console]` | `None` |  |
| `topology` | `Topology` | `'dev_loop'` |  |

Returns: `PreflightResult`
