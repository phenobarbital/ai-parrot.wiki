# parrot.knowledge.manuals.catalog

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/knowledge/manuals/catalog.py)

Authoritative, tenant-bound manual catalog protocol (FEAT-601 M4).

## Class `AnswerRecord`

One audited answer, written before release (blocked answers too).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `answer_id` | `str` |  |  |
| `asked_at` | `datetime` |  |  |
| `user` | `str` |  |  |
| `question` | `str` |  |  |
| `answer_kind` | `ProcedureAnswerKind` |  |  |
| `pattern` | `Optional[str]` | `None` |  |
| `manual_id` | `Optional[str]` | `None` |  |
| `manual_revision` | `Optional[str]` | `None` |  |
| `citations` | `list[dict[str, Any]]` |  |  |
| `allowed` | `bool` | `True` |  |
| `reason` | `Optional[str]` | `None` |  |
| `blocked_reason` | `Optional[str]` | `None` |  |

## Class `CatalogConflictError`

``expected_revision`` did not match the stored revision.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `manual_id` | `str` |  |  |
| `expected` | `Optional[int]` |  |  |
| `actual` | `Optional[int]` |  |  |

## Class `CatalogError`

Base error of the manual catalog.

## Class `DuplicateSourceError`

The source sha256 or URI already belongs to another manual.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `manual_id` | `str` |  |  |
| `source_sha256` | `str` | `''` |  |
| `source_uri` | `str` | `''` |  |

## Alias `EquipmentRef`

Re-exported from [`parrot.knowledge.manuals.models.EquipmentRef`](API-Reference-parrot.knowledge.manuals.models).

## Attribute `IDENTIFIER_RE`

## Attribute `LOW_CONFIDENCE_STEP`

## Alias `ManualCard`

Re-exported from [`parrot.knowledge.manuals.models.ManualCard`](API-Reference-parrot.knowledge.manuals.models).

## Class `ManualCatalogStore`

Async, tenant-bound authoritative store for manual cards.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str` |  |  |
| `schema` | `str` | `'manuals'` |  |
| `principal` | `Optional[str]` | `None` |  |
| `search_regconfig` | `str` | `'english'` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `tenant_id` | `str` | Return the tenant permanently bound to this store. |
| `schema` | `str` | Return the validated SQL schema. |
| `search_regconfig` | `str` | Return the validated PostgreSQL text-search configuration. |
| `principal` | `Optional[str]` | Return the configured unattended-write principal. |

### Method `ManualCatalogStore.upsert`

Atomically write a card, history row, and publication record.

`upsert(card: ManualCard, *, expected_revision: Optional[int] = None, version: Optional[ManualVersion] = None) -> UpsertResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `card` | `ManualCard` |  |  |
| `expected_revision` | `Optional[int]` | `None` |  |
| `version` | `Optional[ManualVersion]` | `None` |  |

Returns: `UpsertResult`

### Method `ManualCatalogStore.get`

Return one manual card or ``None``.

`get(manual_id: str) -> Optional[ManualCard]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `manual_id` | `str` |  |  |

Returns: `Optional[ManualCard]`

### Method `ManualCatalogStore.find_by_sha`

Return the card currently owning a source SHA-256.

`find_by_sha(sha256: str) -> Optional[ManualCard]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `sha256` | `str` |  |  |

Returns: `Optional[ManualCard]`

### Method `ManualCatalogStore.find_by_source_uri`

Return the card currently owning a source URI.

`find_by_source_uri(uri: str) -> Optional[ManualCard]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `uri` | `str` |  |  |

Returns: `Optional[ManualCard]`

### Method `ManualCatalogStore.list_cards`

List cards in stable manual-id order.

`list_cards(*, verification: Optional[VerificationState] = None, active_only: bool = True) -> list[ManualCard]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `verification` | `Optional[VerificationState]` | `None` |  |
| `active_only` | `bool` | `True` |  |

Returns: `list[ManualCard]`

### Method `ManualCatalogStore.versions`

Return immutable manual version history, oldest first.

`versions(manual_id: str) -> list[ManualVersion]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `manual_id` | `str` |  |  |

Returns: `list[ManualVersion]`

### Method `ManualCatalogStore.search`

Search cards by manual, procedure, equipment, and figure text.

`search(query: str, top_k: int = 8) -> list[SearchHit]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  |  |
| `top_k` | `int` | `8` |  |

Returns: `list[SearchHit]`

### Method `ManualCatalogStore.verification_queue`

Return verification rows in deterministic priority order.

`verification_queue(*, limit: int = 50) -> list[VerificationQueueEntry]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `limit` | `int` | `50` |  |

Returns: `list[VerificationQueueEntry]`

### Method `ManualCatalogStore.record_answer`

Persist an audit record before releasing an answer.

`record_answer(record: AnswerRecord) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` | `AnswerRecord` |  |  |

### Method `ManualCatalogStore.get_answer`

Return one audit record or ``None``.

`get_answer(answer_id: str) -> Optional[AnswerRecord]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `answer_id` | `str` |  |  |

Returns: `Optional[AnswerRecord]`

### Method `ManualCatalogStore.enqueue_publication`

Idempotently queue one publication record.

