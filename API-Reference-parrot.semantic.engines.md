# parrot.semantic.engines

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-semantic/src/parrot/semantic/engines/__init__.py)

Single native compiler entry point; caches contain pre-governance output only.

## Alias `CompileCache`

Re-exported from [`parrot.semantic.cache.CompileCache`](ref:parrot.semantic.cache).

## Alias `CompiledQuery`

Re-exported from [`parrot.semantic.models.CompiledQuery`](ref:parrot.semantic.models).

## Alias `LoadedModel`

Re-exported from [`parrot.semantic.loader.LoadedModel`](ref:parrot.semantic.loader).

## Alias `NativeCompiler`

Re-exported from [`parrot.semantic.engines.native.NativeCompiler`](ref:parrot.semantic.engines.native).

## Alias `SemanticQuery`

Re-exported from [`parrot.semantic.models.SemanticQuery`](ref:parrot.semantic.models).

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
