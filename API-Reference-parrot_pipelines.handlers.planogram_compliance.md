# parrot_pipelines.handlers.planogram_compliance

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-pipelines/src/parrot_pipelines/handlers/planogram_compliance.py)

HTTP handler for planogram compliance analysis with async job support.

## Alias `EndcapGeometry`

Re-exported from [`parrot_pipelines.models.EndcapGeometry`](API-Reference-parrot_pipelines.models).

## Attribute `MAX_UPLOAD_SIZE`

## Alias `PlanogramCompliance`

Re-exported from [`parrot_pipelines.planogram.plan.PlanogramCompliance`](API-Reference-parrot_pipelines.planogram.plan).

## Class `PlanogramComplianceHandler`

REST handler for planogram compliance analysis with async job support.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` |  | `()` |  |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `job_manager` | `JobManager` | Resolve JobManager lazily from the request's app. |

### Method `PlanogramComplianceHandler.setup`

Register routes and ensure JobManager is available.

`setup(app: 'WebApp', route: str = '/api/v1/planogram/compliance') -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `'WebApp'` |  |  |
| `route` | `str` | `'/api/v1/planogram/compliance'` |  |

### Method `PlanogramComplianceHandler.post`

Accept image + config_name, launch async compliance job, return 202.

`post() -> web.Response`

Returns: `web.Response`

### Method `PlanogramComplianceHandler.get`

Return job status/result or stream SSE events.

`get() -> web.Response`

Returns: `web.Response`

## Alias `PlanogramConfig`

Re-exported from [`parrot_pipelines.models.PlanogramConfig`](API-Reference-parrot_pipelines.models).