`enqueue_publication(record: PublicationRecord) -> PublicationRecord`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` | `PublicationRecord` |  |  |

Returns: `PublicationRecord`

### Method `ManualCatalogStore.pending_publications`

Return pending and failed publication work.

`pending_publications(*, limit: int = 50) -> list[PublicationRecord]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `limit` | `int` | `50` |  |

Returns: `list[PublicationRecord]`

### Method `ManualCatalogStore.claim_publication`

Claim pending work for ontology publication.

`claim_publication(*, limit: int = 1) -> list[PublicationRecord]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `limit` | `int` | `1` |  |

Returns: `list[PublicationRecord]`

### Method `ManualCatalogStore.complete_publication`

Mark a claimed row published with its receipt.

`complete_publication(record: PublicationRecord, *, receipt: str) -> PublicationRecord`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` | `PublicationRecord` |  |  |
| `receipt` | `str` |  |  |

Returns: `PublicationRecord`

### Method `ManualCatalogStore.fail_publication`

Return a claimed row to the retryable failed state.

`fail_publication(record: PublicationRecord, *, error: str) -> PublicationRecord`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` | `PublicationRecord` |  |  |
| `error` | `str` |  |  |

Returns: `PublicationRecord`

### Method `ManualCatalogStore.setup`

Create or migrate owned storage idempotently.

`setup() -> None`

### Method `ManualCatalogStore.close`

Release owned resources.

`close() -> None`

### Method `ManualCatalogStore.resolve_equipment`

Resolve equipment deterministically across every active card.

`resolve_equipment(query: str, *, limit: int = 5) -> list[EquipmentRef]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  |  |
| `limit` | `int` | `5` |  |

Returns: `list[EquipmentRef]`

## Alias `ManualVersion`

Re-exported from [`parrot.knowledge.manuals.models.ManualVersion`](API-Reference-parrot.knowledge.manuals.models).

## Alias `ProcedureAnswerKind`

Re-exported from [`parrot.knowledge.manuals.models.ProcedureAnswerKind`](API-Reference-parrot.knowledge.manuals.models).

## Class `PublicationRecord`

One durable ontology-publication outbox row.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str` |  |  |
| `manual_id` | `str` |  |  |
| `version_n` | `int` | `1` |  |
| `revision` | `int` | `1` |  |
| `target` | `PublicationTarget` | `'ontology'` |  |
| `run_id` | `str` |  |  |
| `payload` | `dict[str, Any]` |  |  |
| `state` | `PublicationState` | `'pending'` |  |
| `receipt` | `Optional[str]` | `None` |  |
| `attempts` | `int` | `0` |  |
| `last_error` | `Optional[str]` | `None` |  |
| `created_at` | `Optional[datetime]` | `None` |  |
| `updated_at` | `Optional[datetime]` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `key` | `tuple[str, str, int, int, str]` | Return the idempotency key of this row. |

## Attribute `PublicationState`

## Attribute `PublicationTarget`

## Class `SearchHit`

One manual search result.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `card` | `ManualCard` |  |  |
| `rank` | `float` | `0.0` |  |
| `matched` | `Literal['manual', 'procedure', 'equipment', 'caption']` | `'manual'` |  |

## Class `UnknownManualError`

No card with this manual_id.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `manual_id` | `str` |  |  |

## Class `UpsertResult`

The outcome of one atomic manual-card write.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `manual_id` | `str` |  |  |
| `revision` | `int` |  |  |
| `created` | `bool` | `False` |  |
| `version_n` | `int` | `1` |  |
| `queued` | `list[PublicationRecord]` |  |  |

## Class `VerificationQueueEntry`

One manual awaiting verification.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `card` | `ManualCard` |  |  |
| `reason` | `VerificationReason` |  |  |
| `items` | `list[str]` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `priority` | `int` | Return the numeric queue priority (lower runs first). |

## Attribute `VerificationReason`

## Alias `VerificationState`

Re-exported from [`parrot.knowledge.common.provenance.VerificationState`](API-Reference-parrot.knowledge.common.provenance).

## Attribute `logger`

## Function `queue_entries_for`

Derive verification-queue entries for one card without I/O.

`queue_entries_for(card: ManualCard) -> list[VerificationQueueEntry]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `card` | `ManualCard` |  | The card whose evidence, steps, and figures are inspected. |

Returns: `list[VerificationQueueEntry]` — Entries ordered by their defined verification priority.

## Function `rank_equipment`

Resolve equipment by exact or fuzzy model and alias matching.

`rank_equipment(query: str, equipment: Sequence[EquipmentRef], *, limit: int = 5) -> list[tuple[EquipmentRef, float]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | Equipment wording supplied by a caller. |
| `equipment` | `Sequence[EquipmentRef]` |  | Candidate equipment references. |
| `limit` | `int` | `5` | Maximum candidates to return. |

Returns: `list[tuple[EquipmentRef, float]]` — Candidates ordered by descending score and equipment id.

Raises:

- `RuntimeError` — If fuzzy matching is needed but ``rapidfuzz`` is unavailable.

## Function `validate_identifier`

Validate a configured SQL identifier before interpolation.

`validate_identifier(value: str, *, what: str = 'identifier') -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `str` |  | Configured schema or text-search configuration name. |
| `what` | `str` | `'identifier'` | Label used in the validation error. |

Returns: `str` — The validated identifier.

Raises:

- `ValueError` — If the value is not a plain lowercase SQL identifier.
