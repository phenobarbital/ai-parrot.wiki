# parrot.handlers.thales

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-server/src/parrot/handlers/thales.py)

HTTP handler for the "Thales" research flow (FEAT-425 Module 6).

POST + polling surface (resolved in brainstorm — explicitly NOT SSE/
WebSocket):

- ``POST /api/v1/thales``                    — launch a run, returns ``run_id``
- ``GET  /api/v1/thales/{run_id}``            — status document / full result
- ``GET  /api/v1/thales/{run_id}/artifacts``  — artifact list with public URLs

Routes are registered by :func:`setup_thales_routes`. Run state lives in the
module-level :class:`RunRegistry` (in-memory; a redis backend is a spec §8
open question — this class is the seam for that later swap, per the task's
"keep the seam" instruction).

## Class `RunRegistry`

In-memory registry of Thales runs, keyed by ``run_id``.

Deliberately minimal so a redis-backed implementation can later expose
the same interface (``attach``/``get``/``record_event``/``complete``/
``fail``) without touching the handler classes.

### Method `RunRegistry.attach`

Register a newly-launched run.

`attach(run_id: str, *, runner: ThalesRunner, task: 'asyncio.Task[None]') -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `run_id` | `str` |  |  |
| `runner` | `ThalesRunner` |  |  |
| `task` | `'asyncio.Task[None]'` |  |  |

### Method `RunRegistry.get`

Look up a run's entry, or ``None`` when unknown.

`get(run_id: str) -> Optional[_RunEntry]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `run_id` | `str` |  |  |

Returns: `Optional[_RunEntry]`

### Method `RunRegistry.record_event`

Append one ``AgentsFlow`` node event to a run's status document.

`record_event(run_id: str, event: str, node_id: str, info: Dict[str, Any]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `run_id` | `str` |  |  |
| `event` | `str` |  |  |
| `node_id` | `str` |  |  |
| `info` | `Dict[str, Any]` |  |  |

### Method `RunRegistry.complete`

Mark a run completed with its final ``ThalesResult``.

`complete(run_id: str, result: ThalesResult) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `run_id` | `str` |  |  |
| `result` | `ThalesResult` |  |  |

### Method `RunRegistry.fail`

Mark a run failed, capturing the error summary (never re-raised).

`fail(run_id: str, error: BaseException) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `run_id` | `str` |  |  |
| `error` | `BaseException` |  |  |

## Class `ThalesArtifactsHandler`

``GET /api/v1/thales/{run_id}/artifacts`` — list a run's artifacts.

### Method `ThalesArtifactsHandler.get`

Return the run's artifact list with public URLs.

`get() -> web.Response`

Returns: `web.Response` — 200 with ``{"run_id", "artifacts": [ArtifactRef, ...]}`` (empty list before the run completes). 404 when ``run_id`` is unknown.

## Alias `ThalesConfig`

Re-exported from [`parrot.flows.thales.models.ThalesConfig`](API-Reference-parrot.flows.thales.models).

## Alias `ThalesResult`

Re-exported from [`parrot.flows.thales.models.ThalesResult`](API-Reference-parrot.flows.thales.models).

## Class `ThalesRunHandler`

``POST /api/v1/thales`` — launch a Thales research run.

Request body (JSON): ``{"thesis": str, "num_decks"?: int,
"sources"?: list[str], "llm"?: str}``. ``output_dir`` is deliberately
NOT an accepted field — see the security note in :meth:`post`.

### Method `ThalesRunHandler.post`

Validate the request, launch the run in the background, return ``run_id``.

`post() -> web.Response`

Returns: `web.Response` — 202 ``{"run_id": ...}`` on success. 400 when ``thesis`` is missing or ``num_decks`` is below the spec's minimum of 10.

## Alias `ThalesRunner`

Re-exported from [`parrot.flows.thales.ThalesRunner`](API-Reference-parrot.flows.thales).

## Class `ThalesStatusHandler`

``GET /api/v1/thales/{run_id}`` — poll a run's status / final result.

### Method `ThalesStatusHandler.get`

Return the run's status document.

`get() -> web.Response`

Returns: `web.Response` — 200 with ``{"run_id", "status", "node_events", ...}``; includes ``"result"`` (the full ``ThalesResult``) when ``status == "completed"``, or ``"error"`` when ``status == "failed"``. 404 when ``run_id`` is unknown.

## Function `get_run_registry`

Return the module-level :class:`RunRegistry` singleton (test seam).

`get_run_registry() -> RunRegistry`

Returns: `RunRegistry`

## Attribute `logger`

## Function `setup_thales_routes`

Register the Thales HTTP routes on the aiohttp application.

Registers three routes:
- ``POST /api/v1/thales`` → :class:`ThalesRunHandler`
- ``GET  /api/v1/thales/{run_id}`` → :class:`ThalesStatusHandler`
- ``GET  /api/v1/thales/{run_id}/artifacts`` → :class:`ThalesArtifactsHandler`

`setup_thales_routes(app: web.Application) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `web.Application` |  | The aiohttp :class:`~aiohttp.web.Application` instance. |
