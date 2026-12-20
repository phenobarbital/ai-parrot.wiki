# parrot.knowledge.retrieval.policies.direct_symbol

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/knowledge/retrieval/policies/direct_symbol.py)

`DirectSymbolPolicy` — the no-traversal, no-LLM fast path (spec §5.1).

Symbol-table lookup → node body + immediate `Rationale` children. No
vector search, no general graph traversal, no LLM call. This is the
policy R1 short-circuits to, and the one that makes §4.4's escalation
argument work in the first place.

## Alias `ContextBundle`

Re-exported from [`parrot.knowledge.retrieval.models.ContextBundle`](API-Reference-parrot.knowledge.retrieval.models).

## Alias `ContextUnit`

Re-exported from [`parrot.knowledge.retrieval.models.ContextUnit`](API-Reference-parrot.knowledge.retrieval.models).

## Alias `DerivedSymbolIndex`

Re-exported from [`parrot.knowledge.retrieval.symbols.DerivedSymbolIndex`](API-Reference-parrot.knowledge.retrieval.symbols).

## Class `DirectSymbolPolicy`

Symbol-table lookup → node body + immediate rationale children.

No vector search, no FTS call, no traversal beyond the symbol's own
inbound ``EXPLAINS`` edges. Target p50 < 15 ms (spec §5.1) — not an
acceptance criterion here (spec §13); T13 measures it.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `Literal['direct_symbol']` | `'direct_symbol'` | Discriminator for the future `RetrievalPolicy` union (spec §5.0). |
| `symbols` | `DerivedSymbolIndex` |  | The `DerivedSymbolIndex` to resolve query tokens against. |
| `reader` | `SQLiteGraphReader` |  | An already-``load()``ed `SQLiteGraphReader` for node payloads (`domain_tags`, rationale traversal). |
| `node_id_by_qualname` | `dict[tuple[str, str], str]` |  | ``(path, qualname) -> node_id`` — bridges `DerivedSymbolIndex.resolve()`'s qualname-carrying `NodeRef`s back to L0 ``node_id``s, needed to fetch `domain_tags` via `reader.get_node()`. Build with `build_node_id_index`. |
| `repo` | `str` |  | Repository name this policy serves (must match a pin in the request's `WorkspacePin`). |
| `repo_path` | `Path` |  | Local filesystem working-tree path, for `read_at_rev`. |

### Method `DirectSymbolPolicy.seed`

Resolve `req.query` via the symbol index. No vector search, no FTS.

`seed(req: RetrievalRequest, graph: Any = None) -> tuple[Seed, ...]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `req` | `RetrievalRequest` |  | The retrieval request. |
| `graph` | `Any` | `None` | Unused — `DirectSymbolPolicy` needs no graph traversal to seed (accepted for `RetrievalPolicyProtocol` shape). |

Returns: `tuple[Seed, ...]` — One `Seed` per distinct resolved anchor.

### Method `DirectSymbolPolicy.expand`

Expand each seed to its immediate rationale children — nothing else.

`expand(seeds: tuple[Seed, ...], graph: Any, budget: RetrievalBudget) -> Subgraph`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `seeds` | `tuple[Seed, ...]` |  | Seed anchors from `seed`. |
| `graph` | `Any` |  | Unused (the reader is bound on `self`). |
| `budget` | `RetrievalBudget` |  | The request's `RetrievalBudget`. |

Returns: `Subgraph` — A `Subgraph` containing every seed plus its rationale children (deduplicated), truncated if `budget.deadline_ms` was exhausted mid-expansion.

### Method `DirectSymbolPolicy.prune`

Trim to `budget.max_expansion_nodes` — budget trim only, no scoring.

`prune(subgraph: Subgraph, budget: RetrievalBudget) -> Subgraph`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `subgraph` | `Subgraph` |  | The `Subgraph` from `expand`. |
| `budget` | `RetrievalBudget` |  | The request's `RetrievalBudget`. |

Returns: `Subgraph` — `subgraph`, trimmed to at most `budget.max_expansion_nodes` nodes if it exceeds that bound.

### Method `DirectSymbolPolicy.assemble`

Read content at the pinned rev and build the `ContextBundle`.

Every unit's `Evidence.digest` is computed over the exact bytes
served (TASK-2273), read at the pinned rev via `read_at_rev`
(TASK-2275) — never the working tree — so INV-2 closure holds by
construction.

`assemble(subgraph: Subgraph, budget: RetrievalBudget) -> ContextBundle`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `subgraph` | `Subgraph` |  | The (pruned) `Subgraph` to assemble. |
| `budget` | `RetrievalBudget` |  | The request's `RetrievalBudget` — `deadline_ms` bounds this stage too (INV-5). |

Returns: `ContextBundle` — The final `ContextBundle`. `truncated=True` if the deadline was hit before every node was assembled, or if `subgraph` itself already carried `truncated=True`.

## Alias `EdgeKind`

Re-exported from [`parrot.knowledge.graphindex.schema.EdgeKind`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `EdgeRef`

Re-exported from [`parrot.knowledge.retrieval.models.EdgeRef`](API-Reference-parrot.knowledge.retrieval.models).

## Alias `Evidence`

Re-exported from [`parrot.knowledge.retrieval.models.Evidence`](API-Reference-parrot.knowledge.retrieval.models).

## Alias `EvidenceOrigin`

Re-exported from [`parrot.knowledge.retrieval.models.EvidenceOrigin`](API-Reference-parrot.knowledge.retrieval.models).

## Alias `NodeKind`

Re-exported from [`parrot.knowledge.graphindex.schema.NodeKind`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `NodeRef`

Re-exported from [`parrot.knowledge.retrieval.models.NodeRef`](API-Reference-parrot.knowledge.retrieval.models).

## Alias `RetrievalBudget`

Re-exported from [`parrot.knowledge.retrieval.models.RetrievalBudget`](API-Reference-parrot.knowledge.retrieval.models).

## Alias `RetrievalRequest`

Re-exported from [`parrot.knowledge.retrieval.models.RetrievalRequest`](API-Reference-parrot.knowledge.retrieval.models).

## Alias `SQLiteGraphReader`

Re-exported from [`parrot.knowledge.graphindex.sqlite_reader.SQLiteGraphReader`](API-Reference-parrot.knowledge.graphindex.sqlite_reader).

## Alias `Seed`

Re-exported from [`parrot.knowledge.retrieval.policies.base.Seed`](API-Reference-parrot.knowledge.retrieval.policies.base).

## Alias `Subgraph`

Re-exported from [`parrot.knowledge.retrieval.policies.base.Subgraph`](API-Reference-parrot.knowledge.retrieval.policies.base).

## Alias `UniversalNode`

Re-exported from [`parrot.knowledge.graphindex.schema.UniversalNode`](API-Reference-parrot.knowledge.graphindex.schema).

## Function `build_node_id_index`

Build the ``(path, qualname) -> node_id`` index `DirectSymbolPolicy` needs.

`DerivedSymbolIndex.resolve()` (TASK-2276) returns qualname-carrying
`NodeRef`s with no `node_id` attached, but `DirectSymbolPolicy` needs
the L0 `node_id` back (to fetch `domain_tags` via
`reader.get_node()`). This index bridges that gap, using the SAME
qualname-derivation rule the policy uses when it fabricates a
`NodeRef` for a rationale child: the `DerivedSymbolIndex`-computed
qualname for ``SYMBOL`` nodes, falling back to the node's own
``title`` for non-``SYMBOL`` nodes (``RATIONALE`` has no qualname of
its own).

`build_node_id_index(nodes: Iterable[UniversalNode], symbols: DerivedSymbolIndex) -> dict[tuple[str, str], str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `nodes` | `Iterable[UniversalNode]` |  | The same L0 nodes `symbols` was built from — must include every node `DirectSymbolPolicy` might need to assemble (symbols AND their rationale children). |
| `symbols` | `DerivedSymbolIndex` |  | The `DerivedSymbolIndex` built from `nodes`. |

Returns: `dict[tuple[str, str], str]` — ``(source_uri, qualname_or_title) -> node_id``.

## Alias `derive_digest`

Re-exported from [`parrot.knowledge.retrieval.digest.derive_digest`](API-Reference-parrot.knowledge.retrieval.digest).

## Alias `extract_features`

Re-exported from [`parrot.knowledge.retrieval.features.extract_features`](API-Reference-parrot.knowledge.retrieval.features).

## Attribute `logger`

## Alias `read_at_rev`

Re-exported from [`parrot.knowledge.retrieval.pin.read_at_rev`](API-Reference-parrot.knowledge.retrieval.pin).

## Function `read_file_sha1`

Read the per-file ``sha1`` for `source_uri` from the ``files`` table.

Correctness fix (found in code review): ``domain_tags["sha1"]`` is
populated ONLY on module nodes (`extractors/code.py:155-157`).
Falling back to it for a `DigestScope.FILE`-eligible node that isn't a
module (chiefly `RATIONALE` nodes, per spec §3.5.1) silently starves
`derive_digest` of a `file_sha1`, which then falls through to
`DigestScope.SUMMARY` instead — a real-but-hidden weakening of INV-2
for exactly the node kind the spec calls out as the load-bearing case.
This reads the `files` table directly so `FILE` scope is actually
reachable for non-module nodes.

`SQLiteGraphReader` exposes no public accessor for the ``files``
table — this reads its already-open connection directly (``_conn``,
private), the same precedent as `_rationale_children`'s ``_g`` access,
rather than modifying `sqlite_reader.py` (out of scope, spec §1.2).

`read_file_sha1(reader: Any, source_uri: str) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `reader` | `Any` |  | The `SQLiteGraphReader` (or reader-shaped test double — duck-typed callers that lack ``_conn`` degrade to ``None`` rather than raising). |
| `source_uri` | `str` |  | The node's ``source_uri``. |

Returns: `str | None` — The stored ``sha1``, or ``None`` if unavailable — callers then fall back to `DigestScope.SUMMARY`, same as before this fix, never worse.
