# parrot.integrations.devloop.process

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-integrations/src/parrot/integrations/devloop/process.py)

Headless child supervisor (spec §3 Module 6; design research S7/S8).

## Alias `DevLoopIntegrationConfig`

Re-exported from [`parrot.integrations.devloop.models.DevLoopIntegrationConfig`](API-Reference-parrot.integrations.devloop.models).

## Class `HeadlessHandshakeView`

Mirror of the child's ``HeadlessHandshake`` (TASK-3197) — the one stdout line the parent waits for.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `Literal['ready']` |  |  |
| `run_id` | `str` |  |  |
| `command_endpoint` | `str` |  |  |
| `kind` | `str` |  |  |
| `pid` | `int` |  |  |

## Class `HeadlessRunProcess`

One ``parrot devloop run --headless`` child, drained continuously from spawn to exit.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `proc` | `'asyncio.subprocess.Process'` |  |  |
| `socket_path` | `Optional[str]` |  |  |
| `brief_path` | `str` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `pid` | `int` | The child's process id. |

### Method `HeadlessRunProcess.spawn`

Spawn the child (session leader, both pipes captured, token only via env).

`spawn(*, config: DevLoopIntegrationConfig, run_id: str, brief_path: str, socket_path: Optional[str], port: Optional[int], token: str) -> 'HeadlessRunProcess'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `DevLoopIntegrationConfig` |  | The bot's ``devloop:`` config (supplies ``command``/``repo_path``). |
| `run_id` | `str` |  | The externally minted run id. |
| `brief_path` | `str` |  | Path to the brief file the child loads. |
| `socket_path` | `Optional[str]` |  | Unix socket path, or ``None`` to use ``port``. |
| `port` | `Optional[int]` |  | 127.0.0.1 port (``0`` = ephemeral) when ``socket_path`` is ``None``. |
| `token` | `str` |  | The per-run bearer capability, passed only via env. |

Returns: `'HeadlessRunProcess'` — The wired :class:`HeadlessRunProcess`.

### Method `HeadlessRunProcess.wait_ready`

Await the first stdout line that validates as a handshake.

`wait_ready(timeout: float) -> HeadlessHandshakeView`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `timeout` | `float` |  | Seconds to wait before giving up. |

Returns: `HeadlessHandshakeView` — The validated :class:`HeadlessHandshakeView`.

Raises:

- `SpawnError` — The child exited/closed stdout before a handshake
appeared, or timed out (the child is terminated on timeout).

### Method `HeadlessRunProcess.wait`

Await the child's exit code, after its reader tasks finish draining.

`wait() -> int`

Returns: `int`

### Method `HeadlessRunProcess.stderr_tail`

Return up to the last ``_RING_BYTES`` bytes of stderr, decoded.

`stderr_tail() -> str`

Returns: `str`

### Method `HeadlessRunProcess.terminate`

SIGTERM, then SIGKILL after ``grace`` seconds.

Only the child's own pid is signaled — never its process group —
because ``start_new_session=True`` makes it a session leader (G7).

`terminate(grace: float = 10.0) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `grace` | `float` | `10.0` | Seconds to await a clean exit after SIGTERM. |

### Method `HeadlessRunProcess.cleanup`

Remove the socket file and brief file if still present (idempotent, parent-side).

`cleanup() -> None`

## Alias `SpawnError`

Re-exported from [`parrot.integrations.devloop.models.SpawnError`](API-Reference-parrot.integrations.devloop.models).
