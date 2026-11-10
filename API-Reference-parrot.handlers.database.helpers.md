# parrot.handlers.database.helpers

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-server/src/parrot/handlers/database/helpers.py)

HTTP handler exposing DatabaseAgent metadata for frontend interaction.

Provides REST endpoints for database agent configuration data:
- GET /api/v1/agents/database/roles          - List UserRole enum values
- GET /api/v1/agents/database/formats        - List OutputFormat enum values
- GET /api/v1/agents/database/intents        - List QueryIntent enum values
- GET /api/v1/agents/database/drivers        - List supported database drivers
- GET /api/v1/agents/database/schemas        - List cached schema metadata
- GET /api/v1/agents/database/schemas/{name} - Detail for a single cached schema

## Alias `DatabaseAgent`

Re-exported from [`parrot.bots.database.agent.DatabaseAgent`](API-Reference-parrot.bots.database.agent).

## Class `DatabaseDriversHandler`

Return the list of supported database drivers.

### Method `DatabaseDriversHandler.get`

List supported database drivers.

---
summary: List supported database drivers and their toolkits
tags:
- Database Agent
responses:
  "200":
    description: List of supported drivers

`get(**kwargs: Any) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` | `Any` | `{}` |  |

Returns: `web.Response`

## Class `DatabaseFormatsHandler`

Return the list of available ``OutputFormat`` values.

### Method `DatabaseFormatsHandler.get`

List all output formats.

---
summary: List database agent output formats
tags:
- Database Agent
responses:
    "200":
        description: List of output format options

`get(**kwargs: Any) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` | `Any` | `{}` |  |

Returns: `web.Response`

## Class `DatabaseIntentsHandler`

Return the list of available ``QueryIntent`` values.

### Method `DatabaseIntentsHandler.get`

List all query intents.

---
summary: List database agent query intents
tags:
- Database Agent
responses:
    "200":
        description: List of query intent options

`get(**kwargs: Any) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` | `Any` | `{}` |  |

Returns: `web.Response`

## Class `DatabaseRolesHandler`

Return the list of available ``UserRole`` values.

### Method `DatabaseRolesHandler.get`

List all user roles.

---
summary: List database agent user roles
tags:
- Database Agent
responses:
    "200":
        description: List of user role options

`get(**kwargs: Any) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` | `Any` | `{}` |  |

Returns: `web.Response`

## Class `DatabaseSchemasHandler`

Return cached schema metadata from a running ``DatabaseAgent``.

### Method `DatabaseSchemasHandler.get`

List cached schemas or detail a single schema.

---
summary: List cached schema metadata
tags:
- Database Agent
parameters:
- name: agent_id
  in: query
  required: false
  schema:
    type: string
  description: Optional agent identifier
- name: name
  in: path
  required: false
  schema:
    type: string
  description: Schema name for detail view
responses:
  "200":
    description: Cached schema information
  "404":
    description: Agent or schema not found

`get(**kwargs: Any) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` | `Any` | `{}` |  |

Returns: `web.Response`

## Alias `OutputFormat`

Re-exported from [`parrot.bots.database.models.OutputFormat`](API-Reference-parrot.bots.database.models).

## Alias `QueryIntent`

Re-exported from [`parrot.bots.database.models.QueryIntent`](API-Reference-parrot.bots.database.models).

## Attribute `SUPPORTED_DRIVERS`

Type: `List[Dict[str, str]]`

## Alias `UserRole`

Re-exported from [`parrot.bots.database.models.UserRole`](API-Reference-parrot.bots.database.models).
