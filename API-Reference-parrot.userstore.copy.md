# parrot.userstore.copy

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/userstore/copy.py)

Copy user-store documents from DocumentDB into Redis (FEAT-878).

Sealed values are copied verbatim and are not re-sealed.

Usage::

    python -m parrot.userstore.copy --dry-run
    python -m parrot.userstore.copy
    python -m parrot.userstore.copy --collections user_credentials,user_llm_keys --overwrite

## Alias `CollectionSpec`

Re-exported from [`parrot.userstore.collections.CollectionSpec`](API-Reference-parrot.userstore.collections).

## Class `CopyReport`

Per-collection counts produced by a copy operation.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `copied` | `dict[str, int]` | `dict()` |  |
| `skipped` | `dict[str, int]` | `dict()` |  |
| `duplicates` | `dict[str, int]` | `dict()` |  |
| `failed` | `dict[str, int]` | `dict()` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `copied` | `dict[str, int]` | `field(default_factory=dict)` |  |
| `skipped` | `dict[str, int]` | `field(default_factory=dict)` |  |
| `duplicates` | `dict[str, int]` | `field(default_factory=dict)` |  |
| `failed` | `dict[str, int]` | `field(default_factory=dict)` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `any_failed` | `bool` | Return whether at least one source document failed to copy. |

## Alias `DocumentDb`

Re-exported from [`parrot.interfaces.documentdb.DocumentDb`](API-Reference-parrot.interfaces.documentdb).

## Alias `RedisDocumentStore`

Re-exported from [`parrot.userstore.redis_documents.RedisDocumentStore`](API-Reference-parrot.userstore.redis_documents).

## Alias `USER_STORE_COLLECTIONS`

Re-exported from [`parrot.userstore.collections.USER_STORE_COLLECTIONS`](API-Reference-parrot.userstore.collections).

## Function `copy_to_redis`

Copy selected collections, defaulting to every registered user-store collection.

`copy_to_redis(collections: Sequence[str] | None = None, *, dry_run: bool = False, overwrite: bool = False) -> CopyReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `collections` | `Sequence[str] \| None` | `None` |  |
| `dry_run` | `bool` | `False` |  |
| `overwrite` | `bool` | `False` |  |

Returns: `CopyReport`

## Attribute `logger`

## Function `main`

Run the copy CLI and return 1 on document failures or 2 on bad arguments.

`main(argv: list[str] | None = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `list[str] \| None` | `None` |  |

Returns: `int`
