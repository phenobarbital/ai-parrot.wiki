# parrot.knowledge.retrieval.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/knowledge/retrieval/models.py)

Node identity primitives for the GraphIndex Retrieval Layer.

Implements spec §3.1 (FEAT-435, TASK-2270): ``NodeRef``, the
``parrot-graph://`` URI scheme, and ``EdgeRef``.

``NodeRef`` is the identity primitive for the whole retrieval layer: every
``Evidence`` (TASK-2271), every ``WikiPage.scope`` (TASK-2283), and every
resolved anchor (TASK-2276) is one. It must round-trip losslessly through
the ``parrot-graph://`` URI form so a ``ContextBundle`` can be serialized,
replayed offline, and cited in a trace (spec §8).

Corrected from the spec's original draft (verified against
``parrot/knowledge/graphindex/schema.py``): ``NodeKind`` has a single
``SYMBOL`` member — there is no ``Module``/``Class``/``Function`` split in
the enum. That distinction lives in ``domain_tags["symbol_type"]`` on L0
nodes, so ``NodeRef`` carries both ``kind: NodeKind`` and
``symbol_type: str | None`` as separate fields (spec §3.1, §14.2).

## Class `ContextBundle`

The retrieval layer's output: a bounded, attributable set of units.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `schema_version` | `Literal[1]` | `1` | Bump on any breaking change to this shape. Declared explicitly (unlike `EventEnvelope`'s past omission) so persisted and traced bundles remain interpretable across versions. |
| `units` | `tuple[ContextUnit, ...]` |  | The retrieved, budget-bounded context units. |
| `decision` | `Any` |  | The full routing trace that produced this bundle — `RetrievalRoutingDecision` (TASK-2278). Typed ``Any`` here because that model does not exist yet; tighten the annotation when TASK-2278 lands. |
| `truncated` | `bool` |  | INV-5 — ``True`` iff the budget was exhausted before the policy completed. Partial results are flagged, never disguised. |
| `stale_sources` | `tuple[NodeRef, ...]` | `()` | INV-2 — nodes whose backing wiki section was served stale (with a staleness marker) rather than freshly regenerated. |
| `token_total` | `int` |  | Sum of ``token_estimate`` across ``units``. |
| `elapsed_ms` | `float` |  | Wall-clock time spent producing this bundle. |
| `mixed_freshness` | `bool` | `False` | RQ-2 — ``True`` when the selected `WikiSection`s do not all share one `coherence_group`, i.e. the bundle describes more than one point-in-time state of the code. Surfaced, not prevented. |
| `index_pin_mismatch` | `bool` | `False` | §3.5.3 — ``True`` when the sampled pin-coherence check found a mismatch and the request was served anyway under ``budget.allow_stale``. |
| `boundary_truncation` | `bool` | `False` | §5.3.1 — ``True`` when traversal was terminated at a cross-repo boundary because the target repo is absent from `WorkspacePin.pins`. |

## Class `ContextUnit`

A single attributable piece of retrieved context.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  | The source excerpt or wiki prose actually served to the caller. |
| `evidence` | `Evidence` |  | Provenance for ``text`` — see `Evidence`. |
| `token_estimate` | `int` |  | Estimated token count of ``text``, used for budget accounting against `RetrievalBudget.max_tokens`. |

## Alias `DigestScope`

Re-exported from [`parrot.knowledge.retrieval.digest.DigestScope`](API-Reference-parrot.knowledge.retrieval.digest).

## Alias `EdgeKind`

Re-exported from [`parrot.knowledge.graphindex.schema.EdgeKind`](API-Reference-parrot.knowledge.graphindex.schema).

## Class `EdgeRef`

A single traversed edge, recording how a node was reached from a seed.

Used by ``Evidence.edge_path`` (TASK-2271) to make PPR/expansion traces
replayable and attributable (spec §3.2, §3.5.3).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | `NodeRef` |  | The edge's source ``NodeRef``. |
| `target` | `NodeRef` |  | The edge's target ``NodeRef``. |
| `kind` | `EdgeKind` |  | The L0 ``EdgeKind`` (``CONTAINS``, ``REFERENCES``, ...). |
| `derivation` | `Literal['ast', 'package_metadata']` |  | How the edge was derived — ``"ast"`` for intra-repo parser-exact edges, ``"package_metadata"`` for cross-repo edges resolved via ``PackageRepoMap`` (spec §5.3.1). |

## Class `Evidence`

Provenance for a single retrieved unit, sufficient to attribute it.

Satisfies INV-4: every unit in a `ContextBundle` must be traceable to
``file:line_span`` at a concrete rev, except `RATIONALE`-kind evidence
(``line_span`` may be ``None`` until the L0 lineno fix lands — RQ-4).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `node` | `NodeRef` |  | The `NodeRef` this evidence is about. |
| `digest` | `str` |  | Content hash of the L0 node at ``rev``, computed over the bytes actually served (spec §3.5.1). Populated by TASK-2273; this task only defines the field. |
| `digest_scope` | `DigestScope` |  | The granularity the digest was computed at — see `DigestScope` (spec §3.5.1, TASK-2273). |
| `line_span` | `tuple[int, int] \| None` | `None` | ``(start_line, end_line)``, or ``None`` for nodes with no line span (rationale, module-level, synthetic nodes). |
| `edge_path` | `tuple[EdgeRef, ...]` | `()` | How this node was reached from the seed set — empty for direct hits (`DirectSymbolPolicy`), populated for traversal policies. |
| `origin` | `EvidenceOrigin` |  | Where the served text came from — see `EvidenceOrigin`. |
| `score` | `float` |  | Policy-local relevance score. **Not comparable across policies** — each policy has its own scale and semantics; do not sort or threshold scores from different policies together. |

