# parrot.interfaces.vector

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/interfaces/vector.py)

VectorInterface - Interface for vector store and search functionality.

This interface provides methods for managing vector stores and performing
various search operations including ensemble search and result fusion.

## Alias `AbstractStore`

Re-exported from [`parrot.stores.AbstractStore`](API-Reference-parrot.stores).

## Alias `StoreConfig`

Re-exported from [`parrot.models.stores.StoreConfig`](API-Reference-parrot.models.stores).

## Class `VectorInterface`

Interface for vector store management and search operations.

This interface provides methods for:
- Configuring and managing vector stores
- Performing ensemble searches (similarity + MMR)
- Combining and reranking search results
- Reciprocal rank fusion

### Method `VectorInterface.configure_store`

Configure Vector Store.

`configure_store(**kwargs)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` |  | `{}` |  |

### Method `VectorInterface.define_store`

Define the Vector Store.

`define_store(vector_store: str = 'postgres', **kwargs)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `vector_store` | `str` | `'postgres'` |  |
| `**kwargs` |  | `{}` |  |

## Alias `supported_stores`

Re-exported from [`parrot.stores.supported_stores`](API-Reference-parrot.stores).
