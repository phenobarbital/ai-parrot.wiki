# parrot.semantic.engines

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-semantic/src/parrot/semantic/engines/__init__.py)

Single native compiler entry point; caches contain pre-governance output only.

## Alias `CompileCache`

Re-exported from [`parrot.semantic.cache.CompileCache`](API-Reference-parrot.semantic.cache).

## Alias `CompiledQuery`

Re-exported from [`parrot.semantic.models.CompiledQuery`](API-Reference-parrot.semantic.models).

## Alias `LoadedModel`

Re-exported from [`parrot.semantic.loader.LoadedModel`](API-Reference-parrot.semantic.loader).

## Alias `NativeCompiler`

Re-exported from [`parrot.semantic.engines.native.NativeCompiler`](API-Reference-parrot.semantic.engines.native).

## Alias `SemanticQuery`

Re-exported from [`parrot.semantic.models.SemanticQuery`](API-Reference-parrot.semantic.models).

## Function `compile`

Compile under to_thread, or return immutable pre-governance cache output.

`compile(query: SemanticQuery, model: LoadedModel, dialect: str, *, cache: CompileCache | None = None) -> CompiledQuery`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `SemanticQuery` |  |  |
| `model` | `LoadedModel` |  |  |
| `dialect` | `str` |  |  |
| `cache` | `CompileCache \| None` | `None` |  |

Returns: `CompiledQuery`
