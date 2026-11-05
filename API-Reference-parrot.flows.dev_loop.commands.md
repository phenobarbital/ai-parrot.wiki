# parrot.flows.dev_loop.commands

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/flows/dev_loop/commands.py)

REST command endpoints — resolve a HITL gate, cancel a run (FEAT-322).

Implements **Module 7** (spec §3, goal G5 write side; proposal U3: WS for
reads / REST for commands). These are thin adapters over
:class:`DevLoopRunner`'s command surface (:meth:`DevLoopRunner.resolve_gate`,
:meth:`DevLoopRunner.cancel_run`) — no business logic lives here, and
neither handler touches a :class:`SessionHost` directly except to read the
gate's audit fields for the 409 conflict body.

Routes (registered by :func:`register_command_routes`):

* ``POST /runs/{run_id}/gates/{gate_id}/resolve`` — body
  :class:`ResolveGateRequest`. 200 envelope | 400 invalid body | 404 unknown
  run/gate | 409 already-resolved (with resolver identity + timestamp).
* ``POST /runs/{run_id}/cancel`` — body :class:`CancelRunRequest`. 200
  envelope | 404 unknown run.

Authentication/authorization are NOT handled here — the hosting aiohttp
app's own auth middleware (if any) applies to these routes like any other;
this module is deliberately auth-agnostic (out of scope, spec §3 M7).

## Class `CancelRunRequest`

Body of ``POST /runs/{run_id}/cancel``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `requested_by` | `str` |  |  |

## Class `ResolveGateRequest`

Body of ``POST /runs/{run_id}/gates/{gate_id}/resolve``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `resolution` | `Literal['approved', 'rejected']` |  |  |
| `resolved_by` | `str` |  |  |
| `comment` | `str` | `''` |  |
| `client_seq` | `int` | `0` |  |
| `answers` | `dict[str, str]` |  |  |

## Function `cancel_run_handler`

``POST /runs/{run_id}/cancel``.

`cancel_run_handler(request: web.Request) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  | The incoming aiohttp request. Path param: ``run_id``. The runner instance is read from ``request.app["dev_loop_runner"]``. |

Returns: `web.Response` — 200 ``{"envelope": <ActionEnvelope>}`` on success (terminal-sticky — a second cancel is still a 200 no-op envelope, per the reducer's total/terminal-sticky contract); 400 on a malformed body; 404 for an unknown run.

## Function `register_command_routes`

Register the gate-resolve and run-cancel REST routes on *app*.

Mirrors the ``register_*`` naming precedent
(``webhook.register_pull_request_webhook``). The runner is bound onto
``app["dev_loop_runner"]`` so the handlers can resolve it without a
closure per-route.

`register_command_routes(app: web.Application, runner: DevLoopRunner) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `web.Application` |  | The hosting aiohttp application. |
| `runner` | `DevLoopRunner` |  | The :class:`DevLoopRunner` instance backing these commands. |

## Function `resolve_gate_handler`

``POST /runs/{run_id}/gates/{gate_id}/resolve``.

`resolve_gate_handler(request: web.Request) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  | The incoming aiohttp request. Path params: ``run_id``, ``gate_id``. The runner instance is read from ``request.app["dev_loop_runner"]`` (bound by :func:`register_command_routes`). |

Returns: `web.Response` — 200 ``{"envelope": <ActionEnvelope>}`` on success; 400 on a malformed body; 404 for an unknown run or gate; 409 when the gate was already resolved (body names the first resolver + timestamp).
