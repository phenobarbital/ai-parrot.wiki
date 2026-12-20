# parrot.e2e.targets.mcp

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-server/src/parrot/e2e/targets/mcp.py)

`mcp-toolkit` (HTTP) and `mcp-stdio` target adapters (FEAT-581, M4).

Implements two of spec §3 "M4"'s ``parrot.e2e.targets.mcp`` factories, per
spec §2 "Target and Authentication Design":

    mcp-toolkit | Real working-memory toolkit over HTTP. Poll configured
    <base_path>/info, then initialize/list/call; put/get/drop fixed data
    scoped to the run. No exact tool-count assertion.

    mcp-stdio | Run existing mcp-local entry point; validate initialize,
    notification, list/call, stdout JSON purity and EOF shutdown.
    Supervisor retains pipes.

Both adapters launch the REAL, already-shipped ``parrot`` CLI entry points
(``parrot mcp serve`` / ``parrot mcp-local``) as a child process — never a
bespoke inlined script standing in for one — via the same real-subprocess
bootstrap technique ``tests/mcp/test_mcp_local_e2e.py`` already uses:
``sys.executable -c "from parrot.cli import cli; cli(...)"``, never the
(possibly stale) installed ``parrot`` console script on ``$PATH``. Neither
adapter spawns anything itself: :meth:`prepare` only ever returns a
validated :class:`~parrot.e2e.targets.base.LaunchSpec`; the
:class:`~parrot.e2e.supervisor.E2ESupervisor` (M3) is the sole spawner.

The third ``mcp-agent`` kind this module's factory registry key maps to
(``parrot.e2e.targets._ADAPTER_REGISTRY["mcp-agent"]``) is the M6 deliverable
added by this ``MODIFY`` (TASK-3540): :func:`build_mcp_agent_adapter` spawns
the real, budgeted live-agent fixture server (``python -m parrot.e2e.live``,
:mod:`parrot.e2e.live`) that mounts one fixture tool delegating to a real
:class:`~parrot.bots.agent.Agent`'s ``ask()`` on its own per-agent HTTP path
(:class:`~parrot.mcp.agent_mount.AgentMCPMount`). Exactly like the two
adapters above, :meth:`_MCPAgentAdapter.prepare` never imports
``parrot.e2e.live``'s heavier, function-scoped dependencies
(``parrot.bots.agent``/``parrot.tools``/``parrot.mcp.agent_mount``) in this
(the caller's own) process — only the child, spawned fresh by the
supervisor, ever does. Live opt-in (``PARROT_TEST_E2E``/``PARROT_TEST_REAL_LLM``/
``GOOGLE_API_KEY``) and any ``E2E_MODEL``/``E2E_MAX_LLM_CALLS`` override are
gated inside the child, by the fixture tool itself, on first call only —
this adapter's own ``prepare()``/``ready()`` never construct a provider
client and never perform generation (spec: "handshake/readiness performs no
generation").

Neither adapter ever assumes :attr:`parrot.e2e.models.RunState.endpoint` is
populated: per :mod:`parrot.e2e.supervisor`'s own module docstring, that
field is always persisted as ``None`` (its population is explicitly left to
this M4 layer). The HTTP adapter therefore tracks its own
``run_id -> (host, port, expected server name)`` mapping, set in
:meth:`prepare` and consulted in :meth:`ready` — never a bare "the port
answered" health check: a pre-existing, unrelated service happening to
listen on the same loopback port is rejected by checking that ``/info``'s
``name`` field matches the server this adapter itself configured and
launched (spec §2: "Do not mistake a pre-existing service's health response
for the child: validate child liveness and target identity/handshake.").

The stdio adapter's :meth:`_MCPStdioAdapter.ready` never assumes an HTTP
endpoint either: a `stdio` launch has none, and this module never invents
one. Protocol-level readiness (``initialize``/``notifications/initialized``/
``tools/list``/``tools/call``, stdout JSON purity, EOF shutdown) is verified
out-of-band through the supervisor's own stdio mediation
(:meth:`parrot.e2e.supervisor.E2ESupervisor.request_stdio`) — per that
module's own docstring, the real :meth:`E2ESupervisor._await_ready` never
even calls :meth:`TargetAdapter.ready` for a ``stdio`` launch (liveness
alone is supervisor-level readiness for a retained-pipe target); this
method exists to satisfy the :class:`TargetAdapter` Protocol for any other
caller and intentionally does no I/O of its own.

## Function `build_mcp_agent_adapter`

Build the `mcp-agent` target adapter.

`build_mcp_agent_adapter() -> _MCPAgentAdapter`

Returns: `_MCPAgentAdapter` — A fresh :class:`_MCPAgentAdapter` with an empty endpoint table.

## Function `build_mcp_stdio_adapter`

Build the `mcp-stdio` target adapter.

`build_mcp_stdio_adapter() -> _MCPStdioAdapter`

Returns: `_MCPStdioAdapter` — A fresh :class:`_MCPStdioAdapter`.

## Function `build_mcp_toolkit_adapter`

Build the `mcp-toolkit` target adapter.

`build_mcp_toolkit_adapter() -> _MCPToolkitAdapter`

Returns: `_MCPToolkitAdapter` — A fresh :class:`_MCPToolkitAdapter` with an empty endpoint table.
