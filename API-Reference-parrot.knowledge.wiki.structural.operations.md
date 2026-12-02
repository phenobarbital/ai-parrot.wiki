# parrot.knowledge.wiki.structural.operations

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/knowledge/wiki/structural/operations.py)

Framework-free structural plane operations (FEAT-540 M3).

## Class `BlastRadiusInput`

Arguments for ``wiki_blast_radius`` / ``code_blast_radius``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `symbol` | `str` |  | A sym: id or an exact qualname |
| `relations` | `list[Literal['calls', 'extends', 'implements', 'uses', 'references', 'contains']] \| None` | `None` | Edge relations to follow (default: calls, extends, implements, uses) |
| `depth` | `int` | `2` | Maximum BFS depth |
| `include_inferred` | `bool` | `True` | Follow provenance='inferred' edges (globally-unique-name resolutions) |
| `include_tests` | `bool` | `True` | Include symbols under a tests/ path |
| `namespace` | `str \| None` | `None` |  |

## Class `CodeOutlineInput`

Arguments for ``wiki_code_outline`` / ``code_outline``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `target` | `str` |  | A file:<rel>, sym:<rel>#<qualname>, or bare relative path |
| `depth` | `int` | `2` | Maximum symbol nesting depth |
| `include_source` | `bool` | `False` | Include a capped source excerpt (sym: targets only) |
| `namespace` | `str \| None` | `None` |  |

## Alias `DEFAULT_BUDGET_TOKENS`

Re-exported from [`parrot.knowledge.wiki.context.DEFAULT_BUDGET_TOKENS`](API-Reference-parrot.knowledge.wiki.context).

## Alias `OperationResult`

Re-exported from [`parrot.knowledge.wiki.operations.OperationResult`](API-Reference-parrot.knowledge.wiki.operations).

## Alias `SymbolHit`

Re-exported from [`parrot.knowledge.wiki.structural.service.SymbolHit`](API-Reference-parrot.knowledge.wiki.structural.service).

## Alias `SymbolKind`

Re-exported from [`parrot.knowledge.wiki.symbols.SymbolKind`](API-Reference-parrot.knowledge.wiki.symbols).

## Class `SymbolLookupInput`

Arguments for ``wiki_symbol_lookup`` / ``code_symbol_lookup``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | Symbol name or qualname to look up |
| `kind` | `SymbolKind \| None` | `None` | Exact symbol kind filter |
| `language` | `str \| None` | `None` | Exact scanner-name filter (e.g. 'python') |
| `path_prefix` | `str \| None` | `None` | rel_path must start with this prefix |
| `limit` | `int` | `20` | Maximum results |
| `namespace` | `str \| None` | `None` |  |

## Function `op_blast_radius`

Run ``wiki_blast_radius`` against the context service factory.

`op_blast_radius(store: Any, params: BlastRadiusInput, **context: Any) -> OperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `Any` |  |  |
| `params` | `BlastRadiusInput` |  |  |
| `**context` | `Any` | `{}` |  |

Returns: `OperationResult`

## Function `op_code_outline`

Run ``wiki_code_outline`` against the context service factory.

`op_code_outline(store: Any, params: CodeOutlineInput, **context: Any) -> OperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `Any` |  |  |
| `params` | `CodeOutlineInput` |  |  |
| `**context` | `Any` | `{}` |  |

Returns: `OperationResult`

## Function `op_symbol_lookup`

Run ``wiki_symbol_lookup`` against the context service factory.

`op_symbol_lookup(store: Any, params: SymbolLookupInput, **context: Any) -> OperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `Any` |  |  |
| `params` | `SymbolLookupInput` |  |  |
| `**context` | `Any` | `{}` |  |

Returns: `OperationResult`

## Alias `truncate_to_tokens`

Re-exported from [`parrot.knowledge.wiki.context.truncate_to_tokens`](API-Reference-parrot.knowledge.wiki.context).
