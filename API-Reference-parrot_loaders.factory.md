# parrot_loaders.factory

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-loaders/src/parrot_loaders/factory.py)

## Attribute `LOADER_MAPPING`

## Function `get_loader_class`

Get the loader class for the given extension.
Lazy loads the module to avoid eager dependency loading.

`get_loader_class(extension: str)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `extension` | `str` |  |  |
