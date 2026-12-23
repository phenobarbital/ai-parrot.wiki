# parrot.knowledge.contracts.catalog

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/knowledge/contracts/catalog.py)

The tenant-bound asynchronous contract catalog protocol (FEAT-539 M2).

:class:`ContractCatalogStore` is the *only* authoritative interface to
contract state: cards, obligations, version history, party aliases, answer
audit, source cursors, relation judgements and the durable publication
outbox. ``PostgresContractCatalog`` (TASK-3027…3029) is its single
production implementation; there is no SQLite backend.

Tenancy and transaction preconditions
-------------------------------------

* **Tenant binding happens at construction.** ``tenant_id`` and the SQL
  ``schema`` are configuration, never arguments — no method accepts a
  model-supplied tenant name, so a document or an LLM cannot reach another
  tenant's rows. Identifiers are validated with
  :func:`validate_sql_identifier` before they can reach any statement.
* **One transaction per :meth:`ContractCatalogStore.upsert`.** The card row,
  the complete replacement of its obligation set, the appended version
  history and the enqueued :class:`PublicationRecord` rows commit or roll
  back together. Implementations must not split them.
* **Optimistic revisions.** Callers that read-modify-write a card (verify,
  refresh, party merge, owner override) pass ``expected_revision``; the
  store raises :class:`CatalogConflictError` when the stored revision has
  moved on. ``expected_revision=None`` means "insert or unconditional
  write" and is reserved for first ingestion.
* **Publication is never claimed atomically with the catalog write.**
  ``apply_update`` on the GraphIndex plane and the Arango projections own
  their own transactions, so the outbox is the recovery mechanism:
  :meth:`ContractCatalogStore.claim_publication` marks work in flight,
  :meth:`ContractCatalogStore.complete_publication` records the receipt and
  :meth:`ContractCatalogStore.fail_publication` records a retryable error.
* **History is immutable.** :meth:`ContractCatalogStore.remove` is a
  retraction: the card and its obligations become inactive and tombstones
  are queued, but versions, evidence references, judgements and the answer
  audit are retained.

## Class `AliasConflictError`

A normalized party alias already maps to a different canonical party.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `alias` | `str` |  |  |
| `existing_party_id` | `str` |  |  |
| `requested_party_id` | `str` |  |  |

## Class `CatalogConflictError`

A write lost an optimistic revision check.

Raised when ``expected_revision`` does not match the stored revision —
a concurrent verify/refresh already advanced the card.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `contract_id` | `str` |  |  |
| `expected` | `Optional[int]` |  |  |
| `actual` | `Optional[int]` |  |  |

## Class `CatalogError`

Base class for every contract catalog failure.

## Class `ContractCatalogStore`

Async, tenant-bound authoritative store for contract state.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str` |  | The tenant this store is bound to for its whole lifetime. |
| `schema` | `str` | `'contracts'` | The SQL schema holding this tenant's tables. Defaults to ``"contracts"``; a shared bare ``contracts`` schema is only acceptable in a single-tenant deployment. |
| `principal` | `Optional[str]` | `None` | Optional service principal recorded as the actor for unattended writes (scheduler jobs). |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `tenant_id` | `str` | The tenant this store is bound to (never an argument). |
| `schema` | `str` | The validated SQL schema holding this tenant's tables. |
| `principal` | `Optional[str]` | Configured service principal for unattended writes. |

### Method `ContractCatalogStore.upsert`

Atomically write a card, its obligations, history and outbox rows.

`upsert(card: ContractCard, *, expected_revision: Optional[int] = None, version: Optional[ContractVersion] = None, targets: tuple[PublicationTarget, ...] = ('ontology', 'temporal')) -> UpsertResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `card` | `ContractCard` |  | The card to write. |
| `expected_revision` | `Optional[int]` | `None` | Revision the caller read; ``None`` for a first insert or an unconditional write. |
| `version` | `Optional[ContractVersion]` | `None` | Version/revision row to append; implementations derive one from the card when omitted. |
| `targets` | `tuple[PublicationTarget, ...]` | `('ontology', 'temporal')` | Publication targets to enqueue in the same transaction. |

