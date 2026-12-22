# parrot.knowledge.pageindex.read_ledger

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/knowledge/pageindex/read_ledger.py)

Request-local read ledger for PageIndex agentic retrieval (FEAT-843).

Records the half-open character ranges of stored segment text that read tools actually
returned. Cursors are not a ledger; only ranges recorded here are citable.

## Class `BudgetExhausted`

Internal read-budget signal, caught by the wrapper; never a provider-loop stop mechanism.

## Class `LedgerEntry`

Merged coverage of one segment of one document revision.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `doc_id` | `str` |  |  |
| `revision` | `str` |  |  |
| `seq` | `int` |  |  |
| `ranges` | `list[Range]` |  |  |
| `chars` | `int` |  |  |

## Attribute `Range`

## Class `ReadLedger`

Ranges delivered to the model in one request, plus its read budget.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `budget_chars` | `int` |  |  |
| `max_reads` | `int` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `chars_read` | `int` | Return delivered characters, including repeated reads. |
| `reads` | `int` | Return recorded read results. |
| `generation` | `Optional[int]` | Return the first non-null generation recorded by this ledger. |

### Method `ReadLedger.charge`

Grant at most the remaining characters, including allowances below 500.

Raise ``BudgetExhausted`` when ``reads >= max_reads`` or nothing is left.
Caller holds the read lock through charge, read, clipping and record.

`charge(requested_chars: int) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `requested_chars` | `int` |  |  |

Returns: `int`

### Method `ReadLedger.record`

Merge every read range in ``result`` into its document-revision-segment entry.

Touching or overlapping ranges merge; a read from another revision is a separate entry.
Records ``result.generation`` on first use and counts delivered ``chars`` and ``reads``.
Counts repeated characters again for budget accounting, independently of merged coverage.

`record(result: ReadResult) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `result` | `ReadResult` |  |  |

### Method `ReadLedger.covered`

Return sorted, disjoint ranges covered for one segment.

`covered(doc_id: str, revision: str, seq: int) -> list[Range]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `doc_id` | `str` |  |  |
| `revision` | `str` |  |  |
| `seq` | `int` |  |  |

Returns: `list[Range]`

### Method `ReadLedger.has_revision`

Return whether any segment of the document revision was recorded.

`has_revision(doc_id: str, revision: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `doc_id` | `str` |  |  |
| `revision` | `str` |  |  |

Returns: `bool`

### Method `ReadLedger.entries`

Return coverage entries sorted by document, revision, and segment sequence.

`entries() -> list[LedgerEntry]`

Returns: `list[LedgerEntry]`
