# parrot.bots.database.router

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/bots/database/router.py)

## Alias `INTENT_COMPONENT_MAPPING`

Re-exported from [`parrot.bots.database.models.INTENT_COMPONENT_MAPPING`](API-Reference-parrot.bots.database.models).

## Attribute `INTENT_ROLE_MAPPING`

Type: `Dict[QueryIntent, UserRole]`

## Alias `OutputComponent`

Re-exported from [`parrot.bots.database.models.OutputComponent`](API-Reference-parrot.bots.database.models).

## Alias `QueryIntent`

Re-exported from [`parrot.bots.database.models.QueryIntent`](API-Reference-parrot.bots.database.models).

## Alias `RouteDecision`

Re-exported from [`parrot.bots.database.models.RouteDecision`](API-Reference-parrot.bots.database.models).

## Class `SchemaQueryRouter`

Routes queries with multi-schema awareness and "show me" pattern recognition.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `primary_schema` | `str` |  |  |
| `allowed_schemas` | `List[str]` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `registered_databases` | `Dict[str, str]` |  |

### Method `SchemaQueryRouter.register_database`

Register a database identifier for query routing.

`register_database(identifier: str, toolkit_name: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `identifier` | `str` |  | Keyword that triggers routing (e.g. "postgres", "pg", "bigquery"). |
| `toolkit_name` | `str` |  | Name of the toolkit to route to. |

### Method `SchemaQueryRouter.route`

Enhanced routing with database selection and role inference.

Role resolution (three-tier):
  1. Explicit ``user_role`` parameter → ``role_source="explicit"``
  2. Inferred from ``QueryIntent`` → ``role_source="inferred"``
  3. Default ``DATA_ANALYST`` → ``role_source="default"``

`route(query: str, user_role: Optional[UserRole] = None, output_components: Optional[OutputComponent] = None, intent_override: Optional[QueryIntent] = None, database: Optional[str] = None) -> RouteDecision`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  |  |
| `user_role` | `Optional[UserRole]` | `None` |  |
| `output_components` | `Optional[OutputComponent]` | `None` |  |
| `intent_override` | `Optional[QueryIntent]` | `None` |  |
| `database` | `Optional[str]` | `None` |  |

Returns: `RouteDecision`

## Alias `UserRole`

Re-exported from [`parrot.bots.database.models.UserRole`](API-Reference-parrot.bots.database.models).

## Alias `get_default_components`

Re-exported from [`parrot.bots.database.models.get_default_components`](API-Reference-parrot.bots.database.models).