Returns: `UpsertResult` — class:`UpsertResult` describing the committed write.

Raises:

- `CatalogConflictError` — When ``expected_revision`` is stale.
- `DuplicateSourceError` — When the SHA-256 or source URI already
belongs to a different contract.

### Method `ContractCatalogStore.get`

Return one card by id, or ``None`` when it does not exist.

`get(contract_id: str) -> Optional[ContractCard]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `contract_id` | `str` |  |  |

Returns: `Optional[ContractCard]`

### Method `ContractCatalogStore.find_by_sha`

Return the card whose current source content hashes to ``sha256``.

`find_by_sha(sha256: str) -> Optional[ContractCard]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `sha256` | `str` |  |  |

Returns: `Optional[ContractCard]`

### Method `ContractCatalogStore.find_by_source_uri`

Return the card whose canonical source URI is ``uri``.

`find_by_source_uri(uri: str) -> Optional[ContractCard]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `uri` | `str` |  |  |

Returns: `Optional[ContractCard]`

### Method `ContractCatalogStore.list_cards`

List cards, optionally filtered by status and verification state.

`list_cards(*, status: Optional[ContractStatus] = None, verification: Optional[VerificationState] = None, active_only: bool = True) -> list[ContractCard]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `status` | `Optional[ContractStatus]` | `None` | Restrict to one contract status. |
| `verification` | `Optional[VerificationState]` | `None` | Restrict to one verification state. |
| `active_only` | `bool` | `True` | Exclude retracted cards (the default). |

Returns: `list[ContractCard]` — Cards ordered deterministically by ``contract_id``.

### Method `ContractCatalogStore.search`

Rank cards against an English full-text query.

`search(query: str, top_k: int = 8) -> list[SearchHit]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | Free-form user query, always a bound parameter. |
| `top_k` | `int` | `8` | Maximum hits to return. |

Returns: `list[SearchHit]` — Hits ordered by descending rank, then ``contract_id``.

### Method `ContractCatalogStore.expiring`

Return active cards whose ``key`` date falls in an inclusive window.

``notice_deadline`` falls back to ``expiration_date`` when a card has
no notice period; cards with a null date are omitted entirely.

`expiring(*, until: date, key: ExpiringKey = 'notice_deadline', since: Optional[date] = None) -> list[ContractCard]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `until` | `date` |  | Inclusive end of the window. |
| `key` | `ExpiringKey` | `'notice_deadline'` | Which date drives the window. |
| `since` | `Optional[date]` | `None` | Inclusive start; ``None`` includes everything up to ``until``. |

Returns: `list[ContractCard]`

### Method `ContractCatalogStore.verification_queue`

Return cards awaiting verification in deterministic priority order.

Missing evidence first, then low-confidence unresolved fields, then
remaining stale cards, with ``contract_id`` as the tie-break.

