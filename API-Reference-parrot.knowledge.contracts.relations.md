# parrot.knowledge.contracts.relations

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/knowledge/contracts/relations.py)

Explicit, bounded LLM relation judgement (FEAT-539 M7).

Judgement happens **only** during an explicit ingest or ``relate`` call —
never during retrieval, which stays deterministic and LLM-free. For each
source contract the stage builds a deterministic candidate set (shared
counterparty, same contract family, overlapping obligation kinds), bounds
it with ``max_candidates`` and spends exactly **one** structured call.

Every outcome is logged, including ``none``: a negative judgement is
evidence too, and it is what stops the next run from re-asking. A
``conflicts_with`` pair is canonicalised (``source < target``) so a
symmetric relation needs one stored edge and traverses either way;
``references_obligation`` is directed and must be cross-contract.

## Class `ContractRelationStage`

Judge and persist contract relations at explicit relate time.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `catalog` | `ContractCatalogStore` |  | The tenant-bound catalog (judgement log + active edges). |
| `adapter` | `Any` | `None` | A ``PageIndexLLMAdapter``-shaped object; ``None`` disables judgement entirely (deterministic ingestion still works). |
| `max_candidates` | `int` | `DEFAULT_MAX_CANDIDATES` | Bound on candidates per source contract. |
| `model_name` | `str` | `''` | Recorded on every judgement for auditability. |
| `now` | `Optional[Callable[[], datetime]]` | `None` | Injectable clock. |

### Method `ContractRelationStage.build_prompt`

Render the single bounded judgement prompt for one contract.

`build_prompt(card: ContractCard, candidates: Sequence[JudgedPair], cards: dict[str, ContractCard]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `card` | `ContractCard` |  |  |
| `candidates` | `Sequence[JudgedPair]` |  |  |
| `cards` | `dict[str, ContractCard]` |  |  |

Returns: `str`

### Method `ContractRelationStage.relate`

Judge relations for the given contracts (or the whole catalog).

`relate(contract_ids: Optional[Iterable[str]] = None, *, force: bool = False) -> RelationStageReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `contract_ids` | `Optional[Iterable[str]]` | `None` | Source contracts to judge; ``None`` means every active card. |
| `force` | `bool` | `False` | Re-judge pairs that already have an active judgement, appending a new record and replacing the active result. |

Returns: `RelationStageReport` — class:`RelationStageReport`.

### Method `ContractRelationStage.related`

Return active relations touching ``contract_id``, either way.

A canonicalised ``conflicts_with`` edge is stored once; this read is
what makes it traversable from both endpoints.

`related(contract_id: str) -> list[ContractRelation]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `contract_id` | `str` |  |  |

Returns: `list[ContractRelation]`

## Attribute `DEFAULT_MAX_CANDIDATES`

## Class `JudgedPair`

One candidate pair offered to the judge.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `source_contract_id` | `str` |  |  |
| `target_contract_id` | `str` |  |  |
| `reason` | `str` | `''` |  |

## Attribute `RELATION_SYSTEM_PROMPT`

## Class `RelationBatchDraft`

Structured output of one bounded judgement call.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `judgements` | `list[RelationJudgementDraft]` |  |  |

## Class `RelationJudgementDraft`

The model's verdict for one candidate pair.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `target_contract_id` | `str` |  |  |
| `outcome` | `str` | `'none'` |  |
| `confidence` | `float` | `0.0` |  |
| `rationale` | `str` | `''` |  |
| `source_obligation_id` | `Optional[str]` | `None` |  |
| `target_obligation_id` | `Optional[str]` | `None` |  |

## Class `RelationStageReport`

What one relate run judged, wrote and invalidated.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `calls` | `int` | `0` |  |
| `judged` | `list[str]` |  |  |
| `relations` | `list[ContractRelation]` |  |  |
| `none_outcomes` | `int` | `0` |  |
| `rejected` | `list[str]` |  |  |
| `skipped` | `list[str]` |  |  |
| `invalidated` | `int` | `0` |  |
| `errors` | `list[str]` |  |  |

## Function `candidate_contracts`

Build the deterministic candidate set for one source contract.

A candidate qualifies when it shares a counterparty, belongs to the
same contract family (parent/child/sibling), or carries an overlapping
obligation kind. Ordering is deterministic — shared counterparty first,
then family, then obligation overlap, then contract id — so the same
catalog always spends its budget on the same pairs.

`candidate_contracts(card: ContractCard, catalog_cards: Sequence[ContractCard], *, max_candidates: int = DEFAULT_MAX_CANDIDATES) -> list[JudgedPair]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `card` | `ContractCard` |  | The source contract. |
| `catalog_cards` | `Sequence[ContractCard]` |  | Every other active card. |
| `max_candidates` | `int` | `DEFAULT_MAX_CANDIDATES` | Hard bound on the returned set. |

Returns: `list[JudgedPair]` — At most ``max_candidates`` candidate pairs.

## Function `canonical_pair`

Canonicalise a symmetric pair so ``(a, b)`` and ``(b, a)`` collapse.

`canonical_pair(source: str, target: str) -> tuple[str, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | `str` |  |  |
| `target` | `str` |  |  |

Returns: `tuple[str, str]`
