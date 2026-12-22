# parrot.bots.flows.core.storage.backends.factory

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/bots/flows/core/storage/backends/factory.py)

Factory for resolving ResultStorage backends by name, instance, or env var.

## Alias `CREW_RESULT_STORAGE`

Re-exported from [`parrot.conf.CREW_RESULT_STORAGE`](API-Reference-parrot.conf).

## Alias `ResultStorage`

Re-exported from [`parrot.bots.flows.core.storage.backends.base.ResultStorage`](API-Reference-parrot.bots.flows.core.storage.backends.base).

## Alias `default_result_storage`

Re-exported from [`parrot.userstore.default_result_storage`](API-Reference-parrot.userstore).

## Function `get_result_storage`

Resolve a ``ResultStorage`` instance.

`get_result_storage(name_or_instance: Union[str, 'ResultStorage', None] = None) -> 'ResultStorage'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name_or_instance` | `Union[str, 'ResultStorage', None]` | `None` | A ``ResultStorage`` instance, a backend name string (``"redis"``, ``"postgres"``, ``"documentdb"``), or ``None``. |

Returns: `'ResultStorage'` — A ``ResultStorage`` instance.

Raises:

- `ValueError` — If the name is not found in the backend registry.
