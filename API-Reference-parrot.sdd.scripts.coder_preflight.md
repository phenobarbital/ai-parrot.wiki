# parrot.sdd.scripts.coder_preflight

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/sdd/scripts/coder_preflight.py)

``coder_preflight.py`` — host-side MCP handshake against the ``parrot-sdd-coder`` stdio server (HOTFIX).

The worker decides "parrot-sdd-coder unavailable" from its first-turn toolset, but MCP servers connect
asynchronously, so a missing tool is not proof of unavailability. This module verifies reachability the
only reliable way: it spawns the very ``parrot-sdd-coder`` entry of the primary checkout's ``.mcp.json``
and speaks a real newline-delimited JSON-RPC 2.0 handshake (``initialize`` + paginated ``tools/list``).

Import contract: stdlib + pydantic only at module level. ``parrot.sdd.scripts.native_claude_sandbox`` is
imported lazily inside the functions that need it, because ``feature_launcher``'s tmux child runs under
``python -S`` and must never import this module.

## Attribute `DEFAULT_TIMEOUT_S`

## Attribute `PREFLIGHT_ENV`

## Attribute `PROTOCOL_VERSION`

## Class `PreflightResult`

Outcome of one ``parrot-sdd-coder`` reachability probe.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `reachable` | `bool` |  |  |
| `reason` | `str` | `''` |  |
| `tools` | `tuple[str, ...]` | `()` |  |
| `elapsed_s` | `float` | `0.0` |  |

### Method `PreflightResult.env_value`

Render the value exported as ``PARROT_SDD_CODER_PREFLIGHT``.

`env_value() -> str`

Returns: `str` — ``"reachable"`` or ``"unreachable:<reason>"`` where the reason is a single line, stripped of control characters and capped at 200 characters.

## Attribute `REQUIRED_TOOLS`

## Attribute `SERVER_NAME`

## Attribute `TIMEOUT_ENV`

## Function `main`

Serve ``parrot sdd coder preflight``: exit 0 when reachable, 3 when unreachable, 2 outside a worker worktree.

`main(argv: Sequence[str] | None = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `Sequence[str] \| None` | `None` |  |

Returns: `int`

## Function `probe_server`

Spawn one MCP stdio server entry and verify it answers the handshake with the required tools.

`probe_server(server: Mapping[str, Any], *, environ: Mapping[str, str], cwd: Path, timeout_s: float) -> PreflightResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `server` | `Mapping[str, Any]` |  | The ``mcpServers[parrot-sdd-coder]`` entry (``command``, ``args``, optional ``cwd``/``env``). |
| `environ` | `Mapping[str, str]` |  | The environment used for ``${VAR}`` expansion and as the child environment base. |
| `cwd` | `Path` |  | Fallback working directory when the entry has no ``cwd``. |
| `timeout_s` | `float` |  | Bound for the whole exchange, in seconds. |

Returns: `PreflightResult` — class:`PreflightResult`; ``reachable`` only when the server answered ``initialize`` and a (possibly paginated) ``tools/list`` exposing every :data:`REQUIRED_TOOLS` name.

## Function `run_coder_preflight`

Verify the primary checkout's ``parrot-sdd-coder`` entry answers an MCP handshake.

`run_coder_preflight(worktree: Path, *, environ: Mapping[str, str] | None = None, timeout_s: float | None = None) -> PreflightResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worktree` | `Path` |  | A path inside the linked worker worktree (the primary checkout is derived from it). |
| `environ` | `Mapping[str, str] \| None` | `None` | Environment for ``${VAR}`` expansion and the child; defaults to ``os.environ``. |
| `timeout_s` | `float \| None` | `None` | Handshake bound in seconds; defaults to ``TIMEOUT_ENV`` then ``DEFAULT_TIMEOUT_S``. |

Returns: `PreflightResult` — class:`PreflightResult`; never raises for an unreachable server.
