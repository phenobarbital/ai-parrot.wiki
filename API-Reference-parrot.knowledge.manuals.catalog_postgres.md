# parrot.knowledge.manuals.catalog_postgres

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/knowledge/manuals/catalog_postgres.py)

Postgres implementation of the tenant-bound manual catalog.

## Attribute `MANUALS_DDL`

Type: `tuple[str, ...]`

## Attribute `MAX_QUEUE_LIMIT`

## Attribute `MAX_SEARCH_TOP_K`

## Class `PostgresManualCatalog`

Production Postgres backend for one manual-catalog tenant.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dsn` | `Optional[str]` | `None` |  |
| `pool` | `Any` | `None` |  |
| `tenant_id` | `str` |  |  |
| `schema` | `str` | `'manuals'` |  |
| `principal` | `Optional[str]` | `None` |  |
| `search_regconfig` | `str` | `'english'` |  |
| `now` | `Callable[[], datetime]` | `_utcnow` |  |

### Method `PostgresManualCatalog.ddl`

Render identifier-safe tenant DDL.

`ddl() -> list[str]`

Returns: `list[str]`

### Method `PostgresManualCatalog.setup`

Create catalog storage idempotently.

`setup() -> None`

### Method `PostgresManualCatalog.close`

Close only a pool this catalog owns.

`close() -> None`

### Method `PostgresManualCatalog.upsert`

Atomically store a card, immutable version, and publication record.

`upsert(card: ManualCard, *, expected_revision: Optional[int] = None, version: Optional[ManualVersion] = None) -> UpsertResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `card` | `ManualCard` |  |  |
| `expected_revision` | `Optional[int]` | `None` |  |
| `version` | `Optional[ManualVersion]` | `None` |  |

Returns: `UpsertResult`

### Method `PostgresManualCatalog.get`

`get(manual_id: str) -> Optional[ManualCard]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `manual_id` | `str` |  |  |

Returns: `Optional[ManualCard]`

### Method `PostgresManualCatalog.find_by_sha`

`find_by_sha(sha256: str) -> Optional[ManualCard]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `sha256` | `str` |  |  |

Returns: `Optional[ManualCard]`

### Method `PostgresManualCatalog.find_by_source_uri`

`find_by_source_uri(uri: str) -> Optional[ManualCard]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `uri` | `str` |  |  |

Returns: `Optional[ManualCard]`

### Method `PostgresManualCatalog.list_cards`

`list_cards(*, verification: Optional[str] = None, active_only: bool = True) -> list[ManualCard]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `verification` | `Optional[str]` | `None` |  |
| `active_only` | `bool` | `True` |  |

Returns: `list[ManualCard]`

### Method `PostgresManualCatalog.versions`

`versions(manual_id: str) -> list[ManualVersion]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `manual_id` | `str` |  |  |

Returns: `list[ManualVersion]`

### Method `PostgresManualCatalog.search`

`search(query: str, top_k: int = 8) -> list[SearchHit]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  |  |
| `top_k` | `int` | `8` |  |

Returns: `list[SearchHit]`

### Method `PostgresManualCatalog.verification_queue`

`verification_queue(*, limit: int = 50) -> list[VerificationQueueEntry]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `limit` | `int` | `50` |  |

Returns: `list[VerificationQueueEntry]`

### Method `PostgresManualCatalog.record_answer`

`record_answer(record: AnswerRecord) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` | `AnswerRecord` |  |  |

### Method `PostgresManualCatalog.get_answer`

`get_answer(answer_id: str) -> Optional[AnswerRecord]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `answer_id` | `str` |  |  |

Returns: `Optional[AnswerRecord]`

### Method `PostgresManualCatalog.enqueue_publication`

`enqueue_publication(record: PublicationRecord) -> PublicationRecord`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` | `PublicationRecord` |  |  |

Returns: `PublicationRecord`

### Method `PostgresManualCatalog.pending_publications`

`pending_publications(*, limit: int = 50) -> list[PublicationRecord]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `limit` | `int` | `50` |  |

Returns: `list[PublicationRecord]`

### Method `PostgresManualCatalog.claim_publication`

`claim_publication(*, limit: int = 1) -> list[PublicationRecord]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `limit` | `int` | `1` |  |

Returns: `list[PublicationRecord]`

### Method `PostgresManualCatalog.complete_publication`

`complete_publication(record: PublicationRecord, *, receipt: str) -> PublicationRecord`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` | `PublicationRecord` |  |  |
| `receipt` | `str` |  |  |

Returns: `PublicationRecord`

### Method `PostgresManualCatalog.fail_publication`

`fail_publication(record: PublicationRecord, *, error: str) -> PublicationRecord`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` | `PublicationRecord` |  |  |
| `error` | `str` |  |  |

Returns: `PublicationRecord`
