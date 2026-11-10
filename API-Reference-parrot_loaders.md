# parrot_loaders

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-loaders/src/parrot_loaders/__init__.py)

AI-Parrot Document Loaders package.

LOADER_REGISTRY maps loader names to their dotted import paths.
This enables lazy discovery without importing any loader modules at startup.

## Attribute `LOADER_REGISTRY`

Type: `dict[str, str]`