## Class `EvidenceOrigin`

Where a `ContextUnit`'s text came from.

Closed set, widened pre-emptively for the cross-corpus bridge (OQ-6).
The ``L2_*`` members are **RESERVED**: declared now so the union is
stable across a future spec, but no retrieval policy in THIS feature may
emit them until the cross-corpus bridge spec lands. Emitting a reserved
origin from a policy is a contract violation, caught by the
TASK-2272 parametrised contract test.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `L0_SOURCE` |  | Raw source excerpt read directly from the L0 graph. |
| `L1_WIKI` |  | Prose from an LLM-synthesized `WikiSection`. |
| `L1_RATIONALE` |  | Prose sourced from a `Rationale` L0 node / wiki ``## Rationale`` section. |
| `L2_DOC` |  | RESERVED — ADRs, SDD specs, tickets. Not emittable in v1. |
| `L2_NORM` |  | RESERVED — legal/regulatory clauses (Fieldsync). Not emittable in v1. |
| `L2_EXTERNAL` |  | RESERVED — third-party dependency docs. Not emittable in v1. |

## Alias `NodeKind`

Re-exported from [`parrot.knowledge.graphindex.schema.NodeKind`](API-Reference-parrot.knowledge.graphindex.schema).

## Class `NodeRef`

Identity of a single L0 node, addressable via a ``parrot-graph://`` URI.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `repo` | `str` |  | Repository name (e.g. ``"ai-parrot"``, ``"fieldsync"``). |
| `rev` | `str` |  | Concrete git SHA the node was resolved at. Never a symbolic ref (``HEAD``, branch names, tags) — validated at construction. |
| `path` | `str` |  | Repo-relative file path the node lives in. |
| `kind` | `NodeKind` |  | The L0 ``NodeKind`` (``SYMBOL``, ``RATIONALE``, ``SECTION``, ``CONCEPT``, ...). Real L0 enum — see ``parrot.knowledge.graphindex.schema.NodeKind``. |
| `symbol_type` | `str \| None` | `None` | For ``SYMBOL`` nodes, one of ``"module"``, ``"class"``, ``"function"`` — read from L0's ``domain_tags["symbol_type"]``. ``None`` for non-symbol node kinds. |
| `qualname` | `str` |  | Dotted qualified name (module.Class.method). Derived, not read verbatim from L0 (spec §3.5.2) — this task only defines the identity shape, not how qualnames are computed (TASK-2276). |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `uri` | `str` | Serialize to ``parrot-graph://{repo}@{rev}/{path}#{kind}:{qualname}``. |

### Method `NodeRef.parse`

Parse a ``parrot-graph://`` URI back into a ``NodeRef``.

Exact inverse of ``.uri``. Splitting order (deliberately, so paths
containing ``#`` or ``@`` still round-trip):

1. Split off the fragment on the LAST ``#``.
2. Split off the path on the FIRST ``/`` after the authority
   (``rev`` never contains ``/``, so this boundary is unambiguous).
3. Split ``repo`` from ``rev`` on the LAST ``@`` (``rev`` never
   contains ``@``, so a ``repo`` containing ``@`` still survives).
4. Split ``kind[symbol_type]`` from ``qualname`` on the FIRST ``:``.

`parse(uri: str) -> NodeRef`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `uri` | `str` |  | A ``parrot-graph://`` URI, typically produced by ``.uri``. |

Returns: `NodeRef` — The parsed ``NodeRef``.

Raises:

- `ValueError` — If the URI does not start with the expected scheme
or is missing a required component.

## Attribute `RESERVED_ORIGINS`

Type: `frozenset[EvidenceOrigin]`

## Class `RetrievalBudget`

Bounds a retrieval request must respect (INV-5: budget honesty).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `deadline_ms` | `int` | `800` | Wall-clock deadline for the whole request. Policies are interruptible and must return the best partial result rather than overrun. |
| `max_tokens` | `int` | `12000` | Maximum total token budget across all `ContextUnit`s. |
| `max_llm_calls` | `int` | `0` | ``0`` = synthesis-free path (no L1 regeneration allowed); ``>0`` permits L1 lazy fill / regeneration. |
| `max_expansion_nodes` | `int` | `400` | Upper bound on nodes visited during traversal (`expand` stage of `RetrievalPolicyProtocol`). |
| `allow_stale` | `bool` | `True` | Whether a stale `WikiSection` may be served with a staleness marker, versus falling back to L0 source excerpts. |

## Class `RetrievalRequest`

A single retrieval request over a pinned workspace.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | The natural-language question to answer. |
| `workspace` | `Any` |  | The frozen set of repo/rev pins this request is scoped to. Typed ``Any`` here because `WorkspacePin` (TASK-2274) does not exist yet; tighten the annotation when it lands. |
| `budget` | `RetrievalBudget` | `RetrievalBudget()` | The `RetrievalBudget` this request must respect. |
| `policy_override` | `Any \| None` | `None` | Escape hatch — bypasses `QueryClassifier` and forces a specific policy. Logged with ``matched_rule="OVERRIDE"``. Typed ``Any`` here because `RetrievalPolicy` (TASK-2280 onward) does not exist yet. |

## Attribute `logger`
