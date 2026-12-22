# parrot.e2e.live

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-server/src/parrot/e2e/live.py)

Live Google budget opt-in gating and the ``mcp-agent`` fixture entry point (FEAT-581, M6).

Two responsibilities, both scoped to the *optional* live tier (spec §2 "Live
Provider Budget"), never the deterministic gate:

1. **Opt-in gating and per-run budget resolution** (:func:`require_live_opt_in`,
   :func:`build_live_generation_budget`, :func:`build_live_client`) — pure,
   side-effect-free helpers safe to import and call directly from a unit test
   or from :mod:`parrot.e2e.targets.mcp` (the harness/parent process). No
   provider client is constructed until :func:`require_live_opt_in` has
   already succeeded, and :func:`require_live_opt_in` itself never touches a
   client, an env var it does not name, or the network.
2. **The ``mcp-agent`` child process entry point** (:func:`serve_live_agent_mount`,
   plus the ``python -m parrot.e2e.live`` CLI in :func:`_main`) — boots a real,
   budgeted :class:`~parrot.bots.agent.Agent` mounted at its own per-agent
   HTTP path via :class:`~parrot.mcp.agent_mount.AgentMCPMount`, exposing one
   fixture tool (``live_ask``) that delegates to that agent's real ``ask()``.
   Handshake/readiness (``initialize``/``tools/list``, both served over the
   unauthenticated-at-the-transport ``/info`` route and the per-agent PBAC
   route) never triggers generation; only an actual ``tools/call`` for
   ``live_ask`` constructs the agent and calls it.

Every symbol that would otherwise import ``parrot.bots.agent``,
``parrot.tools``, ``parrot.mcp.agent_mount``, ``parrot.mcp.oauth_server``,
``parrot.clients.factory`` or ``parrot.clients.google.budget`` at module
scope is deliberately deferred inside a function body. Importing anything
under ``parrot.tools`` transitively pulls in navconfig's app bootstrap,
which calls ``uvloop.install()`` and silently replaces the *global* asyncio
event loop policy out from under an already-running loop — corrupting the
very next ``asyncio.create_subprocess_exec`` call in the parent harness
process (the same hazard :mod:`parrot.e2e.targets.mcp` already documents and
avoids for its own ``mcp-toolkit``/``mcp-stdio`` adapters). Verified this is
not limited to ``parrot.tools``: ``parrot.clients`` (any submodule, e.g.
even the dependency-free ``parrot.clients.google.budget``) triggers the same
bootstrap through its own package ``__init__.py`` (``from .base import
...``), so it gets the identical treatment here. This module is therefore
always safe to import from the parent/harness process at module scope --
only calling :func:`build_live_generation_budget`, :func:`build_live_client`
or :func:`serve_live_agent_mount` (or running this module as ``python -m
parrot.e2e.live``, i.e. inside the freshly spawned ``mcp-agent`` child) ever
touches those heavier imports.

## Attribute `AGENT_MOUNT_BASE_PATH`

## Attribute `E2E_MAX_LLM_CALLS_ENV`

## Attribute `E2E_MODEL_ENV`

## Attribute `FIXTURE_AGENT_NAME`

## Attribute `FIXTURE_MARKER_VALUE`

## Attribute `FORWARDED_ENV_VARS`

Type: `tuple[str, ...]`

## Attribute `GOOGLE_API_KEY_ENV`

## Attribute `LIVE_API_KEY_ENV`

## Attribute `LIVE_BUDGET_ENV`

## Attribute `LIVE_PROVIDER`

## Class `LiveAskArgs`

Arguments for the ``live_ask`` fixture MCP tool.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` | `f'Call record_fixture_marker with marker={FIXTURE_MARKER_VALUE!r}.'` | Prompt sent to the real, budgeted live agent. |

## Class `LiveAskResult`

Observable, schema-validated result of one ``live_ask`` invocation.

Deliberately structured, never prose: the assertion this fixture exists
to support is "the real live call invoked the synthetic tool", not any
judgement of the model's free-form reply text.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `tool_called` | `bool` |  | Whether ``record_fixture_marker`` was actually invoked during this ``ask()`` call. |
| `marker` | `Optional[str]` | `None` | The marker value the synthetic tool recorded, if any. |
| `model` | `str` |  | The ``"google:<model-id>"`` spec actually used. |
| `calls_used` | `int` |  | The shared budget's cumulative reserved-call count after this call (spec: run-scoped, shared across sequential scenarios). |

## Class `LiveOptIn`

Captured, validated live-provider opt-in state for one E2E run.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `model` | `str` |  | The resolved ``"google:<model-id>"`` spec :func:`build_live_client` must resolve through :class:`~parrot.clients.factory.LLMFactory`. |
| `max_calls` | `int` |  | The resolved generation-attempt ceiling for the run's shared :class:`~parrot.clients.google.budget.GenerationBudget`. |
| `env_overrides` | `dict[str, str]` |  | The subset of :data:`E2E_MODEL_ENV`/:data:`E2E_MAX_LLM_CALLS_ENV` that were actually present and applied, verbatim -- persisted into evidence by the caller (never a fabricated/default value). |

## Attribute `PARROT_TEST_E2E_ENV`

## Attribute `PARROT_TEST_REAL_LLM_ENV`

## Function `build_live_client`

Resolve the pinned live model through ``LLMFactory`` with the shared budget wired in.

Must only be called after :func:`require_live_opt_in` succeeded. Never
calls the provider SDK itself -- construction alone makes no network call
(spec: "handshake/readiness performs no generation").

`build_live_client(opt_in: LiveOptIn, generation_budget: 'GenerationBudget') -> 'AbstractClient'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `opt_in` | `LiveOptIn` |  | The already-validated :class:`LiveOptIn` naming the resolved ``"google:<model-id>"`` spec. |
| `generation_budget` | `'GenerationBudget'` |  | This run's shared :class:`~parrot.clients.google.budget.GenerationBudget`. |

Returns: `'AbstractClient'` — The constructed, budgeted :class:`~parrot.clients.base.AbstractClient`.

Raises:

- `ImportError` — If ``opt_in.model``'s provider is not installed.

## Function `build_live_generation_budget`

Build the one shared :class:`GenerationBudget` for this run's live scenarios.

One instance is meant to be constructed once per run and reused by every
sequential live scenario/tool call against the same ``mcp-agent`` child
(spec §2: "sequential live scenarios reuse it and cannot create fresh
allowances per test") -- callers must not call this more than once per
run.

`build_live_generation_budget(opt_in: LiveOptIn, *, budget: Optional[LiveBudget] = None) -> 'GenerationBudget'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `opt_in` | `LiveOptIn` |  | The already-validated :class:`LiveOptIn` (only ``max_calls`` is consumed here; the byte/output/timeout ceilings come from ``budget``). |
| `budget` | `Optional[LiveBudget]` | `None` | The plan's :class:`~parrot.e2e.models.LiveBudget` defaults; a fresh default instance if omitted. |

Returns: `'GenerationBudget'` — A fresh :class:`~parrot.clients.google.budget.GenerationBudget`.

Raises:

- `E2EPrerequisiteError` — If ``ai-parrot-client-google`` is not installed.

## Function `require_live_opt_in`

Validate live opt-in flags/credential and env overrides before any client exists.

Must be called -- and must succeed -- before :func:`build_live_client` (or
anything that would construct a provider client) ever runs. Every check
here is pure env/string validation; nothing constructs a client, opens a
socket, or imports a provider SDK.

`require_live_opt_in(*, budget: Optional[LiveBudget] = None, env: Optional[Mapping[str, str]] = None) -> LiveOptIn`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `budget` | `Optional[LiveBudget]` | `None` | The plan's :class:`~parrot.e2e.models.LiveBudget` defaults (``model``/``max_calls``); a fresh default instance if omitted. |
| `env` | `Optional[Mapping[str, str]]` | `None` | The environment mapping to read. Defaults to ``os.environ`` -- tests should pass an explicit mapping instead of mutating global process state. |

Returns: `LiveOptIn` — The validated :class:`LiveOptIn` (resolved model, resolved ``max_calls``, and the env overrides actually applied).

Raises:

- `E2EPrerequisiteError` — If :data:`PARROT_TEST_E2E_ENV`,
:data:`PARROT_TEST_REAL_LLM_ENV` is not exactly ``"1"``, or
:data:`GOOGLE_API_KEY_ENV` is unset/empty.
- `E2EConfigError` — If :data:`E2E_MODEL_ENV` names a non-``google``
provider, or :data:`E2E_MAX_LLM_CALLS_ENV` is not a positive
integer.

## Function `resolve_plan_budget`

Resolve the plan budget the runner forwarded through :data:`LIVE_BUDGET_ENV`.

`resolve_plan_budget(env: Optional[Mapping[str, str]] = None) -> LiveBudget`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `env` | `Optional[Mapping[str, str]]` | `None` | Environment mapping to read; ``os.environ`` when omitted. |

Returns: `LiveBudget` — The forwarded :class:`LiveBudget`, or a default instance when the variable is unset/empty.

Raises:

- `E2EConfigError` — If the payload is not a valid ``LiveBudget`` JSON document.

## Function `serve_live_agent_mount`

Boot the standalone ``mcp-agent`` HTTP server -- the child process entry point.

Mounts exactly one agent (:data:`FIXTURE_AGENT_NAME`) at
``{host}:{port}{AGENT_MOUNT_BASE_PATH}/{FIXTURE_AGENT_NAME}`` via
:class:`~parrot.mcp.agent_mount.AgentMCPMount`, API-key authenticated
with the single ``api_key`` the spawning adapter generated. The mounted
agent exposes exactly one MCP tool, ``live_ask``
(:class:`LiveAskArgs`/:class:`LiveAskResult`), whose handler:

- Lazily constructs the real, budgeted :class:`~parrot.bots.agent.Agent`
  on first call only (never at server startup, never at handshake) --
  re-validating opt-in via :func:`require_live_opt_in` first.
- Shares one :class:`~parrot.clients.google.budget.GenerationBudget`
  across every subsequent ``live_ask`` call this process serves (spec:
  one run-scoped budget for all sequential live scenarios).
- Converts a :class:`~parrot.clients.google.budget.GenerationBudgetExceeded`
  into :class:`~parrot.e2e.errors.E2EBudgetError` at this harness
  boundary (the two packages do not share an exception hierarchy).

Runs until SIGINT/SIGTERM (:func:`_wait_for_shutdown`), then cleans up
the aiohttp runner.

`serve_live_agent_mount(*, host: str, port: int, server_name: str, api_key: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `host` | `str` |  | Loopback host to bind. |
| `port` | `int` |  | Loopback port to bind. |
| `server_name` | `str` |  | The value this run's ``/info`` responses must echo (identity check consumed by the adapter's own ``ready()``). |
| `api_key` | `str` |  | The fixed API key the spawning adapter generated; the only credential this server's single mounted agent accepts. |
