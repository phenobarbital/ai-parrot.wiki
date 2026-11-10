# parrot.knowledge.retrieval.symbols

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/knowledge/retrieval/symbols.py)

`DerivedSymbolIndex` — in-process qualname index over L0 nodes (OQ-7).

Spec §3.5.2. §4.2's original premise was false: ``graphindex/resolve.py``
is a cross-domain embedding-similarity stage, not a symbol table, and there
is no ``qualname`` field anywhere in L0. This index is instead built
in-process, at load time, from nodes already resident in the
``rustworkx.PyDiGraph`` — no L0 write, no new persistence (consistent with
the "derive, don't store" decision, spec §3.5).

## Class `DerivedSymbolIndex`

A qualname → `NodeRef` lookup index derived from resident L0 nodes.

Built once at load time over the nodes already in memory. Every
qualname suffix (full dotted path, and every trailing sub-path) is
registered, so a lookup by either the full qualname
(``"module.PayRateEngine.resolve"``) or a trailing segment
(``"resolve"``, ``"PayRateEngine.resolve"``) hits the same entries.

Ambiguity is never resolved silently: if more than one symbol shares a
looked-up suffix, `resolve` returns all of them (spec §3.5.2 —
`anchor_count` in the classifier counts these distinct candidates, so
ambiguity naturally routes a query toward ``COMPARATIVE``/``RELATIONAL``
instead of guessing).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `suffix_index` | `Mapping[str, tuple[NodeRef, ...]]` |  | ``qualname_suffix -> matching NodeRefs``. |
| `qualnames` | `Mapping[str, str]` |  | ``node_id -> full derived qualname`` (kept for introspection/cross-checking, not used by `resolve`). |

### Method `DerivedSymbolIndex.build`

Build the index over a set of resident L0 nodes.

Synchronous and I/O-free — this runs over nodes already in RAM
(spec §3.5.2). Only ``SYMBOL`` nodes are indexed; other node kinds
(``RATIONALE``, ``CONCEPT``, ...) have no qualname and are skipped.

`build(nodes: Iterable[UniversalNode], *, repo: str, rev: str) -> DerivedSymbolIndex`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `nodes` | `Iterable[UniversalNode]` |  | All L0 nodes resident for one graph (module + class + function nodes, among others). |
| `repo` | `str` |  | Repository name to stamp onto every emitted `NodeRef`. |
| `rev` | `str` |  | Concrete git SHA to stamp onto every emitted `NodeRef` — typically ``WorkspacePin.rev_of(repo)`` at request time. |

Returns: `DerivedSymbolIndex` — A populated `DerivedSymbolIndex`.

### Method `DerivedSymbolIndex.resolve`

Resolve `name` (full qualname or trailing segment) to NodeRefs.

`resolve(name: str, *, symbol_type: str | None = None) -> tuple[NodeRef, ...]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | A full dotted qualname or any trailing segment of one (e.g. ``"resolve"`` or ``"PayRateEngine.resolve"``). |
| `symbol_type` | `str \| None` | `None` | Optional filter — one of ``"module"``, ``"class"``, ``"function"``. |

Returns: `tuple[NodeRef, ...]` — ALL matching `NodeRef`s. Ambiguity is surfaced, never resolved by picking a winner — empty tuple if nothing matches.

### Method `DerivedSymbolIndex.qualname_of`

Return the derived qualname for `node_id`, if it was indexed.

`qualname_of(node_id: str) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node_id` | `str` |  |  |

Returns: `str | None`

## Alias `NodeKind`

Re-exported from [`parrot.knowledge.graphindex.schema.NodeKind`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `NodeRef`

Re-exported from [`parrot.knowledge.retrieval.models.NodeRef`](API-Reference-parrot.knowledge.retrieval.models).

## Alias `UniversalNode`

Re-exported from [`parrot.knowledge.graphindex.schema.UniversalNode`](API-Reference-parrot.knowledge.graphindex.schema).

## Attribute `logger`
