# navrules.storages.abstract

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/navrules/src/navrules/storages/abstract.py)

AbstractStorage: async source of rule definitions.

Generic version of the rewards storage contract: a storage yields plain spec
dicts; turning specs into domain objects (rewards, payrate policies...) is
the consumer's job (rewards keeps its ``_create_rewards`` factory).

## Class `AbstractStorage`

Async context-managed source of rule definitions.

### Method `AbstractStorage.load`

Load and return all definition dicts from the storage.

`load() -> list[dict[str, Any]]`

Returns: `list[dict[str, Any]]`

### Method `AbstractStorage.open`

Open the storage connection (optional override).

`open() -> None`

### Method `AbstractStorage.close`

Close the storage connection (optional override).

`close() -> None`

## Class `StorageError`

Raised on storage open/read failures.
