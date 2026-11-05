# parrot.stores.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/stores/models.py)

Store data models.

``SearchResult`` and ``StoreConfig`` moved to :mod:`parrot.models.stores`
(the dependency-free core models package) so that consumers can import the
data contracts without triggering ``parrot.stores.__init__`` (which pulls in
``AbstractStore`` and the heavy store/embedding backends). They are
re-exported here for backward compatibility — existing
``from parrot.stores.models import SearchResult, StoreConfig`` keeps working.

## Class `DistanceStrategy`

Enumerator of the Distance strategies for calculating distances
between vectors.

## Class `Document`

A simple document model for adding data to the vector store.
This replaces langchain.docstore.document.Document.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `page_content` | `str` |  |  |
| `metadata` | `Dict[str, Any]` |  |  |

## Alias `SearchResult`

Re-exported from [`parrot.models.stores.SearchResult`](API-Reference-parrot.models.stores).

## Alias `StoreConfig`

Re-exported from [`parrot.models.stores.StoreConfig`](API-Reference-parrot.models.stores).
