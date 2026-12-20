# parrot.cli.devloop.headless

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/cli/devloop/headless.py)

Headless child mode for ``parrot devloop run`` (FEAT-555 Module 1).

Non-interactive child process driven by the Slack/dev-loop integration
(``parrot.integrations.devloop``, out of this module's scope): load a
brief, preflight for its topology, build the matching runtime, mount the
existing gate-resolve/cancel REST routes on a private Unix socket or
127.0.0.1 TCP port behind a per-run bearer token, print exactly one JSON
handshake line on stdout, run the flow to completion, and exit with a
status code the parent can act on.

All logging is routed to stderr — stdout carries the single
:class:`HeadlessHandshake` line and nothing else.

## Class `HeadlessExit`

Process exit codes: 0 completed, 1 failed, 2 cancelled, 3 bootstrap/preflight failure.

## Class `HeadlessHandshake`

Single JSON line printed to stdout once the command endpoint is listening.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `Literal['ready']` | `'ready'` |  |
| `run_id` | `str` |  |  |
| `command_endpoint` | `str` |  |  |
| `kind` | `Literal['bug', 'enhancement', 'new_feature', 'feature']` |  |  |
| `pid` | `int` |  |  |

## Alias `cancel_run_handler`

Re-exported from [`parrot.flows.dev_loop.commands.cancel_run_handler`](API-Reference-parrot.flows.dev_loop.commands).

## Attribute `logger`

## Function `mount_command_endpoint`

Mount the gate-resolve / cancel routes on a Unix socket or TCP port.

Registers the routes by hand (rather than calling
:func:`~parrot.flows.dev_loop.commands.register_command_routes`
directly) so the cancel route can be wrapped: a 200 response fires
``on_cancelled`` (design research S7 — ``DevLoopRunner.cancel_run``
only records the ``run/cancelled`` action; it does not stop the flow).
Every request in both modes must carry the per-run bearer token (S4).

`mount_command_endpoint(runner: Any, *, socket_path: Optional[str], port: Optional[int], token: str, on_cancelled: Callable[[], None]) -> tuple[web.AppRunner, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `runner` | `Any` |  | The ``DevLoopRunner``/``DevFlowRunner`` backing the routes. |
| `socket_path` | `Optional[str]` |  | Unix socket path. Takes precedence over ``port``. |
| `port` | `Optional[int]` |  | 127.0.0.1 port (``0`` = ephemeral) used when ``socket_path`` is ``None``. |
| `token` | `str` |  | The bearer token every request must present. |
| `on_cancelled` | `Callable[[], None]` |  | Callback fired once the cancel route succeeds. |

Returns: `tuple[web.AppRunner, str]` — A ``(app_runner, command_endpoint)`` tuple, where ``command_endpoint`` is ``"unix://<path>"`` or ``"http://127.0.0.1:<port>"``.

## Alias `resolve_gate_handler`

Re-exported from [`parrot.flows.dev_loop.commands.resolve_gate_handler`](API-Reference-parrot.flows.dev_loop.commands).

## Function `run_headless`

Run one brief headless, end to end.

Loads the brief, preflights + builds the matching runtime (dev-loop
for ``WorkBrief``/``FeatureBrief``, dev-flow for ``DevRequestBrief``),
mounts the command endpoint, prints the handshake, runs the flow as a
cancellable task, and maps the outcome to a :class:`HeadlessExit` code.
Never raises.

`run_headless(*, brief_path: str, run_id: Optional[str], command_socket: Optional[str], command_port: Optional[int], cancel_grace: float = 30.0) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `brief_path` | `str` |  | Path to the YAML/JSON brief file. |
| `run_id` | `Optional[str]` |  | Externally minted run id, or ``None`` to generate one. |
| `command_socket` | `Optional[str]` |  | Unix socket path for the command endpoint. |
| `command_port` | `Optional[int]` |  | 127.0.0.1 port (``0`` = ephemeral) when ``command_socket`` is not given. |
| `cancel_grace` | `float` | `30.0` | Seconds to await the run task's unwind after a cancel before returning ``CANCELLED`` anyway. |

Returns: `int` — The process exit code (see :class:`HeadlessExit`).