`verification_queue(*, limit: int = 50) -> list[VerificationQueueEntry]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `limit` | `int` | `50` |  |

Returns: `list[VerificationQueueEntry]`

### Method `ContractCatalogStore.taken_slugs`

Return every slug already used, for collision-free allocation.

Slug uniqueness is additionally enforced in SQL: this set is a
convenience for the allocator, never the only guard.

`taken_slugs() -> set[str]`

Returns: `set[str]`

### Method `ContractCatalogStore.remove`

Retract a contract without destroying its history.

The card and its obligations become inactive and tombstone
publications are queued; versions, evidence references, judgements
and the answer audit are retained.

`remove(contract_id: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `contract_id` | `str` |  |  |

Raises:

- `UnknownContractError` — When the contract does not exist.

### Method `ContractCatalogStore.obligations_for`

Return one contract's obligation set in stable id order.

`obligations_for(contract_id: str) -> list[Obligation]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `contract_id` | `str` |  |  |

Returns: `list[Obligation]`

### Method `ContractCatalogStore.obligations_due`

Return obligations due inside a typed window, deterministically.

`obligations_due(window: ObligationWindow) -> list[Obligation]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `window` | `ObligationWindow` |  |  |

Returns: `list[Obligation]`

### Method `ContractCatalogStore.versions`

Return the retained version/revision history, oldest first.

`versions(contract_id: str) -> list[ContractVersion]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `contract_id` | `str` |  |  |

Returns: `list[ContractVersion]`

### Method `ContractCatalogStore.merge_parties`

Merge two party identities inside one transaction.

Updates current cards, signatories, alias mappings and queued
projections together; historical snapshots are preserved.

`merge_parties(keep_party_id: str, merge_party_id: str, *, user: str) -> PartyMergeResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `keep_party_id` | `str` |  | Canonical identity to keep. |
| `merge_party_id` | `str` |  | Identity to fold into it. |
| `user` | `str` |  | Authenticated actor recorded on the alias rows. |

Returns: `PartyMergeResult`

Raises:

- `ValueError` — When both ids are the same (invalid self-merge).
- `UnknownPartyError` — When either identity is unknown.

### Method `ContractCatalogStore.party_aliases`

Return every alias mapped onto one canonical party.

`party_aliases(party_id: str) -> list[PartyAlias]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `party_id` | `str` |  |  |

Returns: `list[PartyAlias]`

### Method `ContractCatalogStore.all_party_aliases`

Return catalog-wide aliases keyed by canonical ``party_id``.

Aliases are global within a tenant, so the ontology datasource
unions them into the shared ``Party`` vertex instead of letting one
card's extraction define global identity.

`all_party_aliases() -> dict[str, list[str]]`

Returns: `dict[str, list[str]]`

### Method `ContractCatalogStore.add_party_alias`

Map a normalized alias onto a canonical party.

`add_party_alias(alias: str, party_id: str, *, user: str) -> PartyAlias`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `alias` | `str` |  |  |
| `party_id` | `str` |  |  |
| `user` | `str` |  |  |

Returns: `PartyAlias`

Raises:

- `AliasConflictError` — When the alias already maps elsewhere.

### Method `ContractCatalogStore.resolve_party`

Resolve a normalized alias to its canonical ``party_id``.

`resolve_party(alias: str) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `alias` | `str` |  |  |

Returns: `Optional[str]`

### Method `ContractCatalogStore.list_parties`

Return every distinct party across active cards, id-ordered.

`list_parties() -> list[Party]`

Returns: `list[Party]`

### Method `ContractCatalogStore.record_answer`

Persist an audited answer *before* it is released.

Denials, empty answers and failed verifications are retained. When
this write is unavailable the caller must fail the request rather
than release an unaudited answer.

`record_answer(record: AnswerRecord) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` | `AnswerRecord` |  |  |

### Method `ContractCatalogStore.get_answer`

Return one audited answer, or ``None`` when unknown.

`get_answer(answer_id: str) -> Optional[AnswerRecord]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `answer_id` | `str` |  |  |

Returns: `Optional[AnswerRecord]`

### Method `ContractCatalogStore.retire_answer`

Retire an answer and suppress its cited evidence.

Every ``(contract_id, node_id)`` pair cited by the answer is
suppressed from future lookups and handoffs in this tenant —
deliberately broad, and unaffected by renumbering an unchanged
excerpt on refresh.

`retire_answer(answer_id: str, *, user: str, reason: str) -> AnswerRecord`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `answer_id` | `str` |  |  |
| `user` | `str` |  |  |
| `reason` | `str` |  |  |

Returns: `AnswerRecord`

Raises:

- `UnknownAnswerError` — When the answer does not exist.

### Method `ContractCatalogStore.retired_citations`

Return every suppressed ``(contract_id, node_id)`` pair.

`retired_citations() -> set[tuple[str, str]]`

Returns: `set[tuple[str, str]]`

### Method `ContractCatalogStore.get_delta_token`

Return the committed opaque delta cursor for a configured source.

`get_delta_token(source_uri: str) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source_uri` | `str` |  |  |

Returns: `Optional[str]`

### Method `ContractCatalogStore.set_delta_token`

Commit a delta cursor *after* the whole batch is durable.

`set_delta_token(source_uri: str, token: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source_uri` | `str` |  |  |
| `token` | `str` |  |  |

### Method `ContractCatalogStore.upsert_source_item`

Record stable remote-item identity for renames, moves and tombstones.

`upsert_source_item(item: SourceItem) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `item` | `SourceItem` |  |  |

### Method `ContractCatalogStore.get_source_item`

Return one recorded source item by its stable drive/item identity.

`get_source_item(drive_id: str, item_id: str) -> Optional[SourceItem]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `drive_id` | `str` |  |  |
| `item_id` | `str` |  |  |

Returns: `Optional[SourceItem]`

### Method `ContractCatalogStore.list_source_items`

Return recorded source items.

`list_source_items(source: Optional[str] = None) -> list[SourceItem]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | `Optional[str]` | `None` | Restrict to one configured source, or None for every source. The unrestricted form exists because a contract can be backed by identical files ingested under *different* sources — deciding whether a card is still referenced has to look past the source currently being processed. |

Returns: `list[SourceItem]`

### Method `ContractCatalogStore.record_judgement`

Append a judgement, including ``none`` outcomes.

History is preserved: ``--force`` records a *new* judgement and
replaces the active result rather than rewriting the old row.

`record_judgement(judgement: RelationJudgement) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `judgement` | `RelationJudgement` |  |  |

### Method `ContractCatalogStore.judgements_for`

Return judgement history touching one contract, newest last.

`judgements_for(contract_id: str) -> list[RelationJudgement]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `contract_id` | `str` |  |  |

Returns: `list[RelationJudgement]`

### Method `ContractCatalogStore.replace_relations`

Replace the active judged relations owned by one source contract.

`replace_relations(contract_id: str, relations: list[ContractRelation]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `contract_id` | `str` |  |  |
| `relations` | `list[ContractRelation]` |  |  |

### Method `ContractCatalogStore.active_relations`

Return active judged relations, optionally for one contract.

`active_relations(contract_id: Optional[str] = None) -> list[ContractRelation]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `contract_id` | `Optional[str]` | `None` |  |

Returns: `list[ContractRelation]`

### Method `ContractCatalogStore.invalidate_relations`

Deactivate relations judged against an outdated source hash.

`invalidate_relations(contract_id: str, *, source_sha256: str) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `contract_id` | `str` |  | The contract whose source changed. |
| `source_sha256` | `str` |  | The new current hash. |

Returns: `int` — How many relations were invalidated.

### Method `ContractCatalogStore.enqueue_publication`

Queue one publication row idempotently on its durable key.

`enqueue_publication(record: PublicationRecord) -> PublicationRecord`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` | `PublicationRecord` |  |  |

Returns: `PublicationRecord`

### Method `ContractCatalogStore.pending_publications`

Return queued/failed publication work, oldest first.

`pending_publications(*, target: Optional[PublicationTarget] = None, limit: int = 50) -> list[PublicationRecord]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `target` | `Optional[PublicationTarget]` | `None` |  |
| `limit` | `int` | `50` |  |

Returns: `list[PublicationRecord]`

### Method `ContractCatalogStore.claim_publication`

Claim publication work, marking it in flight and counting attempts.

Publication is serialized per tenant: claiming is how a crashed run
is recovered instead of re-emitting a duplicate logical version.

`claim_publication(*, target: PublicationTarget, limit: int = 1) -> list[PublicationRecord]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `target` | `PublicationTarget` |  |  |
| `limit` | `int` | `1` |  |

Returns: `list[PublicationRecord]`

### Method `ContractCatalogStore.complete_publication`

Record a verified receipt and mark the row published.

`complete_publication(record: PublicationRecord, *, receipt: str) -> PublicationRecord`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` | `PublicationRecord` |  |  |
| `receipt` | `str` |  |  |

Returns: `PublicationRecord`

### Method `ContractCatalogStore.fail_publication`

Record a retryable failure without losing the queued payload.

`fail_publication(record: PublicationRecord, *, error: str) -> PublicationRecord`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` | `PublicationRecord` |  |  |
| `error` | `str` |  |  |

Returns: `PublicationRecord`

### Method `ContractCatalogStore.setup`

Create or migrate this tenant's schema idempotently.

`setup() -> None`

### Method `ContractCatalogStore.close`

Release owned resources; injected pools are left untouched.

`close() -> None`

## Class `DuplicateSourceError`

The same source content or URI already belongs to another card.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `contract_id` | `str` |  |  |
| `source_sha256` | `str` | `''` |  |
| `source_uri` | `str` | `''` |  |

## Attribute `ExpiringKey`

## Class `ObligationWindow`

A typed obligation due-date window for digests and reports.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `until` | `date` |  |  |
| `since` | `Optional[date]` | `None` |  |
| `kinds` | `Optional[list[ObligationKind]]` | `None` |  |
| `standard_id` | `Optional[str]` | `None` |  |
| `include_recurring` | `bool` | `True` |  |
| `limit` | `int` | `200` |  |

## Class `PartyMergeResult`

What a party merge touched, for operator output and audit.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `keep_party_id` | `str` |  |  |
| `merged_party_id` | `str` |  |  |
| `cards_updated` | `list[str]` |  |  |
| `aliases_remapped` | `list[str]` |  |  |
| `queued` | `list[PublicationRecord]` |  |  |

## Class `PublicationUnavailableError`

A publication target could not be reached; the work stays queued.

The outbox row remains recoverable: callers surface a partial/unavailable
target state instead of claiming a successful publication.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `target` | `str` |  |  |
| `reason` | `str` |  |  |

## Attribute `SQL_IDENTIFIER_RE`

## Class `SearchHit`

One English full-text search result with its rank.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `card` | `ContractCard` |  |  |
| `rank` | `float` | `0.0` |  |

## Class `UnknownAnswerError`

The requested audited answer does not exist in this tenant.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `answer_id` | `str` |  |  |

## Class `UnknownContractError`

The requested contract does not exist in this tenant.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `contract_id` | `str` |  |  |

## Class `UnknownPartyError`

The requested party identity does not exist in this tenant.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `party_id` | `str` |  |  |

## Class `UpsertResult`

The outcome of one atomic card write.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `contract_id` | `str` |  |  |
| `revision` | `int` |  |  |
| `created` | `bool` | `False` |  |
| `version_n` | `int` | `1` |  |
| `queued` | `list[PublicationRecord]` |  |  |

## Class `VerificationQueueEntry`

One card awaiting human verification, with its queue reason.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `card` | `ContractCard` |  |  |
| `reason` | `VerificationReason` |  |  |
| `fields` | `list[str]` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `priority` | `int` | Numeric queue priority (lower runs first). |

## Attribute `VerificationReason`

## Function `validate_sql_identifier`

Validate a configured SQL identifier before it reaches a statement.

Only *configuration* may supply identifiers; user and model values are
always bound parameters.

`validate_sql_identifier(value: str, *, what: str = 'identifier') -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `str` |  | The configured identifier (a schema name). |
| `what` | `str` | `'identifier'` | Label used in the error message. |

Returns: `str` — The validated identifier.

Raises:

- `ValueError` — When the identifier is not a plain lowercase SQL name.
