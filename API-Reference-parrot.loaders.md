# parrot.loaders

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/loaders/__init__.py)

Document Loaders — load data from different sources for RAG.

Resolution chain for loader imports:
1. Core classes (always available — defined directly in this module)
2. parrot_loaders (ai-parrot-loaders installed package)
3. plugins.loaders (user/deploy-time plugin directory)
4. LOADER_REGISTRY (declarative registry from ai-parrot-loaders)
5. Legacy dynamic_import_helper (backward-compat submodule resolution)

## Alias `AbstractLoader`

Re-exported from [`parrot.loaders.abstract.AbstractLoader`](API-Reference-parrot.loaders.abstract).

## Alias `Document`

Re-exported from [`parrot.stores.models.Document`](API-Reference-parrot.stores.models).
