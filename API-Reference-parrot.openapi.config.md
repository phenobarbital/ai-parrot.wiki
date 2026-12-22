# parrot.openapi.config

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/openapi/config.py)

OpenAPI Configuration for AI-Parrot
====================================

Configure aiohttp-swagger3 with complete OpenAPI 3.0 schemas for all handlers.

## Attribute `TAGS_METADATA`

## Function `get_common_responses`

Common HTTP responses used across all endpoints.

`get_common_responses()`

## Function `get_security_schemes`

Security schemes for API authentication.

`get_security_schemes()`

## Function `setup_swagger`

Configure Swagger/OpenAPI documentation for AI-Parrot.

Enables three UI options:
- Swagger UI at /api/docs
- ReDoc at /api/docs/redoc
- RapiDoc at /api/docs/rapidoc

`setup_swagger(app: web.Application) -> web.Application`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `web.Application` |  | aiohttp Application instance |

Returns: `web.Application` — Configured application with documentation endpoints
