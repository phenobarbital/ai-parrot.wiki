# parrot.handlers.flow_authoring

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-server/src/parrot/handlers/flow_authoring.py)

HTTP handler for natural-language workflow authoring.

Endpoints::

    POST /api/v1/flows/authoring            → 202 + {job_id}
    GET  /api/v1/flows/authoring/{job_id}   → status, progress, result
    GET  /api/v1/flows/authoring            → the request JSON Schema

Authoring is one LLM call per node plus a skeleton, a transition pass and
possibly a repair round, so a ten-node workflow is a dozen sequential model
calls — far past what an HTTP request should hold open. It therefore runs on
the ``JobManager``, following the ``video_reel.py`` template: the POST
returns immediately with a job id and the client polls.

Progress is reported through ``JobManager.report_progress`` at every stage,
so a poll answers "authoring node 4/7" rather than an opaque "running" —
which matters precisely because the run is long and made of many small
steps. That call mirrors the change to the job store, so the counter is
visible to a poll served by any worker, not only the one running the job.

## Alias `AuthoringProgress`

Re-exported from [`parrot.bots.flows.authoring.AuthoringProgress`](API-Reference-parrot.bots.flows.authoring).

## Class `FlowAuthoringHandler`

REST handler that authors a workflow from a natural-language request.

FEAT-446: every HTTP method requires an authenticated session
(mirrors ``tool_catalog.py:231`` / ``special_nodes.py:74``). No tenant
resolution here — this handler has no tenant parameter today (spec
§3 Module 4 scopes the auth requirement only; PBAC policy for
``flows:author`` is deferred to S5).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` | `Any` | `()` |  |
| `**kwargs` | `Any` | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `job_manager` | `JobManager` | Resolve the JobManager from the request's app. |

### Method `FlowAuthoringHandler.setup`

Register both the collection and the per-job routes.

`setup(app: 'WebApp', route: str = '/api/v1/flows/authoring') -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `'WebApp'` |  | The aiohttp application (or a navigator wrapper). |
| `route` | `str` | `'/api/v1/flows/authoring'` | Base route to mount on. |

### Method `FlowAuthoringHandler.post`

Submit an authoring request and return its job id.

`post() -> web.Response`

Returns: `web.Response` — ``202`` with the job id, or ``400`` when the body is unusable.

### Method `FlowAuthoringHandler.get`

Return job state when ``job_id`` is present, else the schema.

`get() -> web.Response`

Returns: `web.Response`

## Alias `FlowAuthoringOrchestrator`

Re-exported from [`parrot.bots.flows.authoring.FlowAuthoringOrchestrator`](API-Reference-parrot.bots.flows.authoring).

## Alias `FlowAuthoringRequest`

Re-exported from [`parrot.bots.flows.authoring.FlowAuthoringRequest`](API-Reference-parrot.bots.flows.authoring).

## Alias `FlowAuthoringResult`

Re-exported from [`parrot.bots.flows.authoring.FlowAuthoringResult`](API-Reference-parrot.bots.flows.authoring).

## Alias `JobManager`

Re-exported from [`parrot.handlers.jobs.JobManager`](API-Reference-parrot.handlers.jobs).

## Alias `JobStatus`

Re-exported from [`parrot.handlers.jobs.JobStatus`](API-Reference-parrot.handlers.jobs).

## Alias `build_catalog`

Re-exported from [`parrot.bots.flows.authoring.build_catalog`](API-Reference-parrot.bots.flows.authoring).
