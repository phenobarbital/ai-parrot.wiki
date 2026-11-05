# parrot_tools.querytoolkit

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-tools/src/parrot_tools/querytoolkit.py)

## Alias `AbstractToolkit`

Re-exported from [`parrot_tools.toolkit.AbstractToolkit`](ref:parrot_tools.toolkit).

## Class `QueryToolkit`

Abstract base class for DB Queries-like Toolkits.

Use this class to define a toolkit for interacting with a database
using a structured query approach. It provides methods for executing
queries, handling results, and managing database connections.

This class provides a foundation for DB Queries-like toolkits, including
common configurations and methods for interacting with the database.
It is designed to be extended by specific toolkits that implement
functionality related to DB Queries-like operations.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dsn` | `str` | `None` | Default database connection string |
| `schema` | `str` | `None` | Database schema to use |
| `credentials` | `Optional[Dict[str, Any]]` | `None` |  |
| `driver` | `Optional[str]` | `'pg'` |  |
| `program` | `Optional[str]` | `''` |  |
| `agent_id` | `Optional[str]` | `None` |  |
| `**kwargs` |  | `{}` | Additional configuration options |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `program_slug` | `str` | Get the program slug. |

## Function `get_model_from_collection`

Extract the individual record model from a collection container model.

`get_model_from_collection(collection_model: type) -> type`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `collection_model` | `type` |  | Collection model like VisitsByManagerOutput |

Returns: `type` — Individual record model like VisitsByManagerRecord

## Function `is_collection_model`

Determine if a BaseModel is a collection container (single instance with records field)
or a direct list model (List[SomeModel]).

`is_collection_model(structured_obj: type) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `structured_obj` | `type` |  | The class/type to inspect |

Returns: `bool` — True if it's a collection container, False if it's a direct list
